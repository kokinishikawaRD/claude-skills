# web-page-visualdesign-audit

WebページのUX・アクセシビリティ・ビジュアルデザイン・パフォーマンス・SEOを総合評価するスキル。

指定したURLをPlaywrightで開き、スクリーンショット・DOMツリー・PageSpeed Insightsのデータを収集したうえで、6つの評価フレームワークに基づいて課題を日本語でリストアップします。

---

## 何を評価するか

| 観点 | フレームワーク |
|---|---|
| UX | [Nielsen の10ヒューリスティクス](https://www.nngroup.com/articles/ten-usability-heuristics/) |
| アクセシビリティ | [WCAG 2.2](https://www.w3.org/TR/WCAG22/)（A / AA / AAA） |
| ビジュアルデザイン（レイアウト） | CRAP原則（Contrast / Repetition / Alignment / Proximity） |
| ビジュアルデザイン（インタラクション） | [Don Norman 7原則](https://www.interaction-design.org/literature/topics/don-norman) |
| パフォーマンス | [Core Web Vitals](https://web.dev/articles/vitals)（LCP / INP / CLS） |
| SEO | [Google 検索セントラル](https://developers.google.com/search/docs) |

---

## 2つのモード

| モード | 内容 | 所要時間 |
|---|---|---|
| **クイックモード** | 🔴重大項目のみ（H1〜H4 / WCAG-A / CWV実測値 / SEOメタ情報） | 約3分 |
| **フルモード** | 全チェックリスト（H1〜H10 / WCAG全項目 / CRAP / CWV / SEO全項目） | 約10分 |

---

## こんなときに使う

- 「このサイトの課題を挙げて」
- 「Webページを分析して」
- 「UXを評価して」
- 「改善点を教えて」
- 「サイト診断して」
- 「使いやすさをチェックして」
- URLを貼り付けて「どう思う？」「課題は？」

---

## 出力サンプル

```
# Webページ課題レポート
対象URL: https://example.com
分析日: 2026-03-18

## サマリー
🔴 重大: 3件 / 🟡 中程度: 7件 / 🟢 軽微: 4件

## UX（ニールセンの10ヒューリスティクス）
- 🔴 ローディング表示の欠如: フォーム送信後の状態が不明 [H1: システム状態の視認性]
  ⚠️ 影響: ...
  💡 対応策: ...

## パフォーマンス（Core Web Vitals）
| 指標 | モバイル | デスクトップ | 判定 |
|---|---|---|---|
| LCP | 4.2s | 1.8s | 🔴 |
...
```

---

## 自動保存

評価レポートは完了後、RightDesignInc. Notionワークスペースの `Web Production Projects` データベースに自動保存されます。

---

## 関連スキル

- `/web-page-wireframe-audit` — 情報構造・読み進めやすさに特化した評価
