# riken_brc_advanced_search (https://github.com/PENQEinc/riken_brc_advanced_search,
# vue3-main-rikenブランチ)のNuxt 3 SSRサーバーを実行するイメージ。
#
# ビルド元はこのリポジトリ管理外のアプリ(プライベートリポジトリ)。
# 「何が動いているか」をコミットSHAで固定する運用は 他の images/<app>/ と同じだが、
# 認証情報をDockerイメージのレイヤー履歴に残さないため、ソース取得は
# Dockerfile内でgit cloneせず、.github/workflows/build-brc-advanced-search-image.yaml の
# actions/checkoutステップ(SRC_REFファイルの内容をrefに指定)で行い、
# ビルドコンテキストの app/ ディレクトリとして渡す。
# GHCRへの公開は mainへのマージで同ワークフローが行う:
#   ghcr.io/silver198545/brc-advanced-search:<TAGファイルの内容>
#
# 実運用(PENQEinc側サーバー)ではPM2 + `nuxt start`(node_modules込みのフル構成)で
# 稼働実績があり、K8sでのプロセス並列化もPM2のclusterモードではなくDeploymentの
# replicasで行う方針にしている。
#
# 実行イメージにはビルド結果の .output/ だけを入れ、Nitroのサーバーを node で直接起動する
# (2.0.0-r10、2026-12-07〜。暫定対応): アプリの package.json が開発用のパッケージを
# dependencies に入れており npm prune --omit=dev でも落ちないため、node_modules ごと入れると
# 実行時に使わないパッケージまでイメージに入り、週次の脆弱性チェックの対象になる。
# .output/ はnode-serverプリセットで自己完結しており(必要な依存は .output/server/node_modules)、
# `nuxt start` も中身は `node .output/server/index.mjs` と同じ(.output/nitro.json の preview)。
# アプリ側で依存が整理されたら、この方式のままでよいか見直す。
#
# 全リクエストが "Nuxt I18n server context has not been set up yet" で
# 500になる問題の根本原因はアプリ側で特定済み: package.json固定の
# @nuxtjs/i18n@^10.3.0(2026-05-19付のバージョンアップコミットで導入)が
# Nuxt 4前提のバージョンで、本アプリのNuxt 3.14.1592とは非互換だった
# (i18nのサーバープラグインがuseRuntimeConfig(event)を呼ぶ際に
# event.context.nitroが未初期化のタイミングで実行され例外になる)。
# @nuxtjs/i18n@8.5.6(Nuxt3互換)へ戻すことで解消することを確認済み。
# アプリ側package.jsonの恒久修正はまだコミットされていないため、
# 反映されるまでの暫定対応としてビルド時に個別バージョンへ上書きする。
# アプリ側でpackage.json/package-lock.jsonの修正がコミットされたら、
# このRUN npm install @nuxtjs/i18n@8.5.6 は削除しSRC_REFをそのコミットに
# 更新すること。
#
# 更新手順:
#   1. アプリ側(vue3-main-rikenブランチ)の取り込みたいコミットのSHAを SRC_REF に書く
#   2. TAG を上げる(例: 2.0.0-r0 → 2.0.0-r1)
#   3. PR→マージでイメージが公開されたら、envs/dev/apps/brc-advanced-search/deployment.yaml の
#      image タグを切り替え、dev確認後にstaging/productionへ手動で反映する
#      (promoteワークフローは envs/<env>/sites/ のみが対象のため、apps/ は
#      docs/manual-apps.md の手順に従い手動でコピーする)
FROM node:26.12.1-bookworm AS build

WORKDIR /app
COPY app/ .
RUN npm install
# 暫定対応(このDockerfile冒頭のコメント参照): Nuxt4前提の@nuxtjs/i18n@10.3.0を
# Nuxt3互換の8.5.6へ個別に戻す。
RUN npm install @nuxtjs/i18n@8.5.6
# ビルドスクリプトがNODE_OPTIONS=--max_old_space_size=8192を指定している
# (Viteビルドがメモリを要求するため)。
RUN npm run build

FROM node:26.12.1-bookworm-slim
WORKDIR /app
ENV NODE_ENV=production
# Nitroのサーバーが待ち受けるホスト/ポート。Service/Deploymentからの到達性のため明示する。
ENV HOST=0.0.0.0
ENV PORT=3000
# ビルド結果だけを入れる(ソース・.git・node_modules は入れない。冒頭のコメント参照)。
COPY --from=build --chown=node:node /app/.output ./.output
USER node
EXPOSE 3000
CMD ["node", ".output/server/index.mjs"]
