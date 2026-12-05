# 監視・アラート(rancher-monitoring)の運用手順

各環境に rancher-monitoring(Prometheus + Alertmanager + Grafana)をFleetバンドルとして
導入し、アラートをSlackに通知する。ここではGitOpsで自動化できない手動手順と、
運用上の注意点をまとめる。

## 構成(バンドルと依存関係)

`envs/<env>/infra/` 配下の5バンドル:

| バンドル | 内容 | 依存 |
|---|---|---|
| `monitoring-crd` | rancher-monitoring-crd(ServiceMonitor等のCRD) | なし |
| `monitoring-secrets` | Slack Webhook URLのSealedSecret | なし(意図的。下記注意参照) |
| `monitoring-blackbox` | blackbox-exporter(HTTP死活監視の実行体) | なし |
| `monitoring` | rancher-monitoring本体(Prometheus/Alertmanager/Grafana) | monitoring-crd, monitoring-secrets |
| `monitoring-config` | ServiceMonitor(Longhorn)+ PrometheusRule(独自アラート) | monitoring-crd |

- 依存の向きは必ず `monitoring` → `monitoring-secrets`(Secret先行適用)。
  逆に `monitoring-secrets` 側へ `dependsOn` を付けると、Alertmanager Podが
  Webhook Secretのマウント待ち → monitoringがReadyにならない → Secretが
  適用されない、という相互待ちのデッドロックになる。
- チャートversionは全バンドルでLonghornと同じRancherマイナー系列
  (現在は109.x = Rancher 2.14)に合わせる。Rancherは2026-12-03に2.15へ上げたので、
  次にチャートを更新するときは110.x(Rancher 2.15用)へ、Longhornと揃えて上げる。

## 初期導入(環境ごと)

1. **Slack側**: 通知先チャンネルにIncoming Webhookを作成し、URLを控える
   (Slackアプリ > Incoming Webhooks。チャンネルはWebhook作成時に固定される)。
2. **封印**: `scripts/seal-monitoring-secret.sh <env>` を実行。
   URLは `SLACK_WEBHOOK_URL` 環境変数か非表示プロンプトで渡す(コマンド引数は不可)。
   `envs/<env>/infra/monitoring-secrets/alertmanager-slack-webhook.yaml` が生成される。
   封印は環境ごとの鍵で行われるため**他環境へのファイルコピーは不可**。
3. PRを作成しマージ → Fleetが5バンドルを適用する
   (`monitoring-crd` のCRD適用Jobに数分かかることがある)。

## 運用上の注意(重要)

- **Alertmanager設定はGit管理のみ。** `alertmanager.secret.recreateIfExists: true` を
  設定しているため、Rancher UI(Monitoring > Alerting > Routes and Receivers)での
  編集は次回のHelm適用で**黙って上書きされる**。ルーティングやreceiverの変更は必ず
  `envs/<env>/infra/monitoring/fleet.yaml` の `alertmanager.config` を編集してPRで行う。
- **Rancher UIの Cluster Tools から Monitoring をインストールしないこと。**
  UI側はFleet管理のリリースを認識せず「未インストール」に見えるが、
  クリックすると同名リリースが競合して壊れる。
- `alertmanager.config` 配下のリスト(`inhibit_rules` 等)はチャート既定と
  マージされず**丸ごと置換**される。fleet.yamlに再掲してある既定の4本を
  誤って消さないこと。`route.routes` も同様で、チャート既定の
  `InfoInhibitor`(severity=none、info系アラートに連動してfiring/resolvedを繰り返す)を
  nullへ送るrouteを再掲している。消すとSlackに頻繁に流れる。
- アラートルールの追加は `envs/<env>/infra/monitoring-config/prometheusrule-ibid.yaml`
  に追記する(汎用的なノード・Pod系アラートはkube-prometheus-stack既定ルールが
  既に有効)。

## ダッシュボード・UIへのアクセス

Rancher UI → 対象クラスタ → Monitoring から Grafana / Prometheus / Alertmanager に
プロキシ経由でアクセスできる(LoadBalancer/Ingressは作らない)。
kubectlの場合: `kubectl -n cattle-monitoring-system port-forward svc/rancher-monitoring-prometheus 9090:9090` 等。

## 監視対象とアラート一覧(独自分)

