# サブエージェント一覧

大きい調査・テスト・小さな実装・レビュー・要約を、作業に合ったモデルと推論の強さで別の会話（サブエージェント）に任せるための定義です。メインの会話には結論だけが戻るので、会話が長くなりにくくなります。使い分けの方針はルートの `CLAUDE.md`（「サブエージェント」）にもあります。

## 一覧

| エージェント | 使う場面 | モデル | 推論の強さ | 使えるツール |
|---|---|---|---|---|
| `st-investigator` | 複数ファイルにまたがる調査（変数の使用箇所の洗い出し、処理の流れの追跡、原因調査、影響範囲の確認） | Sonnet 5.5（`claude-sonnet-5-5`） | medium | Read / Grep / Glob（読むだけ） |
| `st-tester` | テスト仕様書（TST）との突き合わせ、テスト項目の確認、テスト観点の洗い出し、失敗の要約 | Sonnet 5.5（`claude-sonnet-5-5`） | medium | Read / Grep / Glob / Bash（コードは変更しない） |
| `st-implementer`（試験運用） | メインが「どのファイルのどこをどう変える」まで決めた、数行〜数十行の小さな実装 | Haiku 5.5（`claude-haiku-5-5`） | high | Read / Grep / Glob / Edit / Write / Bash（コミットはしない） |
| `st-plan-implementer` | メインとユーザーで計画が決まった、中くらいの実装（1〜3 ファイル・十数か所程度。同じパターンの置き換え、異常ステップの追加、遷移先の付け替えなど） | Sonnet 5.5（`claude-sonnet-5-5`） | medium | Read / Grep / Glob / Edit / Write / Bash（コミットはしない） |
| `st-doc-writer` | md ファイル（README.md・CLAUDE.md など）の追記・修正と、関連する一覧（構成一覧・エージェントの表）の更新。書く内容はメインが決める | Haiku（`haiku`。バージョンは固定しない） | medium | Read / Grep / Glob / Edit / Write（md だけ。コードは変更しない） |
| `st-reviewer` | 専門レビュー（設計書・障害報告・原因調査の報告・コード）。誤り・抜け・根拠の弱い断定を指摘する | Opus 5.5（`claude-opus-5-5`） | medium | Read / Grep / Glob（読むだけ） |
| `st-summarizer` | 要約（テスト結果・ログ・長い文章・添付ファイル）。要約だけで、推測や判定はしない | Haiku（`haiku`。バージョンは固定しない） | medium | Read / Grep / Glob（読むだけ） |

## 使い分けの目安

- 1〜2 ファイルで済む調査や小さな確認は、委任せずにメインが直接読む。
- 原因を調べる → `st-investigator`。調べた結論を別の目で確かめる → `st-reviewer`（調査結果をそのまま渡すと同じ結論に寄るので、コードと元の症状を渡す）。
- 判定が要るテスト（合格・不合格）→ `st-tester`。結果の文章を短くまとめるだけ → `st-summarizer`。
- 変更箇所が決まっていない、設計判断が要る変更は `st-implementer`・`st-plan-implementer` に任せない。
- 実装の規模で分ける。数行〜数十行の小さな修正 → `st-implementer`。計画は決まっているが、複数か所・複数ファイルにまたがる修正 → `st-plan-implementer`。
- Claude が各エージェントの `description` を見て自動で選ぶ。確実に使わせたいときは「st-investigator で調べて」のように名前を指定する。
- サブエージェントはこの会話を見られない。依頼文に「知りたいこと」と「すでに分かっていること」を書く。
- サブエージェントの報告は、そのまま信用せず、修正の根拠にするコードはメインも読んで確かめる。

## 共通ルール

- 全エージェントが最初に `CLAUDE.md`（このフォルダ内。サブエージェント共通ルール）を読む。報告の書き方の共通部分、所要時間の見込み・実績の記載、実績の表がある。
- コードの場所は「ファイル名と行番号＋前後の抜粋」で示す。変数には GVL の宣言コメントから意味を添える（ルートの `CLAUDE.md` に合わせる）。
- `st-implementer`・`st-plan-implementer` 以外はコードを変更しない。`st-doc-writer` は md ファイルだけを変更する。どのエージェントも `git commit`・`git push` はしない。
- 総トークン量は減らないことがある。減るのはメインの会話の長さ。

## ファイル

| ファイル | 内容 |
|---|---|
| `CLAUDE.md` | 全エージェント共通のルール（報告の書き方、所要時間の見込みと実績の表） |
| `st-investigator.md` | 調査用の定義 |
| `st-tester.md` | テスト用の定義 |
| `st-implementer.md` | 小さな実装用の定義（試験運用） |
| `st-plan-implementer.md` | 計画が決まった中くらいの実装用の定義 |
| `st-doc-writer.md` | md（README.md・CLAUDE.md など）の追記・修正用の定義 |
| `st-reviewer.md` | レビュー用の定義 |
| `st-summarizer.md` | 要約用の定義 |

## 変更するとき

- モデルと推論の強さは、各ファイル先頭（frontmatter）の `model:`・`effort:` で決まる。変えたら、この表とルートの `CLAUDE.md` の表も直す。
- エージェントを足したら、この表と、ルートの `README.md` の構成一覧にも足す。
