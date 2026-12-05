# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, GitHub Copilot, etc.) when working with
code in this repository. It is the single source of truth: `CLAUDE.md` imports it, and
`.github/copilot-instructions.md` points to it. Edit this file, not those.

## What this repository is

This is a **Fleet (Rancher GitOps) configuration repository** — not application code. It contains YAML
manifests that Rancher's Fleet controller applies to **three RKE2 guest clusters on Harvester**
(dev1 → staging1 → prod1; staging was retired on 2026-10-08 and reintroduced on 2026-10-25 once SSD-backed
nodes made the cluster viable), plus a wrapper Helm
chart and a custom image build. There is no unit-test tooling; PRs are validated by `.github/workflows/validate.yaml` (YAML syntax, fleet.yaml required keys,
helm lint/template), and changes are ultimately "tested" by letting Fleet sync them and verifying
resource state with `kubectl`. Production promotion PRs (apps/sites) are additionally gated by
`.github/workflows/qa-gate.yaml`: the promoted directory must equal main's `envs/staging/<kind>/<name>` and that
staging content must have passed `scripts/qa.sh` (L1 HTTP + L2 content checks from `qa/checks.yaml`, recorded
as commit status `qa/<kind>/<name>` on the last main commit touching the staging dir). QA runs on the bastion /
Rundeck (staging is internal-only); the promotion scripts run it before opening production PRs. New apps need
an entry in `qa/checks.yaml` (`validate` enforces it). See `docs/operations-flow.md` 「QAゲート」.
Staging QA also runs `scripts/vuln-scan.sh` (Trivy on the running images, WordPress core/plugins/themes against
the Wordfence feed, runtime EOL; recorded as commit status `vuln/<kind>/<name>`), and Rundeck runs it weekly on
production with a Slack report. It only gates promotion when main's `qa/vuln-policy.yaml` has `enforce: true`.
**This repo is public: never put vulnerability details (packages, CVEs) into GitHub** — commit statuses carry
pass/fail only, and scans run on the bastion, not in Actions. See `docs/manual-vuln-scan.md`.

## Multi-environment architecture (core design)

- **Single `main` branch + per-environment directories** under `envs/dev|staging|production`. Three
  GitRepo CRs on the Rancher local cluster (copies kept in `fleet-bootstrap/`, applied manually) each
  watch only their environment's directory and target clusters labeled `env=<name>`.
- **Promotion is controlled through GitHub PRs**, not cluster-side tooling: the `promote` workflow
  (manual dispatch; `kind=sites|apps`, `to=staging|production`, `name=<site|app>[ <site|app>...]|all`) copies
  `envs/dev/<kind>/<name>` → `envs/staging/` (`to=staging`; auto-merged) or `envs/staging/<kind>/<name>` →
  `envs/production/` (`to=production`; human-merged) — with `all`, every one already in the target (and, for
  production, present in staging) — and opens a PR. **Production is only ever promoted from staging.**
  `scripts/update-app-image.sh deploy-staging` / `deploy-production` just dispatch it; an app's *first* promotion
  to each env stays in `update-app-image.sh promote-staging` / `promote-production` (needs kubeseal). Branch protection and the
  `main` ruleset require 0 approvals + Code Owner review (`/envs/production/`), but because the solo
  maintainer is both PR author and sole Code Owner, GitHub does not require a review on the maintainer's
  own PRs. Rundeck pipelines run as the operator's own OS user / GitHub account (write collaborator, not a
  Code Owner, cannot bypass) and `promote.yaml` PRs are authored by the machine user `ibid-ops-bot`
  (`PROMOTE_TOKEN`), so those production PRs do need the Code Owner's approval (`docs/manual-rundeck.md` 「実行アカウント」). Either way scripts must never
  auto-merge PRs touching `envs/production/`. Do not invent other promotion paths.
- **What promotes via Git: configuration only** (chart version, values, image digests/tags). DB data and
  wp-content never promote; they move via `docs/manual-wordpress-restore.md`. Secrets are generated
  per-site *and per-environment* and never shared or committed.
- `diff -r envs/dev/sites envs/production/sites` (and `apps`) should only show promotions in flight
  (`helm.version`, `plugins`, image tags) — bundles are environment-agnostic (see below).
