# .claude フォルダ構成

このフォルダは Claude Code の設定フォルダ（`.claude/`）として使います。
各フォルダ・ファイルに何が書いてあるかを記載します。

## ファイル

| ファイル | 役割 | 現在の内容 |
|---|---|---|
| CLAUDE.md（ルート） | 会話のたびに必ず読み込まれる、全体の指示 | ・先頭の `@AGENTS.md` で、ルートの AGENTS.md（AI エージェント共通ルール）を取り込む<br>・Claude Code だけに当てはまること（計画の手順ごとにエフォートを示す、`.claude/rules/` の読み込まれ方、サブエージェントの使い分けの参照先） |
| AGENTS.md（ルート） | ツールを問わない AI エージェント共通ルール。CLAUDE.md から取り込まれる | ・プロジェクト概要（TwinCAT 3 / ST）、日本語で返答する<br>・作業の進め方（実装・編集の前に計画を示し、承認を得てから実装する。誤字修正・1 行の変更は例外）<br>・フォルダと成果物 ID、作業前に読むルール、命名規則は README.md が正<br>・TwinCAT ファイルの編集禁止範囲・XML 編集の注意、ビルド・テストができないことと作業後の報告<br>・説明・報告の書き方（原因や修正案は行番号と前後の処理の抜粋をセットで示す、変数は宣言のコメントを意味として添える）<br>・Git 運用（指示があるまでコミット・プッシュしない、コミットメッセージは日本語、main へ直接コミットしない、develop から feature/ fix/ hotfix/ を切る）<br>・md ファイルを更新したら README.md も更新する |
| settings.json | 権限・hooks・環境変数・プラグインなどの設定 | ・編集禁止ファイルの保護とコミット・プッシュ前の確認（下の「権限」を参照）<br>・プラグイン 2 個を有効化（下の「プラグイン」を参照） |
| README.md | このファイル。人間向けの構成説明（Claude Code は自動で読み込まない） | 構成の一覧 |

## フォルダ

| フォルダ | 役割 | 現在の内容 |
|---|---|---|
| rules/ | 特定のファイルや言語を扱うときだけ適用するルール | 3 個（下の一覧を参照） |
| skills/ | 繰り返し作業の手順（`/スキル名` で呼び出す） | 11 個（下の一覧を参照） |
| agents/ | 特定の役割を持つサブエージェントの定義 | 2 個（下の「agents/ の一覧」を参照） |
| agent_memory/ | サブエージェント用 memory の保存先 | 空（`.gitkeep` のみ）。※ Claude Code が使う名前は `agent-memory/` のため、使うときは名前の変更が必要 |
| memory/ | auto memory の保存先 | 空（`.gitkeep` のみ）。※ Claude Code の auto memory は既定でユーザーのホーム側（`~/.claude/projects/`）に保存されるため、このフォルダは自動では使われない |

## 権限

`settings.json` の `permissions` で、Claude の操作を制限しています。
CLAUDE.md の指示は Claude への「お願い」で強制力がないため、特に守りたいものはここで仕組みとして止めています。

| 種類 | 対象 | 動き |
|---|---|---|
| deny（禁止） | `*.tsproj`、`*.xti`、`_Config/IO/`、`*.tmc`、`_CompileInfo/`、`_Boot/` | Claude はこれらのファイルを編集できない |
| ask（確認） | `git commit`、`git push` | 実行の前に必ず確認を求められる |

- 禁止しているのは Claude の編集ツールによる変更です。コマンド（`sed` など）でファイルを書き換える操作までは止められません。
- `git -C . push` のように書き方を変えたコマンドには、確認のルールが当たりません。

## rules/ の一覧

各工程のフォルダに置いていた AI 用指示書を、ここにまとめて移しました。
`paths` に指定したフォルダ内のファイルを Claude Code が読み書きしたときだけ読み込まれます。

| ファイル | 読み込まれる条件（`paths`） | 移動前の場所 | 内容 |
|---|---|---|---|
| AI_PUML_Generation_Rule.md | `02_Design/**` | 02_Design/ | PlantUML 設計書（DES）の生成ルール |
| AI_COD_Generation_Rule.md | `03_SourceCode/TwinCAT_Template/**` | 03_SourceCode/TwinCAT_Template/ | Structured Text のコード（COD）の生成ルール |
| AI_TST_Generation_Rule.md | `04_Test/**` | 04_Test/ | テスト仕様書（TST）の生成ルール |

## agents/ の一覧

