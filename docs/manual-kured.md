# ノードの計画的な再起動(kured)

ゲストクラスタのノード(Ubuntu)は、unattended-upgradesでカーネルなどを自動で更新している。自動再起動は無効なので、
新しいカーネルは次にノードを再起動したときに初めて効く。その再起動が、障害やHarvesterの更新のような予定外のときだと、
dev1で試していないカーネルが、いきなり本番で効くことになる。2026-12-04には、Harvesterの更新でdev1を再起動したとき、
カーネル7.0.0-44でMariaDBなどが起動できなくなった([manual-harvester-upgrade.md](manual-harvester-upgrade.md)の実施記録、
[manual-node-ntp.md](manual-node-ntp.md)の「AppArmorのsysctl」)。そのときprod1も全10台が同じカーネルの再起動待ちだった。

そこで[kured](https://kured.dev/)(Kubernetes Reboot Daemon)を入れ、再起動を「決めた時間帯に、dev1から順に、1台ずつ」にする。
自動更新は止めない(カーネルの脆弱性のパッチを遅らせる方が危ないため。2026-12-06に決定)。

- 導入済み: dev1(2026-12-06〜)。staging1・prod1は、dev1での様子を見てから(下の「staging1・prod1へ広げるとき」)
- バンドル: `envs/dev/infra/kured/fleet.yaml`(チャート`kured` 6.1.0、`https://kubereboot.github.io/charts`、kured 1.23.0)

## 動き

1. kuredは各ノードで1時間ごとに`/var/run/reboot-required`があるかを見る(自動更新が、再起動の要る更新を入れると作る)。
2. 時間帯の中で、ファイルのあるノードが見つかると、クラスタで1つのロック(DaemonSet`kube-system/kured`の
   アノテーション`weave.works/kured-node-lock`)を取り、ノードをdrainして再起動する。
3. ノードが戻ってReadyになると、uncordonしてロックを外す。次のノードは、その後の確認で順に進む。

同時に再起動するのは、クラスタで常に1台だけ(`concurrency: 1`)。

## 設定(dev1)

| 項目 | 値 | 理由 |
|---|---|---|
| 時間帯 | 月〜金の7:00〜9:00(JST、`timeZone: Asia/Tokyo`) | WordPressのバックアップ(3:00、`charts/ibid-wordpress/values.yaml`の`backup.schedule`)・Longhornのバックアップ(2:00)と重ならない。朝のうちに結果を見て、その日に対応できる |
| 確認の間隔 | 1時間(`period`) | 1回の時間帯で再起動できるのは1〜2台。10台が全部再起動待ちでも、数日で一巡する |
| drainの上限 | 30分(`drainTimeout`) | 終わらなければ、その回は再起動せずuncordonする(`forceReboot`はしない) |
| ロックの期限 | 無し(`lockTtl`を付けない) | 再起動したノードが戻らないとロックが外れず、次へ進まない。止まったら人が見る |
| 対象 | control-planeを含む全ノード | `control-plane:NoSchedule`と`etcd:NoExecute`のtaintを許す |

### 再起動を止める条件

次のアラートが**鳴っている(firing)間は**、どのノードも再起動しない(`alertFilterMatchOnly`+`alertFiringOnly`)。

| アラート | 意味 |
|---|---|
| `KubeNodeNotReady`、`KubeNodeUnreachable` | 戻っていないノードがある |
| `etcdMembersDown`、`etcdInsufficientMembers`、`etcdNoLeader` | etcdが欠けている |
| `LonghornVolumeDegraded`、`LonghornVolumeFaulted` | ゲストのLonghornのボリュームのレプリカが欠けている。前のノードの再起動の後、作り直しが終わるまで(10〜20分)待つ |
| `WordPressSiteDown`、`AppDown` | すでに何かが壊れている |

「何かアラートが鳴っていたら止める」(kuredの既定)にしないのは、dev1では`Watchdog`・`InfoInhibitor`・
`CPUThrottlingHigh`・`KubePdbNotEnoughHealthyPods`・`LonghornNodeStorageUsageWarning`が常に鳴っていて、
永遠に再起動しなくなるため。アラートの名前を変えたり、止める条件にしたいアラートを足したりするときは、
`alertFilterRegexp`も直す。PrometheusにつながらないときもKuredは再起動しない。

drainは、PodDisruptionBudgetと、ゲストのLonghornの`node-drain-policy: block-if-contains-last-replica`
(最後のレプリカを持つノードはdrainが待たされる)に従う。

### 通知

kured自身の通知(`notifyUrl`)は使わない。今あるAlertmanager→Slack(`#ibid-alerts`)で、異常のときだけ届く。

- `NodeRebootRequiredStale`(warning): 再起動待ちのノードが7日以上残っている。止める条件のアラートが鳴り続けている、
  ロックが外れていない、などでkuredが進めていない
- `NodeCordonedTooLong`(warning): ノードが1時間以上cordonのまま。再起動が途中で止まった
- `LonghornVolumeDegradedLong`(warning): ボリュームが2時間以上degradedのまま

ルールは`envs/dev/infra/monitoring-config/prometheusrule-ibid.yaml`([manual-monitoring.md](manual-monitoring.md))。
毎回の再起動をSlackに出したくなったら、kube-systemにSlackのURLのSealedSecretを置き、`extraEnvVars`の
`KURED_NOTIFY_URL`(`secretKeyRef`)で渡す(URLは`slack://tokenA/tokenB/tokenC`の形)。

## 運用

### 状態を見る

```bash
K="kubectl --kubeconfig $HOME/.kube/dev1-direct.yaml"
$K -n kube-system get ds kured -o jsonpath='{.metadata.annotations.weave\.works/kured-node-lock}{"\n"}'   # 今のロック(空なら誰も持っていない)
$K -n kube-system logs ds/kured --all-containers --prefix --since=24h | grep -iE 'reboot|drain|lock|block'
$K get nodes    # SchedulingDisabledのノードがあれば、再起動の途中か、止まっている
```

再起動待ちのノードは、Prometheusの`kured_reboot_required == 1`で分かる。

### 一時的に止める(Harvesterの更新の前など)

ロックを手で取ると、kuredは再起動しない。

```bash
$K -n kube-system annotate ds kured weave.works/kured-node-lock='{"nodeID":"manual"}'
# 再開するとき
$K -n kube-system annotate ds kured weave.works/kured-node-lock-
```

### 止まったとき

- **ノードが戻らない**: ロックを持ったままなので、他のノードは再起動されない。ノード(VM)を直してReadyにし、
  `kubectl uncordon`する。kuredが自分でロックを外さないときは、上のコマンドでロックを外す。
- **Podが起動できない**(新しいカーネルの問題など): ロックを手で取ってkuredを止め、原因を調べる。
  他のノードには、まだ新しいカーネルは効いていない。
- **`NodeRebootRequiredStale`が鳴る**: kuredのログの`blocking`の行で、どのアラートで止まっているかを見る。

## staging1・prod1へ広げるとき(未実施)

- 時間帯をずらす(例: staging1は火曜、prod1は木曜の朝)。
- ただし、時間帯をずらすだけでは足りない。水曜に入ったカーネルが、翌日の木曜には本番に届いてしまう。prod1は、
  再起動待ちになってから7日以上たったノードだけを再起動する(`rebootSentinelCommand`で
  `/var/run/reboot-required`の古さを見る。使うときは`useRebootSentinelHostPath: false`にする)。
  こうすると、新しいカーネルは必ずdev1で数日動いてから本番に届く。
- prod1では、1レプリカのアプリと`harvester`のボリュームを使うMariaDBが、付け替えのため数分止まる。時間帯は
  それを許せる時間にする。WordPressは2レプリカなので止まらない。
- staging1にはゲストのLonghornが無いので、止める条件のLonghornのアラートは鳴らない(そのままでよい)。
- 止める条件・通知のアラートルールを、その環境の`monitoring-config`にも入れる。
- Harvesterの更新の前は、3クラスタともロックを手で取って止める([manual-harvester-upgrade.md](manual-harvester-upgrade.md))。
