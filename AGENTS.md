# tamper-demo-app

授業用の改ざんデモ。`frontend/`（ビルドなしの素の JS）と `worker/`（Cloudflare Worker, TypeScript）。

## Commands

Node.js 24.15+ (24.x) or 26+. npm の依存は `worker/` にだけある。

- 全チェック: `./scripts/check.sh`（test・typecheck・lint・lint:frontend。node_modules が無ければ `npm ci` する）
- ブラウザ E2E 込み: `./scripts/check.sh --browser`（初回に Chromium をダウンロードする）
- ローカル起動: `./scripts/dev.sh`（Worker :8787、frontend :5500。初回は `setup-local.sh` も実行される）
- 個別コマンドは `worker/AGENTS.md` を参照
- `npm ci` と Chromium のダウンロードはネットワークが必要。ネットワークが無い環境では、許可を得てから実行する。

## Rules

- `scripts/deploy-worker.sh` と `scripts/setup-pages.sh` は本物の Cloudflare / GitHub アカウントを操作する。頼まれたときだけ実行する。
- `worker/.dev.vars` と `worker/wrangler.production.jsonc` はトークンや本番設定を含むので読まない・コミットしない。
- `worker/wrangler.jsonc` はローカル専用。本番設定は `wrangler.jsonc.example` から deploy スクリプトが生成するので、本番向けの変更は example 側に入れる。
- `frontend/js/config.js` の本番 `API_BASE_URL` は deploy スクリプトが書き換える。手で別の値にしない。
- frontend の lint は worker の eslint 設定を使う（`npm run lint:frontend`）。frontend に package.json を足さない。
- 投稿本文は `textContent` で表示する。`innerHTML` に入れない（XSS 対策）。
- AI には追記する 1 文だけを作らせ、原文はサーバー側でそのまま保存する。本文全体を AI に書き換えさせる変更はしない。
- `worker/db/schema.sql` は `IF NOT EXISTS` で再適用される前提。既存テーブルの列変更は別のマイグレーション SQL が必要。

## Pitfalls

- ローカルの画面は `http://127.0.0.1:5500/` で開く。`localhost` だと接続先がローカル Worker に切り替わらず、CORS でも弾かれる。
- テストは Workers AI をモックし、D1 の SQL を `node:sqlite` のメモリ DB で実行する（`worker/test/fixture.mjs`）。D1 固有の挙動はテストでは再現されない。
- ドキュメントと UI の文言は日本語。

## Done

- `./scripts/check.sh` が成功する。frontend の画面を変えたときは `--browser` も通す。
- 挙動や手順を変えたら README.md の該当箇所も更新する。