- **Staging holds only what is being verified** (reintroduced 2026-10-25; replaces the former dev1 rehearsal
  sites `<site>-rh`). A site is put on staging with production's config, production data is restored into it,
  dev's config is promoted onto it and compared (`wordpress-pipeline.sh staging-start` / `staging-upgrade`),
  then staging → production, then it is removed from staging (`staging-cleanup`). staging1 is small (5 × 8GiB; grown to 6 on 2026-11-20, then deliberately reduced to 5):
  at most 8 WordPress sites at once (`STAGING_MAX_SITES`). Staging infra is a light version (no Longhorn,
  `reclaimPolicy: Delete` StorageClasses, small Prometheus). Staging Secrets are sealed fresh per stay with
  staging1's key. PRs touching only `envs/staging/` (no CODEOWNERS) auto-merge. Apps get `overlays/staging/`
  (production-like, 1 replica, shared NFS read-only; never point staging at production data/services —
  metadatabase-v2 keeps dev settings on staging). See `docs/operations-flow.md` 「stagingでの確認」.

## Repository structure

- `envs/<env>/infra/` — catalog-repos (Bitnami ClusterRepo), longhorn-crd, longhorn bundles per
  environment (Longhorn upgrades promote env by env). NOTE: dev's fleet.yamls keep
  `helm.releaseName: base-infra-*` — those names adopt the Helm releases created under the old
  single-cluster GitRepo (`base-infra`); do not "clean them up" to match production, or Fleet
  will create duplicate releases that fight over the same resources.
- `envs/<env>/sites/<site>/fleet.yaml` — one WordPress site per directory; generated by
  `scripts/new-wordpress-site.sh <env> <site>`. Namespace/release/Secret names derive mechanically from
  the site name (`wordpress-<site>`). Each site sets `helm.releaseName` explicitly and
  `keepResources: true` (Fleet must never delete site data when a bundle disappears).
- `charts/ibid-wordpress/` — wrapper chart holding all-site defaults (standalone bundled MariaDB on
  the `harvester` StorageClass, digest-pinned images, `wordpressTablePrefix: tp_`, plugin-sync Job).
  The chart's own defaults (`service.type: LoadBalancer`, `longhorn-r1` wp-content, 1 replica) are
  overridden by every site fleet.yaml generated by `new-wordpress-site.sh`: wp-content on
  `nfs-external` (external NFS, RWX), Traefik Ingress + TLS, and 2 replicas in production. Published to
  `oci://ghcr.io/silver198545/charts/ibid-wordpress` by `release-chart.yaml` on merge. **Any values
  change requires bumping `Chart.yaml` version**; environments adopt it by bumping `helm.version` in
  their site fleet.yamls (that bump is the promotion unit).
- WordPress/MariaDB images are the upstream `docker.io/bitnami/*` images pinned by digest directly in
  the wrapper chart's values.yaml (Bitnami free images only offer a mutable `latest` tag since
  Broadcom's 2025 change; digests are how reproducibility is kept). There is no custom WordPress image
  build — a core update is a digest change in `charts/ibid-wordpress/values.yaml` + chart version bump.
- `images/<app>/` — build definitions for the custom apps under `envs/<env>/apps/`, published to GHCR
  by `build-<app>-image.yaml`.
- `rundeck/` — Rundeck job definitions, **generated** by `rundeck/generate-jobs.py` from `envs/dev/`
  (per-app jobs + WordPress jobs with a site selector; `validate` checks they are up to date). Jobs only
  call `scripts/` subcommands; production jobs wait for a human merge and never merge. See `docs/manual-rundeck.md`.
