# TwinCAT標準開発プラットフォーム

## 概要

本Repositoryは、PLC/IPC開発において、

**開発者が誰でも同じ手順・同じ環境・同じ品質基準で開発できる社内開発プラットフォーム**

を提供することを目的としています。

本活動における標準化は、開発者を縛るためのルール作りではありません。

フォルダ構成やドキュメント、開発フローなどを共通化することで、開発時の迷いを減らし、本来価値を生む設計・品質向上へ集中できる環境を提供します。

---

# 成果物体系

本プラットフォームでは、要求から設計、実装、テストまでを一貫して管理するため、成果物ごとに識別子を付与します。

成果物同士はIDで紐付けを行い、トレーサビリティを維持します。

---

## 成果物識別子

```text
REQ
Requirement

DES
Design

COD
Code

TST
Test
```

---

## フォルダとの対応

```text
01_Requirements
↓
REQ

02_Design
↓
DES

03_SourceCode
↓
COD

04_Test
↓
TST
```

---

# 開発プロセス

## テスト仕様と仕様書の並行作成

本プラットフォームでは、仕様書完成後にテスト仕様書を作成するのではなく、

仕様書とテスト仕様書を並行して作成することを推奨します。

従来

```text
要求
↓
仕様書作成
↓
設計
↓
実装
↓
テスト
```

本プラットフォーム

```text
要求
↓
TST作成
↓
REQ作成
↓
DES作成
↓
COD実装
↓
TST実施
```

TSTを先行して作成することで、

- 完成条件の明確化
- 不足仕様の早期発見
- チーム内認識の統一

を行います。

TSTは実装方法を定義するものではなく、

**「何ができれば完成なのか」**

を定義する成果物として扱います。

---

# トレーサビリティ

本プラットフォームでは、要求からテストまでを同一ID体系で管理します。

---

## ID形式

基本形式

```text
<成果物>-<Domain>-<No>
```

または

```text
<成果物>-<Domain>-<SubDomain>-<No>
```

---

## 記載例

```text
REQ-SEQUENCE-001
↓
DES-SEQUENCE-001
↓
COD-SEQUENCE-001
↓
TST-SEQUENCE-001
```

```text
REQ-DEVICE-IAI-001
↓
DES-DEVICE-IAI-001
↓
COD-DEVICE-IAI-001
↓
TST-DEVICE-IAI-001
```

同一機能は全成果物で同一番号を使用し、成果物間のトレーサビリティを維持します。

---

# AI活用方針

本プラットフォームでは、設計書作成、テスト仕様書作成、コード生成支援などにAIを活用することを推奨します。

AIは開発者の代替ではなく、設計および開発を支援するツールとして利用します。

---

## AI生成成果物のID管理

AIが生成する成果物についても、本Repositoryで定義した成果物ID体系を使用することを推奨します。

```text
REQ
Requirement

DES
Design

COD
Code

TST
Test
```

例

```text
REQ-SEQUENCE-001

DES-SEQUENCE-001

COD-SEQUENCE-001

TST-SEQUENCE-001
```

PlantUML、Excel、Markdown、Structured Textなど成果物形式に関わらず同一IDを維持してください。

---

## プロンプトの活用

設計書生成、テスト仕様書生成、コード生成などを行う場合は、

事前にプロジェクトで定義されたAI用プロンプト（指示書）を読み込ませることを推奨します。

これにより、

- 成果物フォーマットの統一
- 記載品質の均一化
- 命名規則の統一
- トレーサビリティ維持
- AIごとの差異低減

を実現します。

---

## 推奨フロー

```text
要求仕様
↓
AI用プロンプト読込
↓
AIによる生成
↓
開発者レビュー
↓
正式成果物へ反映
```

---

## AI用プロンプト例

AI用プロンプト（指示書）は `.claude/rules/` に格納しています。

Claude Codeでは、対象フォルダのファイルを扱うときに自動で読み込まれます。

```text
.claude/rules/AI_PUML_Generation_Rule.md

.claude/rules/AI_COD_Generation_Rule.md

.claude/rules/AI_TST_Generation_Rule.md
```

AI生成物は必ず開発者がレビューし、正式成果物へ反映してください。

## AIエージェント共通ルール（AGENTS.md）

ルートの `AGENTS.md` に、AIツール（Claude Code・Codex・GitHub Copilot・Cursor など）を問わず守らせたいルールをまとめています。

- プロジェクト概要、フォルダと成果物IDの対応
- 作業の進め方（実装・編集の前に計画を示し、承認を得てから実装する。誤字修正・1行の変更は例外）
- 作業前に読むルールファイル（上記 `.claude/rules/` など）と、命名規則は本READMEを正とすること
- TwinCATファイルの編集禁止範囲・XML編集時の注意
- ビルド・テストができないことと、作業後の報告内容
- Git運用・ドキュメント運用

