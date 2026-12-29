@AGENTS.md

上の AGENTS.md（AI エージェント共通ルール）に加えて、Claude Code だけに当てはまることをここに書きます。
共通のルール（プロジェクト概要、日本語での返答、Git 運用、md を変えたら README.md の構成一覧も更新する、など）は AGENTS.md に書いてください。

# 計画のエフォート

- AGENTS.md「作業の進め方」で計画を示すときは、手順ごとに必要なエフォート（推論の強さ：low / medium / high / xhigh / max）を書いてください。
- サブエージェントに任せる手順は、使うエージェント名も書いてください（エージェントのエフォートは `.claude/agents/` の各定義で決まっています）。
- エフォートの目安は次のとおりです。

| エフォート | 目安となる作業 |
|---|---|
| low | md への追記、決まったパターンの置き換え |
| medium | 1〜3 ファイルの通常の修正 |
| high | 複数ファイルにまたがる修正、異常処理・状態遷移の変更 |
| xhigh / max | 原因がわからない不具合の調査、設計判断が要る変更 |

# ルールファイル

- `.claude/rules/` のルールは、対象のフォルダのファイルを読み書きしたときに自動で読み込まれます。
- `03_SourceCode/TwinCAT_Template/TwinCAT_Template/CLAUDE.md` は、そのフォルダ内のファイルを扱うときに読み込まれます。

# サブエージェント

- `.claude/agents/` のサブエージェント（`st-investigator`・`st-tester`・`st-implementer`・`st-plan-implementer`・`st-doc-writer`・`st-reviewer`・`st-summarizer`）を、作業に合わせて使い分けてください。
- 使い分けの目安は `.claude/agents/README.md`、サブエージェント共通ルール（所要時間の見込みと実績の書き方など）は `.claude/agents/CLAUDE.md` にあります。
