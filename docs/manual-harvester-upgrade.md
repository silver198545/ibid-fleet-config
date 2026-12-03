# Harvesterのアップグレード(v1.8.2 → v1.9.1)

Harvester(hrvest1〜4の4台)を、v1.8.2からv1.9.1へ上げる手順。実施は2026-12-04(金)の夕方の予定。
理由と前提条件の確認結果は[roadmap.md](roadmap.md)の「10. Harvester v1.9.1への更新」を見る。

- 公式の手順: [Upgrade from v1.8.x to v1.9.x](https://docs.harvesterhci.io/v1.9/upgrade/v1-8-x-to-v1-9-x)、
  [Upgrade(automatic)](https://docs.harvesterhci.io/v1.9/upgrade/automatic)
- 先にRancherを2.15へ上げておく必要がある(2026-12-03に2.15.3へ更新済み。[manual-rancher-migration.md](manual-rancher-migration.md) 8.)

## 1. 方針

- **更新の間は、staging1(5台)とdev1(10台)のVMを止め、prod1だけを動かす。**
  更新では、ホストを1台ずつ空けるため、そのホストのVMを残りの3台へライブマイグレーションする。全VMを動かしたままだと、
  物理メモリが足りなくなる(下の表)。メモリのオーバーコミットが150%なので、スケジューラはrequests
  (ゲストメモリの約1/1.5)だけを見て移行を受け入れてしまう。v1.9.1の「移行に失敗したら待つ」という保護は、
  移行が失敗したときにしか働かない。このため、移った先のホストでVMがOOMで強制終了されるおそれがある。

  | 空けるホスト | 移すVMが実際に使っている量 | 残り3台の空き | 差 |
  |---|---|---|---|
  | hrvest1 | 75GiB | 55GiB | −20GiB |
  | hrvest2 | 81GiB | 70GiB | −11GiB |
  | hrvest3 | 88GiB | 78GiB | −10GiB |
  | hrvest4 | 75GiB | 69GiB | −6GiB |

  (2026-12-03、kubeletのstats/summaryの値。VMはゲストメモリをほぼすべて実際に使っている。VM以外では
  HarvesterのLonghornが合計45GiBを使っていて、これは減らせない)
- VMを止めても、Rancherが作り直すことはない。全ノードプールで`unhealthyNodeTimeout: 0s`(無効)で、MachineHealthCheckも無い。
  止めるのは停止だけで、VMの入れ替えではないので、ゲストのLonghornのボリュームも消えない
  (入れ替えで消える問題は[manual-dr-troubleshooting.md](manual-dr-troubleshooting.md))。
- stagingにWordPressのサイトが無い時期にやる(アプリは止めてよい)。
- 本番(prod1)は動かしたまま。ホストが再起動するたびに、VMのライブマイグレーションと、HarvesterのロードバランサのIP
  (本番サイトの入口)の移動で、短い瞬断が起きることがある。

## 2. 前日までにやること

- [ ] devのWordPressの管理者(`wpadmins`)とアプリの利用者に、当日の夕方から夜にかけてdevが使えなくなることを連絡する
- [ ] pre-checkスクリプトを一度実行して、止める必要のある問題が無いかを見る(3-1.)。当日も、VMを止めた後にもう一度実行する
- [ ] 前日夜の本番WordPressの日次バックアップ(03:00 JST、35本)が成功していること

## 3. 当日の手順

以降のコマンドは、Rancherホストの作業端末で実行する。Harvesterの更新中は、Rancher経由のcontext
(`--context harvester1`)が切れることがあるので、直接のkubeconfigを使う。

```bash
HV="kubectl --kubeconfig $HOME/.kube/harvester1-direct.yaml"
P1="kubectl --kubeconfig $HOME/.kube/prod1-direct.yaml"
```

### 3-1. pre-checkスクリプト(Harvesterのcontrol-planeノードで、rootで実行)

hrvest2〜4のどれか(control-plane)にSSHする。

```bash
sudo -i
curl -fsSLO https://raw.githubusercontent.com/harvester/upgrade-helpers/main/pre-check/v1.x/check.sh
bash check.sh -t v1.9.1 -l /tmp/pre-check.log
```

- 最後に`All checks have passed.`が出ればよい。失敗した項目は`/tmp/pre-check.log`を見て、解決してから進める。
- スクリプトは確認用のDaemonSet(`harvester-system`の`upgrade-helper-*-check`)を一時的に作る。終わると消える。
- `-t v1.9.1`を付けると、v1.9.1で直っている項目(VMのCPUトポロジ、#11615)は飛ばされる。
  うちのVMは全台`cores×threads>1`(coresが4〜14)なので、v1.9.0に上げると該当する。v1.9.0には上げないこと。

### 3-2. 状態の記録とバックアップ

```bash
S=~/harvester-upgrade-20261204; mkdir -p $S
for c in dev1 staging1 prod1; do kubectl --context $c get pods -A --no-headers \
  -o custom-columns=NS:.metadata.namespace,N:.metadata.name,R:.status.containerStatuses[*].restartCount > $S/pods-before-$c.txt; done
kubectl --context local -n fleet-default get gitrepo > $S/gitrepo-before.txt
$HV get vmi -A -o wide > $S/vmi-before.txt

# Rancherのバックアップ
kubectl --context local apply -f - <<EOF
apiVersion: resources.cattle.io/v1
kind: Backup
metadata:
  name: pre-harvester-191
spec:
  resourceSetName: rancher-resource-set-full
EOF
kubectl --context local get backups.resources.cattle.io pre-harvester-191   # Completedになること
```

### 3-3. HarvesterのLonghornの定期ジョブを止める

公式の注意: 「LonghornのRecurring snapshot/backupは、更新の前にすべて無効にする」。
`c-mk1hng`(毎日0:00のsnapshot)は`groups: []`で、このジョブを指定しているボリュームが無く、実際には何もしていない。
YAMLを保存してから削除し、更新後も作り直さない。

```bash
$HV -n longhorn-system get recurringjobs.longhorn.io -o yaml > $S/harvester-recurringjobs.yaml
$HV -n longhorn-system delete recurringjobs.longhorn.io c-mk1hng
$HV -n longhorn-system get recurringjobs.longhorn.io   # No resourcesになること
```

### 3-4. staging1とdev1のVMを止める

ゲストOSのシャットダウン(ACPI)で止まる。workerを先に止め、control-planeは最後に止める。

```bash
stop() { $HV -n harvester-public patch vm "$1" --type=merge -p '{"spec":{"runStrategy":"Halted"}}'; }
# staging1(5台とも全役割兼任)
for vm in $($HV -n harvester-public get vm -o name | grep staging1-pool1 | cut -d/ -f2); do stop $vm; done
# dev1: worker → control-plane
for vm in $($HV -n harvester-public get vm -o name | grep dev1-pool2 | cut -d/ -f2); do stop $vm; done
until [ -z "$($HV -n harvester-public get vmi -o name | grep dev1-pool2)" ]; do sleep 10; done
for vm in $($HV -n harvester-public get vm -o name | grep dev1-pool1 | cut -d/ -f2); do stop $vm; done
until [ -z "$($HV -n harvester-public get vmi -o name | grep -E 'dev1-|staging1-')" ]; do sleep 10; done
$HV -n harvester-public get vmi -o wide   # prod1の10台だけが残ること
```

止めた後に、pre-checkスクリプト(3-1.)をもう一度実行する。

### 3-5. 更新を始める

1. HarvesterのUI(ダッシュボード)を開き、**Upgrade**ボタンからv1.9.1を選ぶ。
   ボタンが出ていなければ、公式のVersionを作る(作ると、ボタンが出る)。
   ```bash
   $HV create -f https://releases.rancher.com/harvester/v1.9.1/version.yaml
   ```
2. **Enable Logging**にチェックを入れて始める。
3. 進み方は、ISOのダウンロード → 各ノードへのイメージの先読み → システムサービスの更新 → ノードごとの更新
   (VMを退避 → OSを更新 → 再起動)。全体で3〜4時間を見込む。

### 3-6. 更新中の監視

```bash
$HV -n harvester-system get upgrades.harvesterhci.io -l harvesterhci.io/latestUpgrade=true \
  -o jsonpath='{.items[0].status.nodeStatuses}{"\n"}'
$HV get nodes
$HV -n harvester-public get vmi -o wide             # prod1のVMがどこへ移ったか
$HV get vmim -A                                     # ライブマイグレーションの状態
$P1 get nodes
```

- **移行が終わらないときは**、そのノードの`pre-drain` Jobのログを見る
  (`$HV -n harvester-system logs jobs/<upgrade名>-pre-drain-<node>`)。v1.9.1では、移せなかったVMは止められずに
  更新が待ち状態になる(タイムアウトは無い)。原因を直すか、そのVMを手で止めれば進む。
- **「Pre-drained」のまま進まないときは**、公式の「Upgrade is Stuck in the "Pre-drained" State」を見る(Longhornの
  instance-managerのPDB)。
- **「Images preloaded」のまま進まないときは**、公式の既知の問題3を見る(#11543。v1.9.1でも未修正)。
- 更新中はHarvesterの操作(VMの作成、イメージのアップロード)をしない。

### 3-7. 更新後

1. Harvesterの版と、ノードの状態を確認する。
   ```bash
   $HV get settings.harvesterhci.io server-version -o jsonpath='{.value}{"\n"}'   # v1.9.1
   $HV get nodes -o wide
   $HV -n longhorn-system get volumes.longhorn.io -o jsonpath='{range .items[*]}{.status.state}/{.status.robustness}{"\n"}{end}' | sort | uniq -c
   ```
2. Harvester UI拡張を1.9系へ上げる。Rancher UIで、local > Apps > Repositories > `harvester` > ⋮ > Refresh を選び、
   Extensions > Harvester > Updateで1.9系を選ぶ。
   `kubectl --context local get uiplugins -A`で`harvester`が1.9.xになったことを確認する。
3. dev1とstaging1を起動する。dev1はcontrol-planeを先に起動し、Readyになってからworkerを起動する。
   ```bash
   start() { $HV -n harvester-public patch vm "$1" --type=merge -p '{"spec":{"runStrategy":"RerunOnFailure"}}'; }
   for vm in $($HV -n harvester-public get vm -o name | grep dev1-pool1 | cut -d/ -f2); do start $vm; done
   kubectl --kubeconfig $HOME/.kube/dev1-direct.yaml get nodes    # pool1の3台がReadyになるまで待つ
   for vm in $($HV -n harvester-public get vm -o name | grep dev1-pool2 | cut -d/ -f2); do start $vm; done
   for vm in $($HV -n harvester-public get vm -o name | grep staging1-pool1 | cut -d/ -f2); do start $vm; done
   ```
4. 次を確認する。
   - Rancherで4クラスタがActiveになっている
   - Fleetが3つとも全部Readyになっている(`kubectl --context local -n fleet-default get gitrepo`)
   - dev1のLonghornのボリュームが全部attached/healthyになっている(止める前にdetachedだったものが消えていない)
   - prod1で、WordPressとアプリのPodが3-2.の記録と比べて異常になっていない
5. control-planeのVMの配置を確認する。アンチアフィニティは`preferred`(できれば別ホスト)なので、ライブマイグレーションで
   同じクラスタのcontrol-planeが1台のホストに寄ることがある。寄っていたら、ライブマイグレーションで分ける。
   ```bash
   $HV -n harvester-public get vmi -o custom-columns=N:.metadata.name,NODE:.status.nodeName | grep pool1 | sort
   ```
6. 記録をこの文書の「4. 実施記録」に書き、PRにする。

## 4. 実施記録

(実施後に書く)
