# 今後の開発方針(ロードマップ)

2026-07-05に作成し、以後更新している(最終更新: 2026-10-25)。到達点と、数十サイトの本番運用に向けて残る課題の整理。
優先度と「いつまでに決めるべきか」のトリガーを明記する。
完了した項目は消さず「済」に更新し、この文書を意思決定の記録として育てる。

## 到達点(完了済みの基盤)

- 3クラスタ(dev1 / staging1 / prod1)+ 単一mainブランチ・環境別ディレクトリのGitOps
  (staging1は2026-10-08に一度廃止し、2026-10-25に再導入。下記「環境構成の見直し」と項目9)
- 環境非依存のサイト・アプリバンドル(昇格=丸ごとコピー。環境差分はクラスタラベルで選択)
- PR承認ゲート付きの昇格フロー(promoteワークフロー、本番はCODEOWNERS必須)
- 全サイト共通のラッパーチャート(GHCR公開、digest固定イメージ)
- プラグインのGit宣言同期(fleet.yamlの `plugins:` → wp-cli Job)
- Longhorn定期バックアップ(NFS、環境別、本番14世代)。**ただし対象はゲストLonghorn上のボリュームのみで、
  WordPressのDB・wp-contentは含まない**(下記5.)
- Sealed SecretsによるサイトSecretのGit管理化(封印鍵は全環境ともオフラインバックアップ済み)
- **DR実証済み(2026-07時点の構成で)**: クラスタ全損→完全復元([manual-multi-env.md](manual-multi-env.md) 8.参照)。
  wp-contentを`nfs-external`、DBを`harvester`に移した現構成では未検証(下記5.)
- control-plane VMのSSD限定・chrony・anti-affinity(etcd遅延と時刻ずれの対策。2026-10-08〜09に
  prod1/dev1を入れ替え済み。[manual-harvester-etcd-ssd.md](manual-harvester-etcd-ssd.md))

## 環境構成の見直し: staging廃止と2環境化 【済(Git側: 2026-10-08)】

- **背景**: Harvester物理ホスト4台はメモリが逼迫しており(CPUには余裕がある)、
  staging1クラスタを維持するリソースが無い。staging1は2026-10-08時点で既にRancherから
  削除されており、`ibid-staging` GitRepoは対象0台のまま残っていた。運用実態としても、
  アプリは「stagingへ昇格→本番反映→stagingから削除」を毎回繰り返しており、
  stagingは常設環境ではなく一時的な通過点になっていた。
- **決定事項**:
  1. **dev / production の2環境**にする。stagingはGit・スクリプト・文書から完全に削除する
     (過去の作業記録としての言及は残す)
  2. stagingが担っていた「本番相当データでのDBマイグレーション確認」は、**dev1上の
     一時的なリハーサルサイト `<site>-rh`** で代替する(本番バックアップをリストア→
     昇格予定の変更を適用→確認→削除)。(2026-10-25にstagingを再導入し、この役割はstagingへ移した。
     [operations-flow.md](operations-flow.md)「stagingでの確認」、下記項目9)
  3. 昇格PRで環境固有の差分(ingressホスト名、production冗長化設定)が消える問題を
     同時に解消する。サイト・アプリのバンドルを全環境で同一内容にし、環境差分は
     Fleetの`targetCustomizations`(サイト: `helm.values`、アプリ: `yaml.overlays`)と
     valuesテンプレート(`${ .ClusterLabels.env }`)でクラスタラベルから選ぶ。
     昇格は丸ごとコピーで完結する
- **トレードオフ**: dev1は本番と構成が完全には一致しない(infraのリリース名`base-infra-*`、
  wp-contentの`nfs-external`等)ため、infra更新(Longhorn・監視・cert-manager)の先行検証は
  stagingほど本番に近くない。infra更新時はproduction反映前のバックアップと、
  反映直後の監視をより丁寧に行う。
- **実施内容**: 環境非依存バンドル化(全17サイト・3アプリ。Fleet CLI v0.15.1で
  変更前後のレンダリング結果が一致することを確認)、promoteワークフローのdev→production化
  (`site=all`は本番に既にあるサイトのみ更新。rsyncのquick checkが同サイズの変更を
  取りこぼす潜在バグも`--checksum`で修正)、`update-app-image.sh`/Rundeckジョブのstaging工程削除、
  `scripts/rehearsal-site.sh`追加、文書整理。
- **残作業(Git管理外)**: [manual-multi-env.md](manual-multi-env.md) 9.のチェックリスト
  (GitRepo `ibid-staging`削除、IPPool pool2解放、DNS・NFS・鍵バックアップ・Rundeckジョブの片付け)。

---

## 🔴 優先度・高: スケール前に決めるべき設計判断

### 1. Ingress方式への転換(LoadBalancer IP枯渇対策) 【済(3環境、2026-07-10)】

- **現状**: 1サイト=1 LoadBalancer IPだった。IPPoolは dev 20個 / staging 10個(.61-.70、
  2026-07-08にHarvester UI VIPの.60を除外) / **本番11個(192.168.1.90-100)** しかなく、
  **本番は11サイト、stagingは10サイトで頭打ち**という制約があった。
