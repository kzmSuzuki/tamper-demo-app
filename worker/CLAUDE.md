# worker

Run these in `worker/`.

- Test: `npm test`
- Single test: `node --test --test-name-pattern="<test name regex>" test/worker.test.mjs`
- Typecheck: `npm run typecheck`
- Lint: `npm run lint`（frontend は `npm run lint:frontend`）
- Browser E2E: `npx playwright install chromium` の後に `npm run test:browser`
- Local D1 schema: `npm run db:local`

## Pitfalls

- テストは `src/*.ts` を Node の型ストリッピングで直接 import する。enum・namespace・パラメータプロパティなど、型を消すだけで動かない TS 構文は使わない。
- 相対 import には `.ts` 拡張子を付ける（`./db.ts`）。
- `tsc` の対象は `src/` だけ。`test/*.mjs` は型チェックされない。
