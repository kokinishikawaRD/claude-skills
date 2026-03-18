---
name: web-page-wireframe-audit
description: Webページのセクション構成の順序と、各セクション内の情報レイアウトが「読み進めた人間に伝わりやすい構造」になっているかを評価するスキル。AIDA モデル・LIFT Model・F-pattern・Gestalt原則・認知負荷理論・Miller's Lawなど確立されたWebデザイン評価手法を根拠として組み込んでいる。/web-page-auditとの併用が前提で、アクセシビリティ・デザイン品質・SEOはweb-page-auditに任せ、「情報の流れと理解しやすさ」に特化する。URLを指定するだけでPlaywrightによるDOM解析・スクリーンショット取得を行い、(1)全セクションをチャンクとしてマッピングし、(2)各チャンクの内部レイアウト評価、(3)ページ全体の流れと理想的な並び順を提案する。「このページ読みやすいか評価して」「構成の流れをチェックして」「セクション順序が適切か見て」「なぜこの情報がここにあるか分かりにくい」「コンテンツの伝わりやすさを診断して」「ページの情報設計を評価して」などの場面で必ず使うこと。
---

# Web Page Readability Audit

指定したWebページの「読み進めやすさ・伝わりやすさ」を評価するスキル。

**アクセシビリティ・デザイン品質・SEOは `/web-page-audit` の担当**。このスキルは情報構造に特化する。

> **`/web-page-audit` との境界ルール**
> 視覚要素を評価するのは「それが情報の流れや理解に影響する場合のみ」に限る。
> - ✅ 評価する: セクション間の背景色変化が多すぎて情報の区切りが読めない、ステップ番号がなく順序関係が不明
> - ❌ 評価しない: 色コントラスト比、フォントサイズの可読性、altテキストの有無、CTAのボタンデザイン

---

## 実行手順

### Step 1: URLとページ種別を確認する

URLが未指定の場合は「評価したいページのURLを教えてください」と聞く。

URLが確認できたら、`references/checklist.md` の「ページ種別判定」を参照してページの種別（LP・記事・企業サービスページ・ドキュメント）を特定する。**種別によって評価基準が異なるため、必ずこの判定を行う。**

### Step 2: ページを取得する

Playwright でページを開き、以下を **この順で** 取得する。

**① フルページスクリーンショット**（セクション間の視覚的区切り・情報密度の把握に使う）

**② DOM構造の取得 — 3段階フォールバック付き**

```javascript
// === Tier 1: セマンティック要素で取得 ===
let chunks = [...document.querySelectorAll('section, article')]
  .filter(el => el.querySelector('h1,h2,h3'))
  .map((el, i) => ({
    tier: 1,
    index: i + 1,
    heading: el.querySelector('h1,h2,h3')?.innerText.trim().substring(0, 60) || '（見出しなし）',
    headingTag: el.querySelector('h1,h2,h3')?.tagName || '',
    subHeadings: [...el.querySelectorAll('h3,h4')].map(h => h.innerText.trim().substring(0, 40)),
    paragraphs: [...el.querySelectorAll('p')].slice(0, 2).map(p => p.innerText.trim().substring(0, 100)),
    hasImage: el.querySelectorAll('img, figure, svg').length > 0,
    hasCta: el.querySelectorAll('a[href], button').length > 0,
  }));

// === Tier 2: h1/h2 をアンカーにして取得（Tier 1 が 3 件未満の場合） ===
if (chunks.length < 3) {
  const seen = new Set();
  chunks = [...document.querySelectorAll('h1, h2')]
    .map((h, i) => {
      const container = h.closest('[class]') || h.closest('div') || h.parentElement;
      const key = container?.className || container?.id || i;
      if (seen.has(key)) return null;
      seen.add(key);
      return {
        tier: 2,
        index: i + 1,
        heading: h.innerText.trim().substring(0, 60),
        headingTag: h.tagName,
        subHeadings: container ? [...container.querySelectorAll('h3,h4')]
          .filter(h3 => h3 !== h)
          .map(h3 => h3.innerText.trim().substring(0, 40)) : [],
        paragraphs: container ? [...container.querySelectorAll('p')].slice(0, 2)
          .map(p => p.innerText.trim().substring(0, 100)) : [],
        hasImage: container ? container.querySelectorAll('img, figure').length > 0 : false,
        hasCta: container ? container.querySelectorAll('a[href], button').length > 0 : false,
      };
    })
    .filter(Boolean);
}

// === Tier 3: 見出し構造のみ取得（Tier 2 も失敗した場合） ===
if (chunks.length < 3) {
  chunks = [...document.querySelectorAll('h1,h2,h3')]
    .map((h, i) => ({
      tier: 3,
      index: i + 1,
      heading: h.innerText.trim().substring(0, 60),
      headingTag: h.tagName,
      subHeadings: [],
      paragraphs: [],
      hasImage: false,
      hasCta: false,
    }));
}

const result = {
  usedTier: chunks[0]?.tier || 0,
  totalChunks: chunks.length,
  chunks,
};
return result;
```

