# 使用例・出力サンプル集

各スキルを「どう頼むと」「何が返ってくるか」を実例で示すページ。README は仕様、こちらは実際の見え方を扱う。

## 凡例

| 記号 | 意味 |
|---|---|
| 🟢 **実物** | このリポジトリに実在するファイル・画像 |
| ⚪ **作例** | 架空の題材で、スキルが定める形式に沿って書き起こしたもの。実際の調査結果や PR ではない |

---

## pdf-booklet

### 依頼文

```
原稿をPDFにして
```

同じ原稿を、テンプレートを差し替えるだけで別デザインに書き出せる。以下は 🟢 **実物** — すべて同一の原稿 [`pdf-booklet/docs/sample.md`](https://github.com/tttdddkkk/claude-skills/blob/main/pdf-booklet/docs/sample.md) から生成したもの。

#### `soft-ui-chapter-color`

明朝ディスプレイ体、章ごとに変わるアクセントカラー、カード型レイアウト。学習資料・入門ガイド向け。

| 表紙 | カード・装飾 |
|---|---|
| <img src="https://raw.githubusercontent.com/tttdddkkk/claude-skills/main/pdf-booklet/docs/soft-ui-cover.png" width="380"> | <img src="https://raw.githubusercontent.com/tttdddkkk/claude-skills/main/pdf-booklet/docs/soft-ui-cards.png" width="380"> |

#### `stencil-mono`

黒1色で組むリソグラフ風。ベタ面の白抜きラベル、巨大な章番号。同人誌・zine のモノクロ入稿向け。

| 表紙 | カード・装飾 |
|---|---|
| <img src="https://raw.githubusercontent.com/tttdddkkk/claude-skills/main/pdf-booklet/docs/stencil-mono-cover.png" width="380"> | <img src="https://raw.githubusercontent.com/tttdddkkk/claude-skills/main/pdf-booklet/docs/stencil-mono-cards.png" width="380"> |

章カラーはテンプレートのパレット定義から自動割当されるため、**原稿には色を書かない**。モノクロ版はパレットを全て黒にすることで、同じ原稿がそのまま単色で組まれる。

### 実制作物: 36ページの入門冊子

🟢 **実物** — `soft-ui-chapter-color` テンプレートで生成した、全36ページの配布用冊子。13章 + 付録2本、Q&A 26問、COLUMN / POINT / HINT カード、比較表を含む。

| 表紙 (p.1) | COLUMN + POINT カード (p.13) |
|---|---|
| <img src="https://raw.githubusercontent.com/wiki/tttdddkkk/claude-skills/assets/ai-getting-started-cover.png" width="380"> | <img src="https://raw.githubusercontent.com/wiki/tttdddkkk/claude-skills/assets/ai-getting-started-column.png" width="380"> |

- 📄 [PDF をダウンロード](https://raw.githubusercontent.com/wiki/tttdddkkk/claude-skills/assets/ai-getting-started-v3.pdf) (36ページ / 2.4MB)
- 📝 [原稿 Markdown](https://raw.githubusercontent.com/wiki/tttdddkkk/claude-skills/assets/ai-getting-started-v3.md) (764行)

原稿には色もページ番号もレイアウト指定も書かれていない。`## 第n章 ◯◯` `### Qn. ◯◯` `### コラム: ◯◯` `**第n章 この章で覚えること**` といった記法だけで、章扉・Qバッジ・COLUMN カード・POINT カードに変換されている。

改ページが不自然になる箇所だけ、原稿に `<!-- page-break -->` を書いて個別に調整している（この冊子では2箇所）。

### 原稿の書き方と変換結果

🟢 **実物**（`docs/sample.md` より抜粋）:

```markdown
### Q2. 用語の説明はどう書きますか

箇条書きの項目を `**用語**: 説明` の形で書くと、用語部分で改行した2行構成に変換されます。

- **章扉**: `## 第n章 ◯◯` で生成される、章の区切りとなるページ
- **Qバッジ**: `### Qn. ◯◯` と書いた見出しに付く、番号入りのバッジ
```

`### Q2.` は Q バッジ付き見出しに、`**用語**: 説明` は2行構成のリストになる。記法の全一覧は [pdf-booklet/README.md](https://github.com/tttdddkkk/claude-skills/blob/main/pdf-booklet/README.md#記法) を参照。

### 生成後に必ず起きること

ビルドして終わりにならず、主要ページ（表紙・章扉・装飾の多いページ）を画像でプレビューする手順がスキルに組み込まれている。崩れの確認を人間が目で行うまで確定しない。

改ページの調整が必要な場合、原稿に手動マーカーを書ける:

```
<!-- page-break -->    その位置で強制改ページ
<!-- space: 8mm -->    その位置に余白を挿入
```

---

## pdf-booklet-template-designer

### 依頼文

```
新しいテンプレートを作りたい
```

### 最初に聞かれること

🟢 **実物**（SKILL.md「1. 要望をヒアリングする」より）:

- テンプレート名（フォルダ名にする短い英数字スラッグも。例: `soft-ui-chapter-color`）
- 雰囲気・トーン（硬め/ビジネス、カジュアル、学術寄り、カラフル、モノトーン）
- 章カラーパレット（お任せか、指定色があるか）
- 参考にしたいデザイン（既存テンプレートのどこを踏襲/変更したいか）

### 成果物

`templates/<スラッグ>/` に `style.css` と `template.json` の2ファイル。これだけでスキル本体の変更は不要。🟢 **実物**は [`templates/soft-ui-chapter-color/`](https://github.com/tttdddkkk/claude-skills/tree/main/pdf-booklet/templates/soft-ui-chapter-color) と [`templates/stencil-mono/`](https://github.com/tttdddkkk/claude-skills/tree/main/pdf-booklet/templates/stencil-mono)。

作成後は実際にビルド・プレビューして確認するところまでが手順に含まれる。

---

## deep-investigation

### 依頼文

```
このバグの原因を調べて
◯◯を××に置き換えられるか比較して
この関数を変えたときの影響範囲は
```

### まず問いが立て直される

🟢 **実物**（SKILL.md「問いを立て直す」より）:

| 依頼 | 変換後の問い |
|---|---|
| 「このバグを調べて」 | 「入力Xのとき、どのコードパスで期待値と実測値が乖離するか」 |
| 「影響範囲を教えて」 | 「関数Fのシグネチャ変更で、ビルド/実行/挙動のどこが壊れるか」 |
| 「このライブラリどう？」 | 「要件A/B/Cを満たすか。満たさない場合の回避コストは」 |

変換した問いが最初に1行で宣言されるので、ズレていればその時点で止められる。

### 報告の見え方

⚪ **作例**（架空のプロジェクトを題材に、報告テンプレートへ流し込んだもの）:

```markdown
## 問い
セッション Cookie が本番環境でのみ再ログイン後に失われるのはどの経路か
規模: M

## 結論
- [確認] 本番のみ `SameSite=Strict` が付与され、決済ドメインからのリダイレクト復帰時に Cookie が送られない
- [推定] ステージングで再現しないのは、決済をモックしていて外部ドメインを経由しないため

## 根拠
- [確認] `NODE_ENV === "production"` のときだけ sameSite が strict になる — `src/auth/session.ts:64`
- [確認] 復帰先が外部ドメインからの遷移であることを確認 — 実行: `curl -sI https://.../callback` → `Referer` ヘッダ
- [確認] Strict は cross-site の top-level navigation でも送出されない — https://developer.mozilla.org/... (2026-09-02)

## 退けた可能性
- [確認] 仮説B「Cookie の有効期限切れ」: 否定 — `maxAge` は 30 日 `src/auth/session.ts:58`
- [未確認] 仮説C「CDN がヘッダを落としている」: 未検証 — 本番の CDN ログ閲覧権限が必要

## リスク・未確認
- [!][確認] `Lax` への変更は CSRF 耐性を下げる。POST 経由の遷移は保護されない — `src/auth/session.ts:64`
```

各行に `[確認]` / `[推定]` / `[未確認]` のラベルと出典が付く。**ラベルを付けられない文は報告に書かない**という制約があるため、根拠のない断定が構造的に出てこない。

### 書かれないもの

- 読んだファイルの列挙
- 調査手順の実況（「まず〜を確認しました。次に〜」）
- 一般論の前置き
- 結論を繰り返すまとめ段落

---

## dev-setup

### 依頼文

```
開発環境を整えたい
CI入れたい
LintとFormatter設定して
```

### 質問は1回にまとめられる

`package.json` や lockfile を読めば分かることは聞かれない。判別できなかった項目だけが一度に来る。🟢 **実物**（SKILL.md「2. 質問（1回だけ）」より抜粋）:

```
Q3. どのくらい縛りますか？
  a) 最小限（フォーマット崩れを防げれば十分）
  b) 標準（CIでlint/型/testを回す。壊れたコードをmainに入れない）
  c) 厳格（コミット前フック、依存自動更新、レビュー体制まで）
```

**Q3 で出力量が決まる**。指定なしに「全部入り」にはならない。

### 適用前に必ず提案が出る

⚪ **作例**（提案フォーマットに沿った出力）:

```
以下を導入します。

| 対象 | 内容 | 既存との関係 |
| --- | --- | --- |
| .gitignore | Node + エディタ + OS | 新規作成 |
| .editorconfig | LF / UTF-8 / インデント2 | 新規作成 |
| biome.json | フォーマット + lint | 既存の .prettierrc と競合 → 統合案は下記 |
| .github/workflows/ci.yml | lint / typecheck / test | 既存 deploy.yml とは別ファイル |

見送ったもの:
- lefthook（Q3=標準のため。必要なら後から追加できます）

既存の .prettierrc には printWidth: 100 の指定があるので、biome.json 側に引き継ぎます。
これで進めてよいですか？
```

### 記録に「入れなかったもの」が残る

導入内容は `docs/setup.md`（または README の一節）に残る。特徴は**あえて入れなかったものも書く**こと。次に触った人（AI を含む）が、一度見送った設定を「足りない」と判断して再導入するのを防ぐため。

```markdown
### あえて入れていないもの
- commitlint: コミット規約を強制するほどの人数ではないため
- Renovate: 依存が少なく手動更新で足りるため
```

雛形は 🟢 **実物**が [`dev-setup/assets/`](https://github.com/tttdddkkk/claude-skills/tree/main/dev-setup/assets) にある（`biome.json` / `lefthook.yml` / `renovate.json` / `ci.yml` / `tsconfig.strict.json` ほか）。

---

## pr-description

### 依頼文

```
PRの説明文を書いて
```

PR の作成・更新コマンドは実行されない。本文の生成までで止まる（公式の `/commit-push-pr` と併用する想定）。

### 出力の層構造

⚪ **作例**（架空の変更を題材に、規定の構成へ流し込んだもの）:

```markdown
## What
アップロード可能な画像形式に WebP と AVIF を追加した。
上限サイズは従来どおり 10MB。

## Why
モバイルからの投稿失敗の約 3 割が、端末側で AVIF に変換された画像の弾かれによるもの。

## 影響範囲
- `src/upload/validate.ts` — 許可 MIME タイプの判定
- 既存の JPEG / PNG 経路は変更なし
- サムネイル生成（`src/image/thumb.ts`）は sharp 側が両形式に対応済みのため変更不要

## 検証
- 手元で AVIF / WebP / 10MB 超の 3 パターンを実際にアップロードし、成否を確認
- 既存の JPEG アップロードが従来どおり通ることを確認

## 既知の制約
- Safari 15 以前は AVIF を表示できないため、閲覧側のフォールバックは今回対応しない
```

前半（What / Why、目安15行以内）を読むだけで「マージしてよいか」の当たりが付く状態にし、後半にレビュー材料を置く。読者が二種類いて必要な粒度が違うため、分量を削るのではなく層を分けて解決している。

### 経緯は書かない

🟢 **実物**（SKILL.md「禁止事項」より）:

```
❌ 当初はAで実装したが型エラーが解決せず、Bに切り替えた
❌ 3回目の修正でキャッシュが原因と判明した
❌ Bで実装した(Aは型定義の都合で採用できない)
✅ Bで実装した
```

試行錯誤の記録が載ると、結論と経緯を切り分ける作業がレビュワーに押しつけられる。提出前チェックで、時系列を表す語（当初、最終的に、〜が判明した）と AI とのやり取りへの言及が残っていないかが確認される。

PR テンプレートがある場合は見出し構成をそちらに従い、本スキルの基準は各見出しの中身に適用する。

---

## skill-creator

### 依頼文

```
この手順をスキル化して
毎回この流れでやってほしい
```

### 質問攻めから始まらない

先に推測込みのたたき台（SKILL.md 全文）が出て、**推測した箇所が別立てで列挙される**。⚪ **作例**:

```
- 保存先: ~/Documents/reports/ と仮定(依頼文に指定がなかったため)
- 実行頻度: 都度手動と仮定(定期実行の言及がなかったため)
```

各行が「何を・何と仮定したか・なぜそう仮定したか」の3点になっている。選択肢が2〜4個に絞れる項目は AskUserQuestion で聞かれる。**確認が取れるまでファイルは保存されない。**

### 保存先は必ず確認される

| 保存先 | パス | 向いているケース |
|---|---|---|
| 個人用 | `~/.claude/skills/<name>/` | どのプロジェクトでも使う汎用の手順。自分専用 |
| プロジェクト用 | `<リポジトリルート>/.claude/skills/<name>/` | そのリポジトリ固有のパス・ツール・規約に依存する手順。git でチームと共有したい |

同名ディレクトリが既にある場合は上書きせず中断し、衝突点が報告される。

### そもそも作らない方がよい場合

一度きりの作業、恒久的な好み（CLAUDE.md 向き）、自動発火させたい処理（hooks 向き）は、スキルにしない判定が最初に入る。

---

## 関連

- [README](https://github.com/tttdddkkk/claude-skills#readme) — 収録スキルの仕様と設計方針
- [pdf-booklet/README](https://github.com/tttdddkkk/claude-skills/blob/main/pdf-booklet/README.md) — 記法一覧と原稿の書き方
