# HTML Visualizer

長い資料を、情報を削らずに「見れば全体像がつかめる」1枚のHTMLにする Skill です。

## 使い方

AIに、このリポジトリのリンクと頼む文を渡します。

```text
https://github.com/yamamonlab/html-visualizer
このSkillを使って、添付の資料を完全版のHTMLにしてください。
```

### このページのリンクを渡されたAIへ

作業の前に、次の3ファイルを**すべて**読んでください。手順・部品集・図の決まりの3つで1つの型です。フォルダを読める環境なら、このリポジトリを取得して同じ3ファイルを読みます。

1. https://raw.githubusercontent.com/yamamonlab/html-visualizer/main/SKILL.md
2. https://raw.githubusercontent.com/yamamonlab/html-visualizer/main/references/components.md
3. https://raw.githubusercontent.com/yamamonlab/html-visualizer/main/references/diagrams.md

- 簡略版・サンプル版にしない。事実台帳は全件載せる。
- 原文にないことは足さない。
- ファイルを作れる環境では `.html` ファイルで保存し、保存先を伝える。
- Node を実行できる環境では、出力後に `node scripts/check-output.mjs <出力.html> <資料>` を回し、不合格なら直す。

試す資料（架空）: https://raw.githubusercontent.com/yamamonlab/html-visualizer/main/examples/sample-document.md

## About (English)

HTML Visualizer is an open, text-based Skill that turns long documents — meeting notes, reports, long AI outputs — into a single self-contained HTML page a person can understand quickly, **without dropping information**.

> Reduce what has to be read, not what is known.

## How it works

1. **Fact ledger** — every fact in the source is listed with its type and a verbatim quote, before any HTML is written.
2. **Routing** — facts are grouped and each group gets the representation its relationship calls for, in a fixed order: charts for quantities, a timeline for dates, a table for comparisons, a flow for causality the source actually states, a side-by-side block for disagreements, an open-items block for what is unresolved.
3. **Article layout** — the first screen states the subject and its current state and shows an overview board (what is known / not yet known / next, sorted by ledger type); a chapter index sits on the left; body sections headed by the reader's questions carry the storyline in prose while tables and diagrams carry the values, without restating each other; open items gather in one table at the end, followed by the ledger collapsed. PC-first: tables and figures 960px, body 760px, one left edge.
4. **Traceability** — every visible element carries the ledger ids it rests on, so a reader (or a script) can check it against the source.

Animation is used only to show order, trend or stated causality: CSS only, plays once, and off for people who ask for reduced motion.

The first rule outranks everything else: **nothing that is not in the source** — no arithmetic, no unit changes, no unstated owners, dates, causes or judgements.

## Files

- `SKILL.md` — the procedure.
- `references/components.md` — HTML building blocks as `{{…}}` skeletons.
- `scripts/check-output.mjs` — checks a generated HTML file against its source.
- `scripts/validate.mjs` — checks the Skill's own files.
- `examples/` — fictional inputs.
- `docs/` — design rationale and evaluation protocol (not needed at runtime).

## Using it

**Tools that read folders** (Claude Code, Codex, repository-connected assistants): give them this repository.

**Chat assistants** (ChatGPT, Gemini, Copilot, Claude): give them the link to this repository, or the three raw files — `SKILL.md`, `references/components.md`, `references/diagrams.md` — plus the document.

```text
HTML Visualizer を使って、この資料を短時間で全体像を把握できる形にしてください。HTMLで出力してください。
```

If you can run Node, check the result:

```bash
node scripts/check-output.mjs output.html source.md
```

## Validation and evaluation

`node scripts/validate.mjs` checks the Skill files; passing it makes a commit **VALIDATED**. A change is **EVALUATED** only after the model-output comparison in `docs/eval-protocol.md` — including weak models — has actually been run.

## Versioning

Git tags `vX.Y.Z` are the source of version truth (`html-visualizer-vX.Y.Z` / `cognitive-view-vX.Y.Z` in the former monorepo `yamamonlab/biz-terrace-ai-skills`). `v2.0.0` replaced the v1 contract; see `CHANGELOG.md`.

## License

MIT. Some design conventions in `references/components.md` descend from Cathryn Lavery's `diagram-design` (MIT). See `THIRD_PARTY_NOTICES.md`.

## 日本語

長い資料を、情報を削らずに「見れば全体像がつかめる」単一HTMLへ変換する Skill です。最初に原文の事実台帳を作り、表・グラフ・タイムライン・流れ図へ振り分け、画面の全要素を原文の一節へ辿れるようにします。**原文にないものは足しません**（計算・単位の変更・書かれていない担当や因果や評価をしない）。

使い方は、このページの冒頭を見てください。