- **WordPress死活**: Prometheusの `additionalScrapeConfigs`(job
  `blackbox-wordpress-http`)が `wordpress-*` namespaceのServiceを動的発見し、
  blackbox-exporter経由でHTTP probeする。**サイト追加時の監視設定変更は不要。**
  - `WordPressSiteDown`(critical): 5分間HTTP応答なし
  - `WordPressSiteSlow`(warning): 応答5秒超が15分継続
  - 制約: probeはクラスタ内(ClusterIP)経由のため、**Harvester LB IP経路の障害や
    IPPool枯渇は検知できない**(Ingress化・DNS導入時に外形監視を再検討。roadmap 1-2)。
- **自作アプリ死活**(`envs/<env>/apps/`): job `blackbox-apps-http` がアプリのServiceを
  動的発見し、blackbox-exporter(module `http_app`)経由でHTTP probeする。WordPressと違い
  アプリごとにパスが異なるため、`envs/<env>/infra/monitoring/fleet.yaml` の
  **namespace→パスの対応表に載ったアプリだけが対象**(パスはDeploymentのreadinessProbeと同じ。
  metadatabase-v2は本番だけ `/bioresource`)。**アプリ追加時は3環境の対応表に追記する**
  (validateが各環境のアプリの載せ忘れを検査する)。まだ昇格していないアプリは発見されないだけで誤報にはならない。
  - `AppDown`(critical): 5分間HTTP応答なし
  - `AppSlow`(warning): 応答5秒超が15分継続
  - probeは `Host: localhost` を名乗る(brc-cross-searchはRACK_ENV=developmentでSinatraの
    Host検査があり、Service名のHostだと403になるため)。制約はWordPressと同じ(Ingress経路は見ていない)。
- **Longhorn容量**(roadmap 3の容量アラート):
  - `LonghornNodeStorageUsageWarning/Critical`: ノード使用率 75% / 90% 超
- **Longhornバックアップ**:
  - `LonghornBackupError`(critical): `longhorn_backup_state == 4`(Error)。
    enum値はdev1実機で 3=Completed を確認済み(0=New, 1=Pending, 2=InProgress,
    3=Completed, 4=Error, 5=Unknown)。
  - `LonghornDailyBackupStale`(warning): CronJob `backup-daily` の最終成功から26時間超。
- **Longhornボリュームの健全性**(2026-12-06〜、devのみ。`longhorn_volume_robustness`をボリュームごとにmax):
  - `LonghornVolumeDegraded`(info、Slackには流さない): degradedが1分続いた。ノードの再起動のたびに鳴るので通知はしない。
    kuredはこれが鳴っている間は次のノードを再起動しない([manual-kured.md](manual-kured.md))
  - `LonghornVolumeDegradedLong`(warning): degradedが2時間続いた(レプリカの作り直しが進んでいない)
  - `LonghornVolumeFaulted`(critical): faulted(使えない状態)
- **ノードの計画的な再起動**(2026-12-06〜、devのみ。[manual-kured.md](manual-kured.md)):
  - `NodeRebootRequiredStale`(warning): `kured_reboot_required`が7日以上1のまま(kuredが再起動できていない)
  - `NodeCordonedTooLong`(warning): ノードが1時間以上cordonのまま(kuredの再起動が途中で止まった、または手で戻し忘れ)

## アラートのテスト発報

1. **Webhook経路のみ**(Slack着信の確認):
   ```bash
   kubectl -n cattle-monitoring-system port-forward svc/rancher-monitoring-alertmanager 9093:9093 &
   curl -XPOST localhost:9093/api/v2/alerts -H 'Content-Type: application/json' -d \
     '[{"labels":{"alertname":"SlackTest","severity":"critical","namespace":"test"},"annotations":{"summary":"Slack通知テスト"}}]'
   ```
   数十秒以内にSlackに届けばOK(このアラートは自動でresolveされ、resolve通知も届く)。
2. **パイプライン全体**(ルール評価→通知): `prometheusrule-ibid.yaml` に一時ルール
   `expr: vector(1)` のテストアラートを追加したPRをマージ → Slack着信を確認 → revert。
   もしくはdevで対象サイトのDeploymentを一時停止して `WordPressSiteDown` の実発報を待つ
   (Fleetのドリフト補正で戻ることがあるため方法1を推奨)。

## Webhook URLのローテーション

1. Slack側で新しいWebhookを作成(旧URLの無効化は切替後に)。
2. `scripts/seal-monitoring-secret.sh <env>` を再実行しPR→マージ。
3. テスト発報(上記1.)で疎通確認後、旧Webhookを無効化。

## 環境展開時の差分(dev → staging → production)