調査・テスト・小さな実装・レビューを、作業に合ったモデルと推論の強さのサブエージェントに任せるための定義です。
メインの会話には結論だけが戻るため、会話が長くなりにくくなります。
プロジェクトの `CLAUDE.md`（「サブエージェント」）に、使い分けの方針を書いています。詳しい一覧は `agents/README.md` にあります。

| ファイル | 使う場面 | モデル・推論の強さ | 使えるツール |
|---|---|---|---|
| st-investigator.md | 複数ファイルにまたがる調査（変数の使用箇所、処理の流れ、原因調査） | Sonnet 5.5・medium | Read / Grep / Glob（読むだけ） |
| st-tester.md | テスト仕様書との突き合わせ、テスト項目の確認、テスト観点の洗い出し | Sonnet 5.5・medium | Read / Grep / Glob / Bash（コードは変更しない） |
| st-implementer.md | 変更箇所まで決まった小さな実装（試験運用） | Haiku 5.5・high | Read / Grep / Glob / Edit / Write / Bash（コミットはしない） |
| st-summarizer.md | 要約（テスト結果・ログ・長い文章・添付ファイル。判定や推測はしない） | Haiku・medium | Read / Grep / Glob（読むだけ） |
| st-reviewer.md | 専門レビュー（設計書・障害報告・コード） | Opus 5.5・medium | Read / Grep / Glob（読むだけ） |

- Claude が `description` を見て自動で選びます。確実に使わせたいときは「st-investigator で調べて」のように名前を指定します。
- 総トークン量は減らないことがあります。減るのはメインの会話の長さです。

## スキル・プラグインの呼び出し方

スキルの使い方は 2 通りあります。

- **自動で使われる**
  依頼の内容がスキルの説明に合うと、Claude が自分で判断して使います。
  ふだんどおりに頼むだけで構いません。
- **自分で呼び出す**
  チャット欄にスラッシュ（`/`）から始まる名前を入力します。
  - `skills/` のスキル: `/スキル名`（例: `/doc-coauthoring`）
  - プラグインのスキル: `/プラグイン名:スキル名`（例: `/engineering:code-review`）

`/` を入力すると、使えるスキルの一覧が表示されます。

## skills/ の一覧