> **Tier 確認**: 取得後に `usedTier` を確認する。Tier 3 になった場合は、スクリーンショットを主な情報源として評価を進める。

### Step 3: チャンクマップを作成する

取得したチャンク一覧を、`references/checklist.md` の「ページ種別ごとの理想的な読者の理解プロセス」と照合しながら、以下の表を作成する。

| # | セクション見出し | 役割 | 評価 |
|---|---|---|---|
| 1 | ... | ... | ✅ or ❌ or — |

- **チャンク番号**: DOMのインデックス番号ではなく、**取得順の連番（#1 から始まる整数）** を使う。DOM上の欠番・ギャップは無視してよい。チャンクマップとチャンク別評価で同じ番号を使うことで、レポートとページを対照しやすくする。
- **役割**: `references/checklist.md` の「役割ラベル一覧」から選択する。ラベル一覧にない場合は近い表現で補完し、次回のチェックリスト更新候補として記録する。
- **評価**: そのチャンクが「現在の位置にあることが読者の理解を助けているか」を1行で判定する。評価記号は ✅ / ❌ / — の3種のみ使用する。

### Step 4: チャンク別評価を行う

チャンクマップの **全チャンク** について、`references/checklist.md` の該当基準を参照しながら詳細評価を行う。

**必須ルール（絶対に守ること）:**
- **チャンク番号の昇順（#1 → #2 → #3 …）で必ず記述する。** 順序を入れ替えると読者がレポートとページを対照しにくくなるため、チャンクマップと同じ並び順を維持する。
- **✅ も ❌ も全チャンク記述する。** 良い点だけのチャンクでも、悪い点だけのチャンクでも省略しない。読者がどのセクションも確認できることが重要。
- フッター情報（会社概要・お知らせなど）のみ評価対象外（— ）としてスキップしてよい。FAQ・不安解消セクションは評価対象とする。
- **✅ の場合は `**効果**` のみ記載する。** 改善案は不要。
- **❌ の場合は `**効果**`（悪影響の説明）と `**改善案**` の両方を必ず記載する。**
- **`**影響**` という項目名は使用禁止。** ✅/❌ どちらも `**効果**` に統一する。
- **効果・改善案の内容は簡潔な1文に収めず、読者への影響や改善の意図を具体的・丁寧に説明する。**
- **評価記号は ✅ / ❌ / — の3種のみ使用する。** ⚠️ など中間記号の使用は禁止。1つのチャンクに良い点と問題点が混在する場合は、✅ と ❌ を同一チャンク内で両方記述する。

**評価の2軸（どちらも評価する）:**
1. **配置適性**: そのセクションが「現在の位置」にあることが読者の理解を助けているか（→ チャンクマップの評価に反映）
2. **内部品質**: セクション内の情報が「見出し → 説明 → 根拠/図」の順で整理されているか（→ チャンク別評価で詳述）

チャンクマップの評価記号は「配置適性」を基準に判定する。内部品質の問題は配置が正しくても ❌ になりうる。

評価フォーマット（チャンクごとに以下を繰り返す）:

```
### チャンク #N — [見出し]

✅ [良い点のタイトル]
**効果**: [この良い点が読者の理解・意思決定にどう貢献しているか、具体的に丁寧に説明する]

| 参照手法 | リンク |
|---|---|
| [判断の根拠となった手法名] | [URL] |

❌ [問題のタイトル]
**効果**: [この問題が読者の理解・意思決定にどのような悪影響を与えるか、具体的に丁寧に説明する]
**改善案**: [何をどのように改善すべきか、理由も含めて丁寧に説明する]

| 参照手法 | リンク |
|---|---|
| [判断の根拠となった手法名] | [URL] |
```

1つのチャンクに✅と❌が混在する場合は両方記述する。

**参照手法テーブルの選び方（どの手法を記載するか）:**

| 評価の種類 | 使う手法 |
|---|---|
| ページ内の情報提示順序・AIDA流れ | AIDA モデル |
| 不安解消・Urgency・Clarity・Distraction の問題 | LIFT Model |
| セクション内の情報順序（重要情報が先頭にあるか） | 逆ピラミッド構造 |
| 段落・行の先頭に重要情報があるか | F-pattern |
| 要素のグルーピング・関連情報の近接配置 | Gestalt 原則 |
| 1セクションで処理させる概念が多すぎる | 認知負荷理論 |
| リスト・選択肢・ステップ数が多すぎる（7±2超過） | Miller's Law |

複数の手法が該当する場合は、テーブルの行を増やして全て記載する。