- `fleet-bootstrap/` — the two GitRepo definitions (manual apply to Rancher local; `.fleetignore`d).
- `scripts/` — `new-wordpress-site.sh <env> <site>` (scaffold a site bundle, required for every site),
  `seal-site-secrets.sh <env> <site>` (generate/migrate the 3 per-site Secrets as SealedSecrets under
  `envs/<env>/secrets/`, fresh random passwords per site per env; sealing is per-environment so files
  cannot be copied between envs), `bootstrap-site-secrets.sh <site>` (legacy direct-to-cluster
  creation, emergencies only), `deploy-wordpress.sh <env> <site>` (**break-glass only** —
  normal changes go through PR merge; pause the env's GitRepo before using it on production),
  `update-app-image.sh` (apps: `set-image` does image bump → build → dev in one run; then
  `deploy-staging` (auto-merged, apps stay resident on staging) and `deploy-production`), `bump-chart.sh [--update-images] "<title>"` (chart change/Bitnami digest bump →
  publish → all dev sites' `helm.version`, one run), `capture-plugins.sh <site...|all>` (record the
  plugins currently installed on dev — versions, active/inactive — into the sites' fleet.yaml; Rundeck `0-dev-plugin-capture`),
  `plugin-check.sh` (report-only; Rundeck `tools/plugin-check` notifies Slack weekly: vulnerable versions highlighted,
  uncaptured dev changes), `bump-plugins.sh <site...|all>` (operator-only: bump pins to latest WordPress.org versions), `wordpress-pipeline.sh` (WP pipelines: production content → dev site, staging
  start/upgrade/cleanup, staging → production promotion that waits for a human merge). `auto-update.yaml` runs `bump-chart.sh --update-images` weekly (dev only; production still via promote).
  Plugin updates are **not** automatic (since 2026-11-09): site admins (`wpadmins`) update and test plugins in the
  **dev wp-admin**, then capture the versions into Git (`capture-plugins.sh`) and promote as usual. All sites pin their
  WordPress.org plugins in fleet.yaml; the chart's plugin-sync Job never downgrades (0.7.7+), so un-captured dev updates survive. These scripts auto-merge dev-only and staging-only PRs; see branch protection below.
- `docs/` — manual runbooks for steps Fleet cannot automate. Always check these before changing
  behavior they document, and update them when the corresponding config changes. `docs/runbook/` holds
  the short, steps-only operator runbooks (new site, WP update, new app, app update, troubleshooting);
  when a procedure changes, update both the detailed doc and the runbook. Key one:
  `docs/manual-multi-env.md` (environment setup, dev1 migration, promotion operation, break-glass).

## Key architectural facts to know before editing

- **LoadBalancer IPs come from the Harvester Cloud Provider, not MetalLB.** MetalLB was deliberately
  removed (see `docs/manual-harvester-loadbalancer.md`). IP allocation needs an `IPPool`
  (`loadbalancer.harvesterhci.io`) per guest cluster on the **Harvester management cluster** — outside
  this repo's scope. WordPress bypasses Traefik entirely (own LoadBalancer Service).
- **Never put passwords in fleet.yaml / Git.** Credentials are injected via pre-created Secrets
  referenced through `existingSecret` and `helm.valuesFrom.secretKeyRef`
  (`wordpress-<site>-mariadb-upgrade-values` — exists because Bitnami's mariadb subchart demands
  `auth.rootPassword`/`auth.password` on Helm upgrade even with `existingSecret`; rotating mariadb
  passwords requires updating this secret too, or the next apply fails with `PASSWORDS ERROR`).
  Since the wrapper chart, this secret's values.yaml must be nested under a top-level `wordpress:` key.
- **Site values nest under `wordpress:`.** The Bitnami chart is a dependency of `ibid-wordpress`, so
  every value that used to be top-level now lives under `wordpress:` in fleet.yaml `helm.values`, the
  upgrade-values secret, and the wrapper chart's values.yaml.
- **`keepResources: true` is mandatory** on infra and site bundles: bundle deletion or GitRepo
  re-pointing must never cascade into uninstalling Longhorn or deleting site PVCs. Site deletion is a
  documented manual procedure (`docs/manual-wordpress.md`).
- **Site/app bundles are environment-agnostic files** so promotion is a plain directory copy. Never
  hardcode an environment name or env-specific value in the shared part: site ingress hostnames use
  `<site>.${ .ClusterLabels.env }.ibid.lan` (Fleet values templating; `validate` rejects literals),
  env-specific site values go in fleet.yaml `targetCustomizations` (`dev`/`production` entries
  selected by the `env` cluster label), and apps keep dev values in their manifests with production
  differences in `overlays/production/*_patch.yaml`. See `docs/operations-flow.md` 「環境差分の書き方」.
- **Do not set `WORDPRESS_TABLE_PREFIX` via `extraEnvVars`** — use `wordpressTablePrefix` only
  (duplicate env var causes an apply error).
- **`wp-config.php` persists on the volume and is not regenerated once created.** Changing
  `wordpressTablePrefix` (or other first-run-only settings) after install has no effect until the
  WordPress and MariaDB PVCs are recreated — see `docs/manual-wordpress-restore.md`.
- **RWX volumes require `nfs-common` on every node** (`nfs-external` and Longhorn RWX both mount NFS).
  Baked into the node-pool User Data (`docs/manual-node-ntp.md`). New/recreated clusters follow the
  checklist in `docs/manual-multi-env.md` 「2. クラスタの新規作成」 (SSD image for control-plane,
  chrony, anti-affinity, second NIC, chartValues).
- **Guest nodes need `kernel.apparmor_restrict_unprivileged_unconfined = 0`** (`/etc/sysctl.d/99-ibid-apparmor-containers.conf`).
  From Ubuntu kernel 7.0.0-44, containers cannot signal their own processes otherwise (Bitnami MariaDB dies with
  `kill: Permission denied`). Kernels arrive via unattended-upgrades (kept on deliberately) and take effect on the next reboot; kured
  (`envs/<env>/infra/kured/`, dev1 only so far) reboots nodes one at a time in a fixed window so new kernels hit dev1
  first (`docs/manual-kured.md`). Applied to
  all three clusters (2026-12-04/06), not yet in the node-pool User Data. This relaxes a node-wide AppArmor hardening (unprivileged
  processes may `change_profile`, weakening the unprivileged-userns restriction); accepted because the nodes are
  Kubernetes-only VMs without interactive users. Read the impact and rationale in `docs/manual-node-ntp.md`
  「AppArmorのsysctl」 before changing it or the User Data. Guest VM IPs come from
  DHCP (kea on dhcp1) with per-MAC reservations; recreated VMs get new MACs and need new reservations
  (`docs/manual-multi-env.md`).
- **WordPress pods cannot reach `134.160.65.0/24` (the old public servers and SMTP) in any environment** —
  a temporary Calico `GlobalNetworkPolicy` (`envs/<env>/infra/egress-deny/`, since 2026-11-10) until operation
  on this platform is finalized. As a known side effect, production wp-cron (loopback via the public URL) and
  SMTP mail are not working. Kubernetes NetworkPolicies cannot do this (Bitnami's allows all egress). See
  `docs/manual-egress-deny.md`.
- **WordPress data is not covered by the guest Longhorn recurring backups** (DB on `harvester`,
  wp-content on `nfs-external`); see `docs/roadmap.md` item 5 before relying on Longhorn backups.
- **Fleet bundle names are truncated at 53 chars** (`<gitrepo>-<path-with-dashes>`, longer names get a
  hash suffix). With the `ibid-production-envs-production-infra-` prefix (38 chars), any production
  infra directory name over 15 chars produces a truncated bundle name, and `dependsOn` by full name
  silently fails with `no bundles matching labels`. Reference such bundles via fleet.yaml `labels:` +
  `dependsOn.selector` instead (include an env label — all environments' bundles share fleet-default).
  See `envs/production/infra/monitoring/fleet.yaml`.
- Chart/image versions are pinned explicitly (chart `version` in each site fleet.yaml, image digests in
  the wrapper chart / Dockerfile). Bump deliberately, dev first, then promote.
- The `validate` workflow rejects site fleet.yamls missing `keepResources`/`releaseName`/`version` or
  containing password-like keys.

## Making changes

- Changes enter through **dev** (`envs/dev/…` or `charts/`/`images/` + a dev version bump) and promote
  outward via the `promote` workflow's PRs. Never edit `envs/production/**` directly except through a
  promotion PR or a deliberate, documented hotfix.
- Fleet bundle directories are self-contained (`defaultNamespace`/`targetNamespace` + `helm:` block or
  raw manifests). New apps mirror the existing pattern: separate directory per environment under
  `envs/<env>/`, own `fleet.yaml`, README entry.
- If a change requires a manual, non-Git-tracked step (creating a Secret, an IPPool, a GitHub setting,
  making a GHCR package public), document it under `docs/` and link it from `README.md`.
- Non-bundle directories must stay listed in `.fleetignore` so a broad GitRepo can never apply them.

## Commit convention

**All commit messages must be written in Japanese**, format `種類: 日本語での変更内容の説明`.

Types: `feat` (機能追加), `fix` (修正), `perf` (パフォーマンス), `refactor` (リファクタリング),
`docs` (ドキュメント), `style` (スタイル), `test` (テスト), `chore` (雑務)

Examples:
- `feat: ケージ移動システムに体重測定機能を追加`
- `fix: カメラステータス更新時の競合状態を解決`