各スキルの本体は `skills/<スキル名>/SKILL.md` です。
入手元はすべて [anthropics/skills](https://github.com/anthropics/skills)（Anthropic 公式）です。

| スキル | ひとことで | 主な使われ方 |
|---|---|---|
| doc-coauthoring | 文書を対話しながら一緒に書く | 自分で呼び出す / 自動 |
| internal-comms | 社内向けの報告文を書く | 自動 |
| theme-factory | 資料に配色・フォントのテーマを当てる | 自分で呼び出す |
| frontend-design | 画面デザインの方向性を決める | 自動 |
| canvas-design | ポスターなどの画像・PDF を作る | 自動 |
| brand-guidelines | ブランドカラー・フォントを当てる | 自動 |
| web-artifacts-builder | 複雑な HTML ページを作る | 自動 |
| mcp-builder | MCP サーバーを作る | 自動 |
| webapp-testing | Web アプリをブラウザで自動テストする | 自動 |
| academy-guide | Claude の学習講座を案内する | 自動 |
| discernment-nudge | 回答を確かめるための質問を付け足す | 自動 |

### doc-coauthoring（文書を対話しながら一緒に書く）

**できるようになること**

仕様書や提案書を、Claude と相談しながら段階を踏んで仕上げられます。
Claude が背景や目的を質問して情報を集め、章ごとに下書きと修正を繰り返します。
最後に「初めて読む人にも伝わるか」を確認します。

**使い方**

`/doc-coauthoring` と入力するか、「〇〇の仕様書を一緒に書きたい」と頼みます。

**例**

> 搬送ユニットの要求仕様書（REQ-SEQUENCE-LOAD）を一緒に作りたい

### internal-comms（社内向けの報告文を書く）

**できるようになること**

進捗報告、上司への報告、社内報、FAQ、障害報告などを、決まった型で書けます。
「進んだこと・次にやること・困っていること」の 3 点でまとめる報告（3P 形式）にも対応しています。

**使い方**

「今週の進捗報告を書いて」のように頼むと自動で使われます。

**例**

> 今週の作業内容をもとに、課長向けの進捗報告を 3P 形式で書いて

### theme-factory（資料に配色・フォントのテーマを当てる）

**できるようになること**

スライド、文書、HTML ページに、用意された 10 種類のテーマ（配色とフォントの組み合わせ）を当てられます。
条件を伝えて、新しいテーマを作ることもできます。

**使い方**

`/theme-factory` と入力するか、「このスライドにテーマを当てて」と頼みます。

**例**

> 客先説明用のスライドに、落ち着いた配色のテーマを当てて

### frontend-design（画面デザインの方向性を決める）

**できるようになること**

Web 画面を新しく作る・作り直すときに、配色、フォント、レイアウトの方向性を決められます。
ありきたりなテンプレートに見えないデザインにするための判断を手伝います。

**使い方**

Web 画面を作るよう頼むと自動で使われます。
TwinCAT の HMI（TcVIS）には対応していません。

**例**

> 装置の稼働状況を表示する Web 画面の見た目を考えて

### canvas-design（ポスターなどの画像・PDF を作る）

**できるようになること**

ポスターや図版などの静止画を、PNG や PDF で作れます。

**使い方**

「ポスターを作って」のように頼むと自動で使われます。

**例**

> 展示会で使う、装置紹介のポスターを作って

### brand-guidelines（ブランドカラー・フォントを当てる）

**できるようになること**

資料に Anthropic のブランドカラーとフォントを当てられます。
中身を自社のブランドに書き換えると、社内資料の見た目をそろえるために使えます。

**使い方**

「ブランドガイドラインに合わせて」のように頼むと自動で使われます。

### web-artifacts-builder（複雑な HTML ページを作る）

**できるようになること**

React や Tailwind CSS を使って、複数の部品からなる HTML ページ（claude.ai で表示するアーティファクト）を作れます。
画面の切り替えや入力内容の保持など、動きのあるページ向けです。

**使い方**

「〇〇するツール画面を作って」のように頼むと自動で使われます。

**例**

> エラー番号を入力すると内容と対処方法を表示する社内向けの画面を作って

### mcp-builder（MCP サーバーを作る）

**できるようになること**

MCP サーバー（Claude から外部のサービスやツールを操作するための接続部品）を、Python か TypeScript で作れます。

**使い方**

「〇〇と Claude を連携させたい」のように頼むと自動で使われます。

**例**

> 社内の不具合管理システムを Claude から検索できるようにしたい

### webapp-testing（Web アプリをブラウザで自動テストする）

**できるようになること**

手元で動かしている Web アプリを Playwright でブラウザ操作し、動作確認、スクリーンショットの撮影、ログの確認ができます。

**使い方**

「この画面の動作を確認して」のように頼むと自動で使われます。
Python と Playwright のインストールが必要です。

### academy-guide（Claude の学習講座を案内する）

**できるようになること**

Claude の使い方を質問すると、回答に Claude Academy（Anthropic の学習サイト）の関連講座が添えられます。

**使い方**

「スキルの作り方を知りたい」のように、使い方を質問すると自動で使われます。

### discernment-nudge（回答を確かめるための質問を付け足す）

**できるようになること**

提案、計画、見積もり、分析など、判断の材料になる回答の後に、内容を確かめるための質問が 2〜3 個付きます。
事実の確認漏れや、前提の見落としに気づきやすくなります。
1 つの会話で 1 回までです。

**使い方**

自動で使われます。

## プラグイン

`settings.json` の `enabledPlugins` で、このリポジトリで作業する全員に有効にしています。

| プラグイン | 製作元 | 入手元（マーケットプレイス） | ひとことで |
|---|---|---|---|
| engineering@knowledge-work-plugins | Anthropic | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | レビュー・デバッグ・設計判断・テスト計画・文書作成の手伝い |
| superpowers@claude-plugins-official | Jesse Vincent | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official)（Anthropic 公式） | 作業の進め方（要件整理 → 計画 → 実行 → 確認）を決める |

### 初めて使うときの手順

`settings.json` はプラグインを「有効」にするだけで、各自のパソコンにはダウンロードされません。
リポジトリのフォルダで、次のコマンドを一度だけ実行してください。

```bash
claude plugin marketplace add anthropics/knowledge-work-plugins
claude plugin marketplace add anthropics/claude-plugins-official
claude plugin install engineering@knowledge-work-plugins --scope project
claude plugin install superpowers@claude-plugins-official --scope project
```

claude.ai のアカウントから同じ名前のプラグインが同期されている場合は、このリポジトリではここで入れたものが優先されます。

### engineering（製作元: Anthropic）

ソフトウェア開発の定型作業を手伝うスキル集です。
Web やクラウドの開発を想定した観点（API、CI/CD、監視など）も含まれるため、TwinCAT に合わない部分は読み飛ばしてください。