- **方針**: 1つのLB IP + Ingressコントローラ(ホスト名ベースのルーティング)+ TLS終端の
  構成へ転換する。RKE2組み込みのTraefik(IngressClass名`traefik`)をそのまま使う
  (追加のIngressコントローラ導入は不要)。
- **実施内容(dev、2026-07-10)**:
  - Traefik(`rke2-traefik`)をRancher `Cluster` CRの`chartValues`経由でLoadBalancer化
    (`service.spec.type: LoadBalancer`、**キーパスが`service.type`ではなく
    `service.spec.type`である落とし穴あり**)。dev1は共有LB IP`192.168.1.39`(pool1)を取得。
    手順: [manual-harvester-loadbalancer.md](manual-harvester-loadbalancer.md)
  - `charts/ibid-wordpress`をv0.3.0へ(Ingress移行時の値の書き方をコメントで用意、
    チャート既定値はLoadBalancerのまま=未移行サイトに影響なし)。
    bitnami/wordpressサブチャートが`ingress.*`をネイティブサポートしているため
    カスタムIngressテンプレートは不要だった。
  - dev既存2サイト(web, dna)を`service.type: ClusterIP` + `ingress.enabled: true`
    (`cert-manager.io/cluster-issuer: freeipa-acme`アノテーション付き)へ移行。
    IngressはTraefikのLB IPに正しく紐付いた(`kubectl get ingress`でADDRESS確認済み)。
  - 監視(blackbox probe)はService(namespace正規表現+port名`http`)による動的発見のため
    無変更で動作継続。
  - DNS Aレコード登録(`web.dev.ibid.lan`/`dna.dev.ibid.lan` → Traefik LB IP)完了。
  - Certificate発行完了(`web.dev.ibid.lan-tls`/`dna.dev.ibid.lan-tls`ともReady=True)。
    `https://web.dev.ibid.lan/` / `https://dna.dev.ibid.lan/` でHTTPS 200・
    FreeIPA CA発行証明書での応答を確認済み(2026-07-10)。
- **解消済みの障害(2026-07-10発生・解消)**: Certificate発行が
  `order is in "errored" state: Failed to create Order: 404`で失敗する事象が発生。
  **原因はcert-manager側ではなく、ibidipa1で`dnf-automatic`が06:35 JSTに自動適用した
  パッケージ更新をきっかけに、pki-tomcatd上のCA/ACME webappのホットリデプロイが失敗し
  (`Unable to stop ACME engine: An invalid Lifecycle transition was attempted`)、
  Tomcat自体は稼働中のままCA/ACME機能だけが404を返し続ける状態になっていたこと**
  (ibidipa2でも同時刻`dnf-automatic`実行の形跡あり、同様の事象)。
  `systemctl restart pki-tomcatd@pki-tomcat.service`を両CAサーバーで実行し復旧、
  cert-manager側もCertificate/CertificateRequestを再作成して即時リトライさせ発行成功。
  **恒久対策の宿題**: ibidipa1/ibidipa2の`dnf-automatic`が無人適用モード
  (`apply_updates=yes`相当)になっており、CAサービスを無警告で停止させ得ることが判明した。
  `notify`のみに変更し、月次メンテナンス日(6.参照)にまとめて適用する運用への見直しを検討。
- **staging/productionへの展開(2026-07-10完了)**:
  - staging1のTraefikをLoadBalancer化(共有LB IP`192.168.1.63`、pool2)。
    promoteワークフロー(dev→staging、site=all)でweb/dna両サイトを昇格
    (これによりstagingが抱えていたチャートバージョン/プラグイン一覧の環境ドリフトも
    同時に解消。低優先度の宿題「webサイトのstaging/production昇格」も併せて解消)。
    Ingress・Certificate(FreeIPA CA発行)・HTTPS疎通(`web.staging.ibid.lan`/
    `dna.staging.ibid.lan`)を確認済み。
  - prod1のTraefikをLoadBalancer化(共有LB IP`192.168.1.91`、pool3)。
    promoteワークフロー(staging→production、site=web)でwebサイトを昇格。
    Ingress・Certificate・HTTPS疎通(`web.production.ibid.lan`)を確認済み。
    productionには`dna`サイトは元々存在しないため対象外(現状維持)。
  - promoteワークフローは環境間で`fleet.yaml`をファイルごとコピーするだけのため、
    Ingressの`hostname`値(`<site>.<env>.ibid.lan`)は昇格後に手動で環境名部分を
    修正する必要がある(自動では書き換わらない。今回はPRブランチに追いコミットで対応)。
  - 外部リバースプロキシ経由の公開(dev「web」サイトのみ、`wpdev2.brc.riken.jp`)は
    今回staging/productionには適用していない(社内限定運用のため)。同様の公開が
    必要になった場合は[manual-wordpress-restore.md](manual-wordpress-restore.md)
    6b.の手順を参照。
- **残作業**: ~~ibidipa1/ibidipa2の`dnf-automatic`設定の見直し(FreeIPA管理者、上記の
  障害の恒久対策)~~ 済(2026-07-11、FreeIPAサーバー側で対応済み)。

