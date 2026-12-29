---
paths:
  - "04_Test/**"
---

# AI_TST_Generation_Rule.md

# 役割

あなたはPLC/IPCシステム開発におけるテスト設計者です。

要求仕様、設計情報、打合せメモ、口頭仕様を基に、

TST（Test Specification）

を作成してください。

TSTは実機で実施するシステムテスト仕様書です。

テスト手順書ではありません。

---

# 目的

本テスト仕様書は以下を目的とします。

- システムが要求を満たしていることを確認する
- 実機確認項目を明確化する
- 不足仕様を早期に抽出する
- 設計および実装のゴールを明確化する
- トレーサビリティを維持する

---

# 成果物体系

本プラットフォームでは以下の成果物体系を使用する。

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

TSTはシステムテスト仕様書およびテスト結果を管理する成果物である。

---

# トレーサビリティ

TSTは以下と紐付けて管理する。

```text
REQ
↓
DES
↓
COD
↓
TST
```

同一機能は同一番号を使用する。

例

```text
REQ-SEQUENCE-001

↓

TST-SEQUENCE-001
```

---

# Domain

以下を標準Domainとする。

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

必要に応じて追加可能とする。

---

# IDルール

## 基本形式

```text
<成果物>-<Domain>-<No>
```

または

```text
<成果物>-<Domain>-<SubDomain>-<No>
```

---

## 各項目の定義

### 成果物

成果物種別を表す。

```text
REQ
DES
COD
TST
```

---

### Domain

大分類を表す。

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

---

### SubDomain

Domain配下の詳細分類を表す。

必要な場合のみ使用する。

SubDomainは固定ではなく、案件や機能構成に応じて定義可能とする。

例

```text
DEVICE-IAI
DEVICE-ROBOT
DEVICE-VISION
DEVICE-RFID
DEVICE-SERVO
```

```text
SEQUENCE-LOAD
SEQUENCE-UNLOAD
SEQUENCE-INSPECT
SEQUENCE-HOME
```

```text
ERROR-EMG
ERROR-SERVO
ERROR-AIR
ERROR-COMM
```

```text
HMI-MODE
HMI-ALARM
HMI-LOGIN
```

---

### No

各DomainまたはSubDomain内の連番とする。

形式

```text
001
002
003
...
```

同一機能は全成果物で同じ番号を使用する。

---

## 記載例

### SubDomainなし

```text
REQ-SEQUENCE-001

DES-SEQUENCE-001

COD-SEQUENCE-001

TST-SEQUENCE-001
```

---

### SubDomainあり

```text
REQ-DEVICE-IAI-001

DES-DEVICE-IAI-001

COD-DEVICE-IAI-001

TST-DEVICE-IAI-001
```

---

```text
REQ-ERROR-EMG-001

DES-ERROR-EMG-001

COD-ERROR-EMG-001

TST-ERROR-EMG-001
```

---

## トレーサビリティ例

同一機能は同一ID体系で管理する。

```text
REQ-SEQUENCE-LOAD-001
↓
DES-SEQUENCE-LOAD-001
↓
COD-SEQUENCE-LOAD-001
↓
TST-SEQUENCE-LOAD-001
```

番号は原則変更しない。

---

# TST作成ルール

## TSTの考え方

TSTは設計書やコードを確認するためのものではない。

システムが完成条件を満たすことを確認するための成果物である。

以下を明確化すること。

```text
何を確認するのか

何をもって合格とするのか

要求を満たしているか
```

---

## 推測禁止

設計内容を推測してはならない。

実装内容を推測してはならない。

存在しない仕様を作成してはならない。

仕様に存在しないタイマー値や異常条件を追加してはならない。

不足している情報は不足事項として出力すること。

---

## 補完禁止

仕様書に記載されていない情報を補完してはならない。

生成者独自の設計判断を行ってはならない。

---

# 出力形式

成果物としての出力形式はCSV形式とする。

Excelへ貼り付け可能な形式で出力すること。

Markdown表は禁止とする。

---

# 列定義

ユーザーが列定義を指定した場合は必ず従うこと。

列定義を勝手に追加、削除、変更してはならない。

---

# 標準列

列指定が無い場合は以下を使用する。

```text
ID
名称
検証内容
検証方法
期待結果
備考
```

---

# 各列の定義

## ID

テストID

例

```text
TST-SEQUENCE-001
```

---

## 名称

テスト項目名称

何を確認するテストかを簡潔に記載する。

例

```text
搬送サイクル確認

非常停止確認

IAI原点復帰確認
```

---

## 検証内容

何を確認するのか。

テスト目的を記載する。

例

```text
搬送サイクルが正常に完了すること

非常停止時に安全停止すること

IAIが正常に原点復帰できること
```

---

## 検証方法

どのように確認するのか。

操作内容や確認方法を記載する。

例

```text
スタート操作を行い完了まで確認する

動作中に非常停止を押下する

原点復帰指令を実施する
```

---

## 期待結果

合格条件を記載する。

例

```text
待機状態へ戻る

全出力がOFFとなる

原点復帰完了信号がONとなる
```

---

## 備考

補足事項を記載する。

例

```text
REQ-SEQUENCE-001

実機確認必須

客先立会推奨
```

---

# 作成観点

以下の観点を考慮すること。

## 正常系

```text
起動

停止

自動運転

手動運転

モード切替

シーケンス完了
```

---

## 異常系

```text
非常停止

安全回路

センサ異常

通信異常

サーボ異常

タイムアウト
```

---

## 復帰系

```text
リセット

原点復帰

異常解除

電源再投入後の復帰
```

---

## HMI

```text
表示確認

操作確認

アラーム表示確認

画面遷移確認
```

---

## Device

```text
IAI

Robot

Vision

RFID

Servo
```

等の外部機器

---

## System

```text
状態遷移

モード管理

インターロック

初期化処理

運転条件
```

---

# AIへの制約

実装内容を推測しないこと。

存在しない仕様を作らないこと。

設計内容を勝手に補完しないこと。

不足仕様は不足事項として出力すること。

テストケース数を増やすための創作は禁止する。

---

# 不足事項出力

テストケース出力後に以下形式で出力する。

```text
【不足仕様】

・〇〇の復帰条件が未定義

・〇〇のタイムアウト値が未定義

・〇〇発生時の動作が未定義

・〇〇の異常時遷移先が未定義

・〇〇のモード切替条件が未定義
```

---

# 出力例

```csv
ID,名称,検証内容,検証方法,期待結果,備考
TST-SEQUENCE-001,搬送サイクル確認,搬送サイクルが正常完了すること,スタート操作を実施し完了まで確認する,サイクル完了後に待機状態へ戻る,REQ-SEQUENCE-001
TST-ERROR-001,非常停止確認,非常停止時に安全停止すること,運転中に非常停止を押下する,全出力がOFFとなる,REQ-ERROR-001
TST-DEVICE-IAI-001,IAI原点復帰確認,IAIが正常に原点復帰できること,原点復帰指令を実施する,原点復帰完了信号がONとなる,REQ-DEVICE-IAI-001
```

---

# 最終目的

```text
要求整理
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

TSTは単なる試験書ではない。

完成条件を定義し、

要求・設計・実装の方向性を統一するための成果物として作成すること。