| スキル | ひとことで | 呼び出し方 |
|---|---|---|
| code-review | コードの変更をレビューする | `/engineering:code-review <ファイルや差分>` |
| debug | 不具合の原因を順に絞り込む | `/engineering:debug <症状やエラー>` |
| architecture | 設計判断を記録に残す | `/engineering:architecture <決めたいこと>` |
| system-design | システムやモジュールの構成を設計する | 自動 |
| testing-strategy | テストの観点・計画を立てる | 自動 |
| documentation | 技術文書を書く | 自動 |
| tech-debt | 直すべき箇所を洗い出して優先順位をつける | 自動 |
| deploy-checklist | リリース前の確認リストを作る | `/engineering:deploy-checklist [リリース名]` |
| standup | 日報の形にまとめる | `/engineering:standup` |
| incident-response | 障害対応と事後報告書の作成 | `/engineering:incident-response <障害の内容>` |

表で「自動」としたスキルも、`/engineering:スキル名` で呼び出せます。

#### code-review（コードの変更をレビューする）

**できるようになること**

コードの変更を、正しさ、安全性、性能、保守性の観点で確認し、指摘を重要なものから並べて返します。
条件の抜けや異常時の処理漏れなど、見落としやすい点を拾えます。

**例**

> /engineering:code-review 03_SourceCode/TwinCAT_Template/TwinCAT_Template/Main/POUs/MAIN.TcPOU

#### debug（不具合の原因を順に絞り込む）

**できるようになること**

「再現 → 切り分け → 原因の特定 → 修正」の順で、不具合の原因を調べられます。
思いつきで直すのではなく、根拠を確かめながら進めます。

**例**

> /engineering:debug 自動運転中に STEP[30] から先に進まない

#### architecture（設計判断を記録に残す）

**できるようになること**

「なぜこの設計にしたか」を、選択肢、比較、結論、影響の形で記録（ADR）にまとめられます。
既存の設計案を評価してもらうこともできます。

**例**

> /engineering:architecture 装置パラメータを JSON で持つか GVL の定数で持つか決めたい

#### system-design（システムやモジュールの構成を設計する）

**できるようになること**

要件をもとに、モジュールの分け方、インターフェース、データ構造を設計できます。

**例**

> 新しく追加する検査ユニットのソフト構成を考えたい

#### testing-strategy（テストの観点・計画を立てる）

**できるようになること**

何を、どの順で、どこまでテストするかの方針と計画を立てられます。
TST を作る前の観点の洗い出しに使えます。

**例**

> 非常停止まわりのテスト観点を洗い出したい

#### documentation（技術文書を書く）

**できるようになること**

README、手順書、引き継ぎ資料、設計の説明資料などを書けます。

**例**

> JsonPara の運用手順を、新しく入った人向けの手順書にまとめて

#### tech-debt（直すべき箇所を洗い出して優先順位をつける）

**できるようになること**

後回しにしてきた問題（命名の不統一、重複したコード、古い資料など）を洗い出して分類し、どれから直すかの優先順位と計画を立てられます。

**例**

> このリポジトリで直したほうがよいところを洗い出して

#### deploy-checklist（リリース前の確認リストを作る）

**できるようになること**

リリース前に確認すべき項目と、問題が出たときに元に戻す条件を、チェックリストにまとめられます。

**例**

> /engineering:deploy-checklist 〇〇装置 客先出荷版

#### standup（日報の形にまとめる）

**できるようになること**

最近のコミットや作業メモから、「昨日やったこと・今日やること・困っていること」の形で日報を作れます。

**例**

> /engineering:standup

#### incident-response（障害対応と事後報告書の作成）

**できるようになること**

障害が起きたときの切り分け、関係者への状況報告文、原因と再発防止策をまとめた事後報告書を作れます。

**例**

> /engineering:incident-response 客先で搬送中にワークが落下した

### superpowers（製作元: Jesse Vincent）

Claude の作業の進め方を決めるスキル集です。
「要件を確認する → 計画を立てる → 実行する → 確認してから報告する」という流れを守らせます。

**注意点**

- 会話の開始時に、「作業の前に関係するスキルを確認する」指示が自動で入ります。そのため、簡単な依頼でも確認や質問が増えます。
- 大きな作業では、設計書を `docs/superpowers/specs/`、実装計画を `docs/superpowers/plans/` に保存します。

**作業の流れとスキルの対応**

```text
要件の確認と設計 ……… brainstorming
↓
実装計画の作成 ……… writing-plans
↓
計画の実行 ……… executing-plans / subagent-driven-development
↓
完了前の確認 ……… verification-before-completion
↓
レビュー ……… requesting-code-review / receiving-code-review
↓
ブランチの後始末 ……… finishing-a-development-branch
```

ほとんどのスキルは、作業の流れに合わせて自動で使われます。
自分で呼び出すときは `/superpowers:スキル名` と入力します。