---

# Golden Path

Golden Pathとは、

**推奨開発ルート**

を意味します。

開発者は以下の手順に従うことで、標準的な開発を開始できます。

```text
① 標準Repositoryをコピー

② 案件名へ変更

③ 要求整理

④ TST作成

⑤ REQ作成

⑥ DES作成

⑦ TwinCAT実装（COD）

⑧ TST実施

⑨ リリース

⑩ 改善内容を標準Repositoryへ反映
```

---

## Golden Pathの考え方

本プラットフォームでは、

```text
要求
↓
設計
↓
実装
↓
テスト
```

ではなく、

```text
要求
↓
TST
↓
REQ
↓
DES
↓
COD
↓
TST
```

という流れを推奨します。

最初にシステムテスト項目を定義することで、

- 完成条件を明確化する
- 不足仕様を抽出する
- 設計の方向性を統一する
- トレーサビリティを維持する

ことを目的としています。

---

# 標準プロジェクト構成

```text
StandardProject

├─01_Requirements
│
├─02_Design
│
├─03_SourceCode
│
├─04_Test
│
├─05_Release
│
├─06_Knowledge
│
├─AGENTS.md    AIエージェント共通ルール（ツールを問わず適用）
│
├─CLAUDE.md    Claude Code 用の指示
│
└─README.md
```

---

## 01_Requirements

要求仕様を管理します。

成果物ID：REQ

例

```text
要求仕様書
機能仕様書
IO仕様書
エラー仕様書
```

---

## 02_Design

設計資料を管理します。

成果物ID：DES

例

```text
システム設計書
状態遷移表
変数管理表
アラーム設計書
PlantUML
```

---

## 03_SourceCode

ソースコードを管理します。

成果物ID：COD

例

```text
TwinCATProject
Library
Generated
```

---

## 04_Test

試験関連資料を管理します。

成果物ID：TST

例

```text
テスト仕様書
テスト結果
不具合管理
```

---

## 05_Release

リリース関連資料を管理します。

例

```text
リリースノート
納品資料
操作説明書
```

---

## 06_Knowledge

設計ノウハウを蓄積します。

例

```text
Robot
Safety
ErrorHandling
StateControl
Communication
LessonsLearned
```
---
## 07_Information

プロジェクトに使用する機材の資料やお客様資料を管理します。


---

# Git運用

以下の運用方法でGitを活用します。

## ブランチ構成

ブランチごとに以下の役割を定めて運用します。

```text
main
正式版

develop
開発統合版

feature/xxx
機能開発

fix/xxx
修正

hotfix/xxx
緊急修正
```

---

## ブランチ戦略

mainからdevelopのブランチを作成して、
ブランチ作成時はdevelopから行います。
機能追加はfeature、不具合修正はfixで命名して作成します。

作業完了後は、developブランチにマージします。

機能確認後にdevelopブランチをmainへマージします。

```text
                 +--------+
                 |  main  |
                 +--------+
                      ▲
                      │
                      │ Release
                      │
                 +---------+
                 | develop |
                 +---------+
                    ▲    ▲
                    │    │
               merge│    │Merge
                    │    │
         +----------+    +----------+
         |                          |
+---------------+          +---------------+
|  feature/xxx  |          |    fix/xxx    |
+---------------+          +---------------+
         ▲                          ▲
         |                          |
         +----------+    +----------+
                    │    │
              branch│    │branch
                    │    │

                  +---------+
                  | develop |
                  +---------+
                      ▲
                      │
                      │ branch
                      │
                  +--------+
                  |  main  |
                  +--------+
```

---

## 基本ルール

- mainへ直接コミットしない
- 作業を行う場合は、内容に適したブランチを切り作業する
- レビュー後にdevelopへ統合する
- リリース時にmainへ反映する
- コミット時はコメントに変更内容を記載する

---

# 命名規則

命名規則は最小限とします。

目的は、

- 可読性向上
- 保守性向上
- グローバル変数乱立防止

です。

例

```text
g_    グローバル変数
i_    入力変数
o_    出力変数
FB_   Function Block
F_    Function
ST_   構造体
EN_   Enum
I_    Interface
```

---

# 最終目標

本活動の目的は、

**「同じコードを書くこと」ではなく、**
**「同じ品質で開発できること」**

です。

フォルダ構成、テンプレート、開発フローを共通化し、設計ノウハウを蓄積することで、

開発者が本来集中すべき設計・実装・品質向上へ時間を使える開発環境を実現します。