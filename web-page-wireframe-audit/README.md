# web-page-wireframe-audit

Webページの情報構造と読み進めやすさを評価するスキル。

セクションの並び順・各セクション内の情報レイアウトが、読者に伝わりやすい構造になっているかを、確立されたWebデザイン評価フレームワークに基づいて診断します。

---

## 何を評価するか

- **ページ全体の情報フロー** — セクションの並び順が読者の理解プロセスと一致しているか
- **セクション内の情報レイアウト** — 見出し→説明→根拠・図の順で整理されているか
- **改善後の理想的な並び順** — チャンクマップと比較した具体的な再構成案

> アクセシビリティ・ビジュアルデザイン・SEO は `/web-page-visualdesign-audit` の担当です。

---

## 使用フレームワーク

| フレームワーク | 評価の観点 |
|---|---|
| [AIDA モデル](https://en.wikipedia.org/wiki/AIDA_(marketing)) | ページ内の情報提示順序 |
| [LIFT Model](https://conversion.com/framework/the-lift-model/) | 不安解消・Urgency・Clarity・Distraction |
| [逆ピラミッド構造](https://en.wikipedia.org/wiki/Inverted_pyramid_(journalism)) | セクション内の重要情報の先頭配置 |
| [F-pattern](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/) | 段落・行の先頭に重要情報があるか |
| [Gestalt 原則](https://www.smashingmagazine.com/2014/03/design-principles-visual-perception-and-the-principles-of-gestalt/) | 要素のグルーピング・関連情報の近接配置 |
| [認知負荷理論](https://en.wikipedia.org/wiki/Cognitive_load) | 1セクションで処理させる概念量 |
| [Miller's Law](https://lawsofux.com/millers-law/) | リスト・選択肢・ステップ数（7±2） |

---

## こんなときに使う

- 「このページ読みやすいか評価して」
- 「構成の流れをチェックして」
- 「セクション順序が適切か見て」
- 「なぜこの情報がここにあるか分かりにくい」
- 「コンテンツの伝わりやすさを診断して」
- 「ページの情報設計を評価して」

---

## 出力サンプル

```
## 読みやすさ評価レポート: [ページタイトル]
URL: https://example.com
ページ種別: LP
DOM取得: Tier 1

### チャンクマップ
| # | セクション見出し | 役割 | 評価 |
|---|---|---|---|
| 1 | ファーストビュー | ヒーロー | ✅ |
| 2 | 機能紹介 | 価値提示 | ❌ |
...

### ページ全体の流れ
【読者の理解プロセス】    【現在の構成】
① 何のサービスか？  ←→  #1（不十分）
...

ページ構成: 3/5 | セクション内レイアウト: 4/5
```

---

## 関連スキル

- `/web-page-visualdesign-audit` — UX・アクセシビリティ・デザイン品質・パフォーマンス・SEO の評価