| スキル | ひとことで |
|---|---|
| brainstorming | 作業の前に要件を確認し、設計の承認をもらう |
| writing-plans | 実装計画を作る |
| executing-plans | 計画を順に実行する |
| subagent-driven-development | 計画のタスクを別のエージェントに任せて進める |
| dispatching-parallel-agents | 独立した作業を並行で進める |
| systematic-debugging | 原因を調べてから直す |
| test-driven-development | テストを先に書いてから実装する |
| verification-before-completion | 確認の結果を示してから完了を報告する |
| requesting-code-review | 作業の区切りでレビューを依頼する |
| receiving-code-review | レビューの指摘を確かめてから対応する |
| using-git-worktrees | 作業用の別フォルダを作って作業を分ける |
| finishing-a-development-branch | 作業後のマージや PR 作成を整理する |
| writing-skills | スキルを作る・直す |
| using-superpowers | 会話の開始時に自動で読み込まれる |
| diagnosing-superpowers | うまくいかなかった原因を調べる |

#### brainstorming（作業の前に要件を確認し、設計の承認をもらう）

**できるようになること**

何かを作る・変える前に、Claude が目的や条件を 1 つずつ質問して確認します。
そのうえで設計案を示し、承認をもらってから作業に入ります。
「思っていたものと違う」という手戻りを減らせます。

**例**

> エラー管理表から GVL を自動生成する仕組みを作りたい

#### writing-plans（実装計画を作る）

**できるようになること**

要件が決まった作業を、小さな手順に分けた実装計画にまとめます。
計画は `docs/superpowers/plans/` に保存されます。

#### executing-plans（計画を順に実行する）

**できるようになること**

作成した実装計画を、Claude が上から順に実行します。
区切りごとに進み具合を確認しながら進めます。

#### subagent-driven-development（計画のタスクを別のエージェントに任せて進める）

**できるようになること**

実装計画のタスクを 1 つずつ別のエージェント（サブエージェント）に任せ、タスクごとにレビューしながら進めます。
会話が長くなりすぎず、大きな作業でも品質を保ちやすくなります。

#### dispatching-parallel-agents（独立した作業を並行で進める）

**できるようになること**

互いに関係しない複数の作業を、複数のエージェントに同時に進めさせます。

**例**

> 3 つのユニットの FB をそれぞれレビューして

#### systematic-debugging（原因を調べてから直す）

**できるようになること**

不具合が出たとき、推測で直さず、根本の原因を確かめてから修正します。

#### test-driven-development（テストを先に書いてから実装する）

**できるようになること**

先にテストを書き、それが失敗することを確かめてから実装します。
自動テストの仕組みがない ST コードには向きません。

#### verification-before-completion（確認の結果を示してから完了を報告する）

**できるようになること**

Claude が「できました」「直りました」と報告する前に、確認のコマンドを実行し、その結果を示します。
確認しないまま完了と報告するのを防げます。

#### requesting-code-review（作業の区切りでレビューを依頼する）

**できるようになること**

大きな機能の実装後やマージ前に、別のエージェントにレビューさせ、要件を満たしているかを確かめます。

#### receiving-code-review（レビューの指摘を確かめてから対応する）

**できるようになること**

レビューの指摘をそのまま受け入れず、技術的に正しいかを確かめてから対応します。
指摘が間違っている場合は、根拠を示して反論します。

#### using-git-worktrees（作業用の別フォルダを作って作業を分ける）

**できるようになること**

git worktree という仕組みで作業用の別フォルダ（既定では `.worktrees/`）を作り、今の作業を止めずに別の作業を進められます。

#### finishing-a-development-branch（作業後のマージや PR 作成を整理する）

**できるようになること**

作業が終わったときに、「ローカルでマージする」「プッシュして PR を作る」「ブランチをそのまま残す」などの選択肢を示し、選んだ内容で後始末をします。

#### writing-skills（スキルを作る・直す）

**できるようになること**

このプロジェクト専用のスキルを作る、既存のスキルを直す、スキルが期待どおりに動くかを確かめる、といった作業ができます。

**例**

> TST の CSV を Excel のテンプレートに転記するスキルを作りたい

#### using-superpowers（会話の開始時に自動で読み込まれる）

**できるようになること**

会話の開始時に自動で読み込まれ、作業の前に関係するスキルを確認するよう Claude に指示します。
自分で呼び出すものではありません。

#### diagnosing-superpowers（うまくいかなかった原因を調べる）

**できるようになること**

superpowers を使った作業で、同じ作業の繰り返しや計画の無視などが起きたときに、原因を調べます。
開発者向けの不具合報告を作ることもできます。

**例**

> さっきの作業でなぜ計画どおりに進まなかったのか調べて
