# 調査知見

- 2026-12-20: TypeScript 7.1.2とBun 1.5.0へ移行し、ESLintをBunネイティブlintへ置換した。Vite 8.4.4とReact Router 8.5.5で監査0件、native lint／format・型検査・React renderer test・本番buildが成功した。
- ReactとReact DOMはpeer範囲内でも版が違うと実行時error #527で描画停止する。常に完全同一versionへ同時更新し、実renderer testと本番buildのブラウザー表示を確認する。
- `@mui/icons-material` と `@mui/material` は同じmajorへ同時更新する。片方だけでは `createSvgIcon` export不一致でbuildが失敗する。
- `eslint-plugin-react-hooks` v7のflat configは `configs.flat['recommended-latest']` を使う。新ruleはeffect順序やeffect内setStateの実装修正で満たし、ruleを無効化しない。
- TypeScript 7はtypescript-eslintのpeer範囲外なので対応まで6系を維持する。`bun audit fix` だけで残る間接依存はoverrideとlockfileを同時更新する。
- 2026-10-31の依存監査では、`eslint-plugin-react-hooks` 経由のZodとminimatchが検出された。修正版へoverrideし、Bun 1.3.8の監査とlint・型・実レンダラー・buildを確認した。
- Pagesの公開経路はbranch出力でなくActions workflow。未commitのlocal成果物を配信せず、認証済みCLIでmainのdeploy workflowを起動する。
