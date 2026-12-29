# TST（テスト仕様書）運用ルール

## 概要

本プロジェクトでは、TST（Test Specification）をシステムテスト仕様書として管理する。

---

# TST管理方針

## Excelを正本とする

TSTはExcelを正本として管理する。

AI生成結果はドラフトとして利用し、最終的なレビュー・承認・管理はExcel上で行う。

AIはテスト仕様書作成の補助ツールとして利用し、最終成果物はExcelとする。

---

## シート構成

テスト仕様書は分類単位でシートを分割して管理する。

例

```text
SYSTEM
INPUT
OUTPUT
HMI
DEVICE
ERROR
SEQUENCE
OTHER
```

案件規模によってはSubDomain単位で分割してもよい。

例

```text
DEVICE-IAI
DEVICE-ROBOT
DEVICE-SERVO

SEQUENCE-LOAD
SEQUENCE-UNLOAD
SEQUENCE-HOME

ERROR-EMG
ERROR-SERVO
ERROR-COMM
```

機能単位でレビューしやすくするため、原則として全テストケースを1シートに集約しない。

---

# AIを利用したTST作成

## 基本方針

要求仕様書だけでなく、以下の情報をAIへ入力してTSTを作成する。

- 要求仕様書
- 設計資料
- 打合せメモ
- チャット履歴
- メール内容
- 口頭仕様
- ヒアリング内容

AIは入力された情報を整理し、TST生成ルールに従ってテスト仕様を作成する。

---

## 運用フロー

```text
要求整理
↓
打合せ内容整理
↓
AIへ投入
↓
CSV形式でTST生成
↓
Excelへ貼り付け
↓
レビュー
↓
TST確定
```

---

## CSV貼り付け運用

Excel側にはあらかじめ各シートの列定義を作成しておく。

AIには列定義に従ってCSV形式で出力させる。

出力結果をそのままExcelへ貼り付けることで、テスト仕様書を作成する。

```text
AI出力
↓
CSVコピー
↓
該当シートへ貼り付け
↓
TST完成
```

---

# 列定義

標準列は以下とする。

```text
ID
名称
検証内容
検証方法
期待結果
備考
```

例

```csv
ID,名称,検証内容,検証方法,期待結果,備考
TST-SEQUENCE-001,搬送サイクル確認,搬送サイクルが正常完了すること,スタート操作を実施し完了まで確認する,サイクル完了後に待機状態へ戻る,REQ-SEQUENCE-001
```

案件ごとに列を追加する場合はExcel側の列定義を変更し、AIにはその列定義を提示すること。

AIは指定された列定義に必ず従うこと。

---

# Domain

標準Domainは以下とする。

```text
DB
SYSTEM
INPUT
OUTPUT
HMI
DEVICE
ERROR
SEQUENCE
OTHER
```

必要に応じてSubDomainを追加する。

例

```text
DEVICE-IAI
DEVICE-ROBOT
DEVICE-VISION
DEVICE-RFID

SEQUENCE-LOAD
SEQUENCE-UNLOAD
SEQUENCE-HOME

ERROR-EMG
ERROR-SERVO
ERROR-COMM

HMI-MODE
HMI-ALARM
HMI-LOGIN
```

---

# IDルール

基本形式

```text
TST-<Domain>-<No>
```

または

```text
TST-<Domain>-<SubDomain>-<No>
```

例

```text
TST-SYSTEM-001
TST-SEQUENCE-001

TST-DEVICE-IAI-001
TST-ERROR-EMG-001
TST-SEQUENCE-LOAD-001
```

REQと同一番号を使用すること。

---

# AI生成時のルール

## 推測禁止

AIは以下を行ってはならない。

- 実装内容を推測する
- 設計内容を推測する
- 存在しない仕様を作成する
- 存在しない異常を作成する
- 存在しない動作を作成する
- 存在しないタイマー値を作成する
- 存在しないインターロックを作成する

---

## 補完禁止

AIは以下を行ってはならない。

- 独自判断による仕様補完
- 実装都合によるテスト追加
- テスト件数を増やすための創作
- 推測による異常系追加
- 推測による復帰条件追加

---

## 不足仕様の抽出

情報が不足している場合は、テストケース出力後に不足事項として出力する。

例

```text
【不足仕様】

・異常解除条件が未定義
・通信異常発生時の遷移先が未定義
・タイムアウト時間が未定義
・モード切替条件が未定義
・復帰条件が未定義
```

不足事項は仕様検討時の壁打ち資料として活用する。

---

# AIプロンプト利用ルール

設計書生成、コード生成、テスト仕様書生成を行う場合は、案件共通のルールファイルを事前に読み込ませることを推奨する。

例

```text
AI_REQ_Generation_Rule.md
AI_DES_Generation_Rule.md
AI_COD_Generation_Rule.md
AI_TST_Generation_Rule.md
```

これにより以下を実現する。

- 命名規則の統一
- 出力品質の安定化
- トレーサビリティ維持
- 案件間の統一運用
- AI出力ばらつきの低減

---

# AI活用の目的

本プラットフォームでは、AIを壁打ち相手として活用する。

要求仕様、打合せ内容、設計メモ、口頭仕様をAIへ入力し、テスト観点や不足仕様を早期に抽出することを目的とする。

AIはテスト仕様書のドラフト作成を支援し、人によるレビューを前提とする。

---

# 目的

本TST運用の目的は以下とする。

- システムが要求を満たしていることを確認する
- 完成条件を明確化する
- 実機確認項目を整理する
- 不足仕様を早期に発見する
- REQ/DES/COD/TSTのトレーサビリティを維持する
- AIを活用して効率的にテスト仕様書を作成する
- Excelを正本としてレビュー可能な状態を維持する
- 案件間で統一されたテスト仕様書管理を実現する