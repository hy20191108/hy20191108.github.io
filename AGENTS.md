# Project Notes

## Jekyll / GitHub Pages 開発ルール

- `jekyll-redirect-from` 競合: `redirect_from: /jp/` と `jp/index.md` の `redirect_to: /` は同一ファイルを生成して衝突する。どちらか一方に統一する
- canonical は `jekyll-seo-tag` が生成する1箇所に統一する。hreflang は `_includes/head.html` で管理する。
- 検査と公開の手順・条件は `README.md` と `.github/workflows/build.yml` を参照する。
- 言語スイッチャー: `<nav aria-label="Change language">` + リンクに `lang=` と `hreflang=` をセットで付ける