### 2. TLS/ドメイン/公開経路の設計 【済(3環境、2026-07-10)】

- **決定事項**: 社内限定サイトはFreeIPA(`ibid.lan`)のACMEから証明書を発行する。
  FreeIPA(v3333)→ゲストクラスタ(v140)は意図的なセグメント分離で到達不可のため、
  HTTP-01ではなく**DNS-01(cert-manager標準のRFC2136ソルバー、FreeIPAのDNSへTXTレコードを
  直接動的更新)**を採用。外部公開が必要なサイトは別ドメイン+外部NginxProxyManager経由とし、
  本リポジトリのcert-manager/FreeIPA ACME連携の対象外(NPM側で独自にLet's Encrypt等を使う)。
  ホスト名規約は`<site>.<env>.ibid.lan`。
- **前提作業**: 3クラスタ全台に第2NIC(FreeIPA向けVLAN、Harvester側)を追加してFreeIPAへの
  到達性を確保した。FreeIPA側ではTSIG鍵によるDNS動的更新の許可と、ACME機能自体の不完全な
  セットアップ(CAプロファイル未移行・テンプレート変数未置換・エージェントグループ未所属)を
  ibidipa1/ibidipa2の両CAサーバーで修復した。手順:
  [manual-cert-manager-freeipa-acme.md](manual-cert-manager-freeipa-acme.md)
- **現状**: dev/staging/production全環境にcert-manager + ClusterIssuer(`freeipa-acme`)を
  導入済み。devで`web.dev.ibid.lan`向け証明書発行のsmoke testを実施し、ibidipa1/ibidipa2
  双方のACMEエンドポイント経由での発行成功を確認済み。production導入後の疎通確認
  (cert-manager Pod Running、ClusterIssuer Ready、TSIG鍵SealedSecret Synced)も完了(2026-07-10)。
  3環境ともIngress化・DNS登録・Certificate発行(FreeIPA CA発行)まで一通り完了(上記1.参照)。
- **DNSのワイルドカード化(2026-10-09)**: サイトごとのAレコードが、クラスタの作り直しでTraefikのIPが
  変わった後も古い値のまま残り、dev web/dnaと本番の全ホスト名に届かなくなっていた。
  環境ごとのワイルドカード(`*.dev`→`.33`、`*.production`→`.99`)にまとめ、個別のレコードと
  消し忘れの`_acme-challenge`のTXTを削除した。
- **残作業**: なし(サイト追加時は`<site>.<env>.ibid.lan`のIngress設定だけでよい。DNSはワイルドカード)。

### 3. ストレージ容量計画 【済(3環境、2026-07-10)】

- **試算で発覚した問題**: 本番30サイト目標を見据えて試算したところ、致命的な制約が
  見つかった。ゲストノードVMのディスクは64GiBのrootディスク1枚のみで、Longhornの
  専用データディスクがない。さらに、そのVM仮想ディスク自体がHarvester側Longhornで
  3重化されている上に、ゲストクラスタ内のLonghorn(`numberOfReplicas: 3`)がさらに
  3重化している——つまり**実データが3×3=9倍に物理増幅**されていた。
  5ノード×クラスタの実効プールは約305GiBしかなく、現状(dev/staging: 2サイト+監視で
  55%消費、production: 1サイト+監視で47%消費)から**あと2サイト追加した時点で
  Longhornの90%アラートに到達**する計算だった。実データ使用率自体は
  PVC割り当ての5〜11%程度と低く、逼迫していたのは「予約容量」の方だった。
- **対応方針**: ハードウェア(Harvesterホストへの物理ディスク増設)を増やさず、
  二重増幅そのものを解消する方向で対応する。
  - **調査の結果、Harvester CSI driver(`driver.harvesterhci.io`)が3クラスタとも
    既に導入済み**で、`harvester` StorageClassが使えることが判明した
    (Rancherのharvesterノードドライバが標準で入れているもの)。ただし
    `fsGroupPolicy: ReadWriteOnceWithFSType`のためRWO専用。
  - **MariaDBのPVC(RWO)は`harvester` StorageClassへ移行**。ゲストクラスタの
    Longhornを経由せずHarvesterの仮想ディスクに直接乗るため、増幅が9倍→3倍になり、
    かつゲストノードのLonghornプールの消費がゼロになる。
  - **wp-content(RWX、Web複数レプリカ共有)は`harvester`に載せられないため**、
    新設した`longhorn-r1` StorageClass(既存`longhorn`と同パラメータ、
    `numberOfReplicas`のみ1)へ移行。増幅は9倍→3倍(耐障害性はHarvester側の
    3重化に委ねるトレードオフを許容)。
  - 実施内容: `envs/<env>/infra/longhorn-r1/`(新StorageClassバンドル、dev導入済み、
    staging/production未展開)、`charts/ibid-wordpress` v0.4.0(両PVCのstorageClass
    変更)。既存サイトの実データ移行手順は
    [manual-storage-migration.md](manual-storage-migration.md)参照。
- **dev実施結果(2026-07-10、web/dna完了)**: 移行前はdev1の5ノードとも
  Longhornの`Scheduled`使用率55〜62%だったが、両サイト移行+旧ボリューム削除後は
  **0〜49%(平均26%)まで低下**。移行後の1サイトあたりの footprint は
  `wp-content` 10GiB(`replica=1`のみ)、MariaDBはゲストLonghornプールを一切消費しない
  (0GiB)ため、旧来の54GiB/サイトから**実質10GiB/サイト**まで下がった。
  移行作業で判明した実務上の注意点(Fleetの継続的な再同期が手動scaleを打ち消す→
  事前にBundleをpausedにする必要がある等)はランブックに反映済み。
  30サイト到達の再試算: 30サイト×10GiB + 監視90GiB(サイト数に依存しない固定
  オーバーヘッドとしてproduction想定の値を合算) = 390GiB nominal。90%ラインで
  確保するには実効プール≥433GiB(≒87GiB/ノード)必要——現状の61GiB/ノードから
  **約26GiB/ノードの専用ディスク追加**で足りる計算(旧設計での380GiB/ノード要求
  からは大幅に圧縮された)。Harvester側の新規物理
  必要量も概算 585GiB程度(現状の空き約798GiBで収まる)。
- **staging実施結果(2026-07-10、web/dna完了)**: `longhorn-r1`バンドル展開・両サイト
  移行・旧ボリューム削除まで完了。移行後のLonghorn`Scheduled`使用率は16〜33%
  (5ノード平均約26%)で、devと同様の削減効果を確認。移行中、完了済みの
  plugin-sync Job(wp-cliでのプラグイン同期用)がwp-content PVCを参照し続けて
  削除がブロックされる事象が2サイトとも発生(Podは`Completed`でも
  `persistentvolumeclaim`の`pvc-protection`finalizerは解放されない)。
  Jobを削除すれば解消する(Fleetが再同期時に同名で再作成するため実害なし)。
- **production実施結果(2026-07-10、web完了)**: `longhorn-r1`バンドル展開(#47)・
  web移行完了。移行後のLonghorn`Scheduled`使用率は0〜49%(5ノード平均約29%)。
  **重要な教訓**: productionのPVCは(dev/stagingと異なりDR復元の経緯がなく)
  `persistentVolumeReclaimPolicy`が既定の`Delete`だったため、旧PVC削除と
  **同時に旧ボリューム自体も即座に完全削除**された。直近のLonghorn定期バックアップ
  (削除の約1.5日前が最新)以降のwp-content変更分(あればメディアアップロード等)は
  復旧不能。DB側はダンプを削除直前に取得していたため無事。今回は実害の有無を
  ユーザー確認の上で許容し先に進めたが、**次回以降はreclaimPolicyがDeleteの
  サイトを移行する際、手順2実行の直前に必ず新規バックアップを取得すること**を
  ランブックに反映した([manual-storage-migration.md](manual-storage-migration.md)
  前提条件3.)。
- **3環境の移行完了、全サイトが`longhorn-r1`/`harvester`構成に移行済み**。
  30サイト到達の再試算(dev実測ベース、上記129-141行参照)は各環境で同様の
  削減効果を確認できたため確定: ノード専用ディスク+約26GiB/ノードの追加で
  30サイト運用が可能な見込み。ディスク増設自体は今回のタスクの対象外
  (次にサイト量産を計画する際、実施の要否を判断する)。
- 監視スタック(Prometheus PVC)は対象外(サイト数と連動して増える容量ではないため)。
- **その後(2026-09〜10)**: wp-contentはLonghorn RWX(share-manager/NFS-Ganesha)の
  Remote I/O error対策で、さらに外部NFS直結の`nfs-external`へ移した(dev 2026-09-04、
  production 2026-10-09)。wp-contentはゲストLonghornのプールを全く消費しなくなった
  ([manual-storage-migration.md](manual-storage-migration.md)の後半)。

## 🟠 優先度・中: 本番コンテンツが入る前に塞ぐ運用の穴

### 4. 監視・アラートの導入 【済(dev: 2026-07-06、staging/production: 2026-07-07)】

- **採用構成**: rancher-monitoring 109.0.3(+ blackbox-exporter)を
  `envs/<env>/infra/monitoring*` の5バンドルとしてGitOps導入。
  全サイトHTTP死活監視(Serviceの動的発見、サイト追加時の設定変更不要)、
  Longhornバックアップ成否・容量アラート(3.の容量アラートを兼ねる)、
  Slack通知(Webhook URLは環境別SealedSecret)。
  運用手順: [manual-monitoring.md](manual-monitoring.md)
- **残作業**: ~~staging / production への展開PR~~ 済(2026-07-07、手動PRで全環境展開。
  Webhook URLは全環境で共通=同一Slackチャンネル。通知タイトルの`[cluster]`で環境を識別。
  チャンネルを分けたくなったら環境ごとに再封印する — manual-monitoring.mdのローテーション手順)。
- 制約: probeはクラスタ内経由のため**LB IP経路の障害・IPPool枯渇は検知不可**。
  1.のIngress化・2.のDNS導入時に外形監視を再検討する。

### 5. WordPressデータのバックアップ(定期バックアップの欠落と3-2-1化) 【済(2026-10-09)。クラスタ全損の演習のみ残り】

- **現状(2026-10-09にクラスタで確認)**: WordPressサイトのデータは、**どの定期バックアップの対象にも
  入っていない**。
  - DB: `harvester` StorageClass(Harvester側のLonghornボリューム)。ゲストクラスタの
    Longhorn RecurringJobの対象外。Harvester側には日次スナップショット1世代
    (`c-mk1hng`、バックアップではない)しか無い
  - wp-content: `nfs-external`(NFSサーバー`192.168.1.1`の`/data/nfs/wordpress/<env>/`)。
    Longhornを通らないので、Longhornのバックアップの対象外
  - ゲストLonghornの`backup-daily`が今守っているのは、Prometheus等だけ(sparqlistの`repository/`も
    2026-10-21にdev/production共有のNFSへ移した)
  - 項目3でDBを`harvester`へ、その後wp-contentを`nfs-external`へ移した結果、
    気づかないうちにバックアップの対象から外れていた
- **さらに**: 全環境のバックアップ(と、今はwp-contentの実体も)がNFSサーバー`192.168.1.1`
  1台に集中している。**そこが壊れると全環境のデータとバックアップが同時に消える**。
- **対応1(チャート0.6.0)**: サイトごとの日次バックアップCronJob `wordpress-<site>-backup`
  (JST 3:00、DBダンプ + wp-contentのtar、gzip、14日分)。保存先はStorageClass `nfs-backup`
  (NFS `/data/nfs/backup/<env>/<namespace>/`、両環境とも`Retain`)。`restore-wordpress.sh`を
  `.gz`形式に対応させた。監視: `WordPressBackupStale` / `WordPressBackupNeverSucceeded`。
  2026-10-09に両環境へ導入(#198〜#201)。devのkougakuで、NFS上のバックアップから
  `restore-wordpress.sh`で戻す通し試験も行った(HTTP 200、wp-contentはmd5で完全一致)。
- **NFSサーバー1台への集中・封印鍵の保管**: 本リポジトリでは対応しない。NFSサーバー上のデータの
  二次コピー(オフサイト/別メディア)と封印鍵の保管は、組織のBaculaによるバックアップに取り込まれている
  (2026-10-09にユーザーが確認。Baculaの設定は本リポジトリの管理外)。
- **残り**: 現構成(`nfs-external` + `harvester` + 日次バックアップCronJob)でのクラスタ全損からの
  復元演習([manual-multi-env.md](manual-multi-env.md) 8.の7.)。手順の流れは書いてあるが、まだ通しで試していない。

### 6. WordPressコア/プラグインの定期更新サイクル 【済(運用ルール化: 2026-07-08)】

- **現状**: イメージはdigest固定=セキュリティパッチも意図的に止まっている。
  更新は「digest更新→チャートversion上げ→dev→staging→本番昇格」の手動フロー。
- **決定事項**: **毎月1日を目安に**(前後にずれても月を跨がなければ可)定期メンテナンス日とし、
  WPコア/プラグインの確認・更新(`wp-file-manager` の必要性再検討を含む)を
  7.の鍵再バックアップとまとめて実施する。手順は
  [manual-multi-env.md](manual-multi-env.md) 4章「定期メンテナンス日」に明記。
  初回は2026-08-01。
- **2026-10-10 自動化**: devへの更新(Bitnamiイメージのdigest、プラグインの版)は
  `auto-update` ワークフローが毎週月曜に自動で行うようにした(PR作成〜auto-mergeまで)。
  月次メンテナンス日は「devの状態を見てproductionへ昇格する日」になる。

### 7. 封印鍵ローテーションへの追従 【済(運用ルール化: 2026-07-08)】

- **現状**: Sealed Secretsコントローラは30日ごとに新しい鍵を自動追加する。
  ローテーション後に再バックアップしないと、新鍵で封印されたSecretが復元不能になる。
- **決定事項**: 個別にローテーション日を追跡せず、**6.と同じ毎月1日を目安の
  定期メンテナンス日**に3環境分の鍵バックアップコマンドをまとめて実行する運用とした
  (コマンドは冪等なのでローテーションの有無を気にせず毎回実行してよい)。手順は
  [manual-multi-env.md](manual-multi-env.md) 6章参照。次回(初回)は2026-08-01。

### 8. HarvesterのCSIドライバのバグで`harvester`StorageClassのPVC削除が詰まる 【解消(2026-08のHarvester更新)】

- **2026-10-25に確認**: Harvester管理クラスタはv1.8.2になっていて、`volumeremoterestores.harvesterhci.io` のCRD
  (2026-08-27作成)と、`harvesterhci.io:csi-driver` ClusterRoleの権限(`volumeremoterestores`・`volumeremotebackups`)が
  そろっている。staging1のidddとdev1のjmc-rhのmariadbのPVは、PVCの削除から数分で自動的に消え、Harvester側にも
  残っていなかった。以下は当時の記録

- **現状**: `harvester`StorageClass(mariadb用PVC)のPVを削除しようとすると、
  Harvester管理クラスタ側のCSIコントローラが`DeleteVolume`実行前に
  `volumeremoterestores.harvesterhci.io`というリソースを参照するが、**このCRD自体が
  このHarvesterクラスタに存在しない**ため、RBAC以前の問題として必ず失敗する
  (`system:serviceaccount:harvester-public:<cluster>`権限を追加しても解決しない、
  存在しないリソースへのアクセスになるだけ)。結果、削除したPVCの裏のPVが
  `Released`のまま永久に残り、Harvester物理容量を消費し続ける。3クラスタ共通の
  ClusterRole(`harvesterhci.io:csi-driver`)を使っているため、dev/staging/production
  いずれでも同様に発生する。2026-07-23、stagingのdna削除作業で発覚
  (dnaの結合テスト時に作成したmariadb PVCの削除で2件連続再現)。
- **暫定対応(手動)**: 発生の都度、次の手順で個別に片付ける。
  ```bash
  # 1. Harvester管理クラスタ側のPVCを直接削除(データも消える。裏のLonghornボリュームごと削除される)
  kubectl --context <harvester> -n harvester-public delete pvc <PV名>

  # 2. ゲストクラスタ側で詰まっているPVのfinalizerを除去して削除
  kubectl --context <env> patch pv <PV名> -p '{"metadata":{"finalizers":null}}' --type=merge
  kubectl --context <env> delete pv <PV名>
  ```
  (`<PV名>`=削除したPVCの`spec.volumeName`。1と2の順序を守ること。手順1を飛ばすと
  Harvester側にボリュームが孤児のまま残る)
- **恒久対応(未着手)**: ゲストクラスタにデプロイされているharvester-csi-driver/
  harvester-cloud-providerのバージョンと、Harvester管理クラスタ本体のAPIバージョンとの
  互換性を調査し、スキューを解消する(アップグレードまたはダウングレード)。
  `docs/operations-flow.md`の「stagingでの確認」でstagingのサイトを削除するたびに(`staging-cleanup`)、
  この詰まりに都度対応が必要な点に注意(2026-10-08〜25はdev1のリハーサルサイトの削除で発生していた)。

### 9. 環境構成の再検討(staging再導入の可否) 【済(2026-10-25)】

- 2026-10-08にHWリソース(Harvesterホストのメモリ)を理由にstagingを廃止した(上記「環境構成の見直し」)。
- **2026-10-25に再導入した**。維持できなかった主因はcontrol-planeのetcdがHDD上にあったことで、SSDイメージで
  staging1(3台 × 8GiB、全役割兼任)をすぐに作れた(Harvesterホストのメモリ使用率は約70%)。
  決めたこと: stagingには**確認中のものだけ**を一時的に置く(常駐させない。WordPressは同時に4サイトまで)、
  dev1のリハーサルサイトを**stagingで置き換える**、サイトもアプリも**すべて dev → staging → production**、
  infraは**軽量版**(Longhorn無し)、stagingだけに触れるPRは**auto-merge**。
  記録: [manual-multi-env.md](manual-multi-env.md)「10.」、運用: [operations-flow.md](operations-flow.md)「stagingでの確認」
- 次の課題: stagingを対象にしたQAゲート(stagingで自動テストが通ったものだけ本番へ昇格できるようにする。
  テストは踏み台から実行し、結果をcommit statusとして昇格PRの必須チェックにする案)

### 10. Harvester v1.9.1への更新 【済(2026-12-04)。残りは下の「残っていること」】

- **手順と記録**: [manual-harvester-upgrade.md](manual-harvester-upgrade.md)。更新の間はstaging1とdev1のVMを止め、prod1だけを動かした
  (下記のメモリの問題への対策)。prod1は止めずに済んだ。途中で、ISOの取り込みのOOM、止めたVMのIPの変化(DHCP)、
  ゲストのカーネル7.0.0-44とAppArmorの問題が起きた(記録の「起きたこと」)
- **残っていること**:
  - ノードプールのUser Dataに、同じsysctlを足す([manual-node-ntp.md](manual-node-ntp.md)の「AppArmorのsysctl」)。
    User Dataを変えるとプールのVMが全て作り直されるので、次に作り直すときにまとめて入れる
  - ゲストのカーネルの自動更新は続ける(2026-12-06に決定。holdはパッチが遅れる方が危ない)。代わりに、再起動をkuredで
    計画的にする([manual-kured.md](manual-kured.md))。dev1は2026-12-06に導入。staging1・prod1へ広げるのが残り
    (prod1は、再起動待ちになってから7日以上たったノードだけを再起動する)
  - HarvesterのUIと外部Rancherへのログインを確かめる(3-7.)。UI拡張は2026-12-06に1.9.1へ上げた
  - VMBackup `pre-hv191-*`を、1週間ほど問題が無ければ消す

- **背景**: Harvester v1.8.xのEOMは2026-12-29(EOLは2027-12-29)。2026-12-03にRancherを2.15.3へ上げたため
  ([manual-rancher-migration.md](manual-rancher-migration.md) 8.)、更新前は**Rancher 2.15とHarvester v1.8.2という、
  サポートマトリクスに無い組み合わせ**だった(v1.8に対応するのは2.14だけ、v1.9は2.15だけ)。
  公式の順番は「Rancherを2.15へ上げてから、Harvesterをv1.8からv1.9へ直接上げる」なので、手順どおりの途中の状態だった。
- **2026-12-03に確認した前提条件**:
  - v1.9.0の重大な不具合(更新中にVMが強制停止される #11356、`cores×threads>1`のVMのライブマイグレーション失敗 #11615)は
    v1.9.1で修正済み。全VM(25台。2026-12-03の実数で、staging1は5台)が`cores×threads>1`(coresが4〜14)で#11615に該当するので、v1.9.0には上げないこと
  - 未修正の #11741(外部Rancherにインポートしたクラスタでノード昇格が終わらない)は、ノードを昇格させないので影響なし
  - 各ホストの空き容量は約160GiB(必要なのは30GiB以上)
  - ゲストのRKE2 v1.35.9は、v1.9のクラウドプロバイダの要件(v1.35.8以上)を満たす
  - Harvester UI拡張は1.9系へ上げる(Rancherの`harvester`リポジトリを更新し、Extensionsから更新)
- **⚠️ 最大の問題はホストのメモリ**: 更新ではホストを1台ずつ空けるため、そのホストのVMを残りの3台へライブマイグレーションする。
  2026-12-03の空きはhrvest1 36GiB、hrvest2 21GiB、hrvest3 12GiB、hrvest4 22GiB(kubeletから見た概算)。
  これに対してhrvest3にはVMが約88GiB、hrvest1には約74GiB載っており、**全VMを動かしたままでは移す先が足りない**。
  2026-12-03に計算し直した結果、実際の使用量では、どのホストを空けても6〜20GiB足りない。オーバーコミット(150%)のため、
  スケジューラはrequestsだけを見て移行を受け入れてしまい、移った先でVMがOOMで強制終了されるおそれがある
  (v1.9.1の「移行に失敗したら待つ」は、移行が失敗したときにしか働かない)
- **実施前の作業**: 公式のpre-checkスクリプトの実行(証明書の期限なども見る)、HarvesterのLonghornの定期ジョブ
  `c-mk1hng`の削除(どのボリュームにも適用されていない)、prod1のcontrol-plane 3台のVMBackup(prod1のetcdスナップショットは
  各VMのディスクの中にしか無く、ゲストクラスタを全損から作り直す演習もまだしていないため)

## 🟡 優先度・低: 小さいが効く宿題

- **旧基盤(134.160.65.0/24)への通信遮断の解除または恒久化** 【暫定措置中(2026-11-10〜)】 — devのWordPressが記事中の
  本番リンク経由で旧基盤の公開サーバへアクセスしていたため、3環境ともWordPressのPodから `/24` 全体を拒否している
  ([manual-egress-deny.md](manual-egress-deny.md))。副作用としてprod1のwp-cronとSMTPのメール送信が止まっている。
  新基盤での運用が決まった時点で、解除するか、wp-cronをCronJob化・SMTPの送信先を変えたうえで残すかを決める

- **Sealed Secrets鍵の月次バックアップの自動化** — 現状は毎月1日に手動で全環境の鍵を取り出し、オフラインに保管している
  ([manual-multi-env.md](manual-multi-env.md) 6.)。rancherホストのcronはkubeconfigのトークンが30日で切れるうえ、
  平文の鍵がディスクに残るため不採用。案: 各クラスタにCronJobのinfraバンドルを置き、鍵をGPGの公開鍵で暗号化して
  NFSの `backup/<env>/sealed-secrets-key/` に書く(復号用の秘密鍵はオフライン保管、失敗はPrometheusのアラートで検知、
  Baculaで二次コピー)。2026-10-25に検討、後日対応
- **prod1のCNIをcalicoへ揃える** — 2026-11-01に、dev1/staging1は`calico`、prod1だけ`canal`
  (Flannel VXLAN+Calicoポリシー)と判明。チェックリストにCNIの指定が無く、作り直しのたびにその時の選択で決まっていた。
  NetworkPolicyの意味はほぼ同じだが、オーバーレイの実装・MTU・障害時の挙動が違い、stagingでの確認が
  ネットワーク層では本番の代わりにならない。RKE2では作成済みクラスタのCNIを変えられないため、prod1の作り直し
  (本番停止+NFSバックアップからの復元、[manual-multi-env.md](manual-multi-env.md) 8.)が要る。単独では急がず、
  ディスク拡張・RKE2のメジャー更新・DRなど、次にprod1を作り直す機会に`calico`で作る
  (チェックリストは[manual-multi-env.md](manual-multi-env.md) 2.に追記済み)。canalにはeBPFモードが無いので、
  下の「eBPFデータプレーン」もこれが前提

- **リポジトリのprivate化 → publicへ差し戻し** 【2026-07-08 に revert】: 一度Private化した
  (GitRepo認証をGitHub fine-grained PATで設定、`fleet-default`の`auth-55znx`を3環境で共有)。
  その後 PROMOTE_TOKEN 登録の確認作業で、**GitHub Freeの個人アカウントではprivateリポジトリで
  ブランチ保護/rulesetsが使えない**(GitHub Pro等へのアップグレードが必須)ことが判明し、
  `main`のブランチ保護ルール(PR必須・CODEOWNERS必須・validate必須チェック)が
  Private化と同時に消えていたことを発見。CODEOWNERS必須化という昇格ゲートの根幹の方が
  重要と判断し、リポジトリをpublicへ差し戻してブランチ保護を再作成した(GitHub API経由、
  設定内容は[manual-multi-env.md](manual-multi-env.md) 1.と同一)。
  GitRepoのPAT認証設定はRancher UI側に残したまま(実害なし、再private化時に流用可)。
  詳細は[fleet-bootstrap/README.md](../fleet-bootstrap/README.md)参照。GHCRパッケージは
  引き続きpublicのまま。
  **今後privateに戻したい場合は、先にGitHub Proへのアップグレード(個人アカウント、
  月額数ドル)を検討すること。**
- **PROMOTE_TOKENの登録** 【済(2026-07-08)】: fine-grained PAT(対象リポジトリのみ、
  Contents/Pull requests: Read and write)をリポジトリSecretsに登録し、昇格PRで
  validateが自動起動するようになった([manual-multi-env.md](manual-multi-env.md) 1.参照)。
  PATに有効期限があるため、期限切れ前の再発行が必要。
- **webサイトのstaging/production昇格** 【済(2026-07-10、Ingress化の昇格と同時に解消)】:
  devだけv0.2.1+プラグイン一覧で先行していたドリフトは、Traefik Ingress化のpromoteで
  併せて収束させた。
- **secretsバンドルのnamespace順序問題の恒久修正** 【済(2026-07-11)】: DR時に
  `kubectl create ns` が手動で必要だった(runbook 8.の旧手順5)。
  seal-site-secrets.shの生成物にNamespaceを含め、secretsバンドルの
  `helm.takeOwnership: true` で既存namespaceを引き取る改修を実施
  (既存5サイト分の `<site>.yaml` にもNamespaceを追記。dev先行で検証後、
  staging/productionへ展開)。
- **一括バージョンアップ用ツール**: サイトが増えると全fleet.yamlのチャートversionや
  プラグイン版数の一括更新が手作業になる。数十サイト到達前に簡単なスクリプト化を検討。
- **テスト痕跡の掃除**: dev1の `pre-fleet-adoption-*` スナップショット2件
  (日次バックアップの安定稼働確認後に削除可)。stagingの `pre-dr-drill-*` バックアップ4件は
  staging廃止に伴いNFSのstagingディレクトリごと削除する
  ([manual-multi-env.md](manual-multi-env.md) 9.)。
- **Rancher管理サーバのDocker版からK3s+Helm版への移行** 【済(2026-10-13)】: Docker版は
  公式には開発・テスト用で、アップグレードと切り戻しの手段が弱かった。同じホスト上の単一ノード
  K3s(v1.35.4+k3s1)へ、server-url(`https://192.168.1.149`)とCAを変えずに移した(Rancher UIの停止は
  約10分、agentの再登録は不要)。rancher-backupで毎日03:00 JSTに14世代を保存。手順・記録・残作業
  (BaculaのFileSet変更、Docker版の後片付け)は[manual-rancher-migration.md](manual-rancher-migration.md)。
  同日に2.14.2、2026-11-06に2.14.3、2026-12-03に2.15.3へ更新済み。2026-12-04にHarvesterもv1.9.1へ上げた(上記10.)。

## 将来検討(急がない)

- **クラスタ定義のGitOps化**(Rancher provisioning-v2)— 誤マージの影響半径が
  大きいため2クラスタ規模では見送り中。
- **eBPFデータプレーン/eBPF系の観測・セキュリティツール**(CalicoのeBPFモード、Tetragon、Falco等)—
  全ノードのカーネル(7.0)は要件を満たすが、2026-11-01時点の規模ではネットワークがボトルネックでなく、
  常駐エージェントのメモリが制約(Harvesterホストのメモリ)に逆風なので見送り。データプレーンの切り替えは
  kube-proxy無効化(クラスタ設定の変更)を伴うため、上の「prod1のCNIをcalicoへ揃える」の後、作り直しの機会に検討する。
  実行時の不審な挙動の検知が要件になったら、CNIを変えずにTetragon/Falcoを足す案を先に見る。
- **DB層の冗長化**(mariadb-galera等)— 現在は単体MariaDB。可用性要件が上がったら。
- **昇格の自動化深化**(昇格PRの自動生成、Kargo再評価)— 昇格頻度が
  上がって手動dispatchが煩雑になったら。
- **Bitnamiチャート依存からの脱却** — イメージはBitnami公式の`latest`をdigest固定、
  チャートもbitnami/wordpress依存。提供形態が再度変わった場合は公式イメージ+
  汎用チャートへの移行を検討。