promoteワークフローは `sites/`・`apps/` しかコピーしないため、monitoring系バンドルは
手動PRで各環境に展開する。環境間で意図的に異なる箇所:

- `dependsOn` のバンドル名(`ibid-<env>-envs-<env>-infra-monitoring-crd`)
- `prometheus.prometheusSpec.externalLabels.cluster`(dev / staging / production)
- **stagingは軽量版**(2026-10-25〜): retention 3d / 8GiB、Prometheusのメモリ上限2Gi、TSDB 10Gi、
  RKE2のexporterはetcdだけ。Longhornを置かないため、Longhornのアラート・ServiceMonitorも無い
- SealedSecret(環境ごとに封印し直す。コピー不可)
- productionはPVC/retention増を検討(例: 30Gi / 15d)
- **productionのみ**: パス由来のバンドル名(`ibid-production-envs-production-infra-<dir>`)は
  Fleetの53文字制限にかかり、`monitoring-secrets` 等は
  `…-infra-monitorin-<hash>` に切り詰められる(2026-07-07の展開時に発覚)。
  このため monitoring-secrets には `labels:` を付与し、monitoring本体の
  `dependsOn` は完全名ではなく `selector` で参照している(全環境のバンドルが
  fleet-defaultに同居するため、ラベルには `ibid-env: production` を含めること)。

## トラブルシューティング

- **AlertmanagerがPending/起動しない**: Webhook Secretのマウント待ちの可能性。
  `kubectl -n cattle-monitoring-system get sealedsecret,secret alertmanager-slack-webhook`
  で復号状態を確認(SealedSecretがあるのにSecretが無ければ封印環境違いを疑う)。
- **Alertmanager設定が反映されない**: Secret
  `alertmanager-rancher-monitoring-alertmanager` の `alertmanager.yaml` を
  base64デコードしてGitのvaluesと比較する。
- **Longhornメトリクスが無い**: ServiceMonitor `longhorn` と
  `longhorn-backend` Service(port `manager`)のラベル `app: longhorn-manager` を確認。
- **PrometheusのTSDBはゲストLonghornに置かない(`harvester` StorageClass)**:
  Prometheus TSDBは書き込み量が多い。ゲストLonghorn(3レプリカ、実体はワーカーの
  HDD上のルートディスク)に置いていた頃は、以下の問題が起きた。
  - スナップショット差分がノードディスクを圧迫した(`db-light`グループで緩和していた)
  - 2026-10-09: dev1でI/O遅延のためレプリカがタイムアウトし、約8GBのスナップショット
    チェーンを丸ごと再構築した。その再構築がさらにI/O遅延を招く悪循環になり、
    WordPress・Longhorn・csi-nfs等、全Podのprobeがタイムアウトして`Unhealthy`
    イベントが多発した
  そのため`storageSpec.volumeClaimTemplate`の`storageClassName`を`harvester`にしている
  (`envs/<env>/infra/monitoring/fleet.yaml`)。ゲストLonghornのrecurring job
  (snapshot/backup)の対象外になる。メトリクスはバックアップしない方針。
  dev・productionとも2026-10-09に移行済み。productionの`db-light`グループ
  (`envs/production/infra/longhorn-jobs/recurringjobs.yaml`)は、移行後は対象ボリュームが無い。

  **storageClassを変えた後のPVC作り直し手順**(volumeClaimTemplateは既存PVCに反映されない。
  メトリクス履歴は消える):
  1. 変更をmainにマージする。Fleetの適用後、Prometheus CRの`storageSpec`が新しい値に
     なったことを確認する:
     ```
     kubectl --context=<env> -n cattle-monitoring-system get prometheus rancher-monitoring-prometheus \
       -o jsonpath='{.spec.storage.volumeClaimTemplate.spec.storageClassName}'
     ```
  2. 旧PVCとPodを削除する。PVCはPodが消えるまで`Terminating`のまま残る。その後、
     StatefulSetがPodを再作成し、新しいstorageClassでPVCを作り直す:
     ```
     kubectl --context=<env> -n cattle-monitoring-system delete pvc \
       prometheus-rancher-monitoring-prometheus-db-prometheus-rancher-monitoring-prometheus-0 --wait=false
     kubectl --context=<env> -n cattle-monitoring-system delete pod prometheus-rancher-monitoring-prometheus-0
     ```
  3. 新PVCが`harvester`でBoundになり、Podが`3/3 Running`になることを確認する。
     旧Longhorn Volumeが消えたことも確認する
     (`kubectl --context=<env> -n longhorn-system get volumes.longhorn.io`)。