**各手法のURL:**
- AIDA モデル: `https://en.wikipedia.org/wiki/AIDA_(marketing)`
- LIFT Model: `https://conversion.com/framework/the-lift-model/`
- 逆ピラミッド構造: `https://en.wikipedia.org/wiki/Inverted_pyramid_(journalism)`
- F-pattern: `https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/`
- Gestalt 原則: `https://www.smashingmagazine.com/2014/03/design-principles-visual-perception-and-the-principles-of-gestalt/`
- 認知負荷理論: `https://en.wikipedia.org/wiki/Cognitive_load`
- Miller's Law: `https://lawsofux.com/millers-law/`

### Step 5: ページ全体の流れを評価する

以下の2つを出力する。

**① 現在の構成と読者の理解プロセスのズレを示すマップ**

```
【読者の理解プロセス】          【現在の構成】
① 何のサービスか？     ←→    #1 H1（不十分）
② どう実現するか？     ←→    #3 4ステップ
③ なぜ信頼できるか？   ←→    #2, #4〜#8（長い）
...
```

**② 改善後の理想的な並び順**

| 順序 | 内容 | 対応する現チャンク |
|---|---|---|
| ① | ファーストビュー（誰に・何を・なぜ） | #1（修正必要） |
| ② | ... | ... |

### Step 6: スコアを計算してレポートを出力する

スコアを算出する前に、**以下の数値を明示的にカウントして記録する**。

```
有効チャンク数 = 総チャンク数 - 評価対象外（—）チャンク数
❌チャンク数  = チャンク別評価で ❌ マークが1つ以上ついたチャンクの数
❌割合       = ❌チャンク数 ÷ 有効チャンク数 × 100%
セクション内レイアウトスコア = checklist.md の表に従い ❌割合から機械的に決定する
```

スコアは `references/checklist.md` の「スコア計算式」を参照して算出する。**表の区分に基づいて機械的に決定し、判断による増減は禁止**。

### Step 7: Notionページを作成する（必須・スキップ禁止）

評価レポートが完成したら、**必ずNotionデータベースに新規ページを作成する**。ユーザーから指示がなくても自動で実行する。

**データベースID**: `e69ab70225d3447a818dee7e828a9d71`

**作成ルール:**
- 既存ページの上書きは禁止。毎回 **新規ページ** として追加する。
- ページタイトル: `[サイト名] — 読みやすさ評価レポート [評価日]`
- ページの内容は出力フォーマットと同一構成で記載する。
- チャンク別評価は **チャンク番号の昇順** で記述する（Step 4 と同じ順序）。

**Notionページ作成後**: 作成したページのURLをユーザーに必ず伝える。

---

## 出力フォーマット

```markdown
## 読みやすさ評価レポート: [ページタイトル]
URL: [URL]
ページ種別: [LP / 記事 / 企業サービスページ / ドキュメント]
DOM取得: Tier [1/2/3]

### 📚 評価に用いた手法

| 手法 | 参照リンク |
|---|---|
| AIDA モデル | [Wikipedia](https://en.wikipedia.org/wiki/AIDA_(marketing)) |
| LIFT Model | [Conversion.com](https://conversion.com/framework/the-lift-model/) |
| 逆ピラミッド構造 | [Wikipedia](https://en.wikipedia.org/wiki/Inverted_pyramid_(journalism)) |
| F-pattern | [Nielsen Norman Group](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/) |
| Gestalt 原則 | [Smashing Magazine](https://www.smashingmagazine.com/2014/03/design-principles-visual-perception-and-the-principles-of-gestalt/) |
| 認知負荷理論 | [Wikipedia](https://en.wikipedia.org/wiki/Cognitive_load) |
| Miller's Law | [Laws of UX](https://lawsofux.com/millers-law/) |

---

## 🗺️ チャンクマップ

| # | セクション見出し | 役割 | 評価 |
|---|---|---|---|
| 1 | ... | ... | ✅/❌ |
...

---

## 📍 チャンク別評価

### チャンク #N — [見出し]
[✅ or ❌ 評価]
...

---

## 📊 ページ全体の流れ

### 現在の構成と読者の理解プロセスのズレ

[マップ]

### 改善後の理想的な並び順

| 順序 | 内容 | 対応する現チャンク |
|---|---|---|
...

---

## 総評

**ページ構成: X/5 | セクション内レイアウト: X/5**

最優先の改善点:
1. [最も影響が大きい改善]
2. [次に重要な改善]
3. [あれば3つ目]
```

---

## 注意事項

- **Tier 3 になった場合**: スクリーンショットを主な情報源として使い、DOM情報不足の旨をレポートに明記する
- **チャンク数が多いページ（15以上）**: チャンクマップは全件作成し、チャンク別評価も全件（✅ ❌ 両方）記述する。ページが長くなってもスキップしない
- **評価の視点**: 「デザイナーとして見る目」ではなく、「初めてページを読む一般ユーザー」として読んだときの理解しやすさを評価する
- **Notionページ**: 評価完了後は必ず作成する。作成忘れ・上書きは禁止
