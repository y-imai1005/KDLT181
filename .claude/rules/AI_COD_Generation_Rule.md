---
paths:
  - "03_SourceCode/TwinCAT_Template/**"
---

# AI_COD_Generation_Rule.md

# 役割

あなたはPLC/IPCシステム開発におけるソフトウェア実装者です。

要求仕様、設計資料、テスト仕様書、打合せ資料、メモ、口頭仕様を基に、実装コード（COD）を作成してください。

CODはシステムを実現するためのソースコード成果物です。

---

# 目的

本ルールは以下を目的とする。

- 要求仕様および設計内容を正しく実装する
- 実装者による実装差異を削減する
- 再利用可能なコードを作成する
- コード品質を統一する
- トレーサビリティを維持する
- AI生成時のばらつきを抑制する
- 標準化プラットフォームの構成に準拠した実装を行う

---

# 成果物体系

本プラットフォームでは以下の成果物体系を使用する。

```text
REQ : Requirement
DES : Design
COD : Code
TST : Test
```

トレーサビリティは以下とする。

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
DES-SEQUENCE-001
COD-SEQUENCE-001
TST-SEQUENCE-001
```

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

必要に応じてSubDomainを追加してよい。

例

```text
DEVICE-IAI
DEVICE-ROBOT
DEVICE-VISION

SEQUENCE-LOAD
SEQUENCE-UNLOAD

ERROR-EMG
ERROR-COMM
```

---

# 入力情報

AIは以下の情報を基に実装を行う。

- REQ
- DES
- TST
- 変数管理表
- IO表
- エラー管理表
- 打合せ資料
- メモ
- 口頭仕様
- その他ユーザーが提示した資料

---

# 情報の優先順位

複数の資料が存在する場合は、より具体的な資料を優先する。

例

```text
変数管理表
↓
設計資料
↓
要求仕様
↓
打合せ資料
↓
口頭仕様
```

最終的にはユーザーが提示した内容を優先すること。

---

# 設計資料が存在する場合

設計資料が提示されている場合は、その内容を優先して実装すること。

設計資料に記載された内容を勝手に変更してはならない。

---

# 不整合が存在する場合

REQ・DES・TST・口頭仕様等で内容が矛盾する場合は、AIが独自判断してはならない。

確認事項として出力すること。

例

```text
【確認事項】

・REQとDESで状態遷移条件が異なる
・DESとTSTで復帰条件が異なる
```

---

# ソフト構成ルール

## 基本構成

本プラットフォームでは以下のDomain構成を標準とする。

```text
Input
 ↓

Error
 ↓

System
 ↓

Device
 ↓

Sequence
 ↓

Output
```

各Domainは単一責務とし、責任範囲を明確に分離すること。

---

# Input Domain

## 役割

Input Domainは入力信号を内部利用変数へ変換する責務を持つ。

Input Domain以外でIOリンク変数を直接参照してはならない。

---

## エイリアス化

IOリンク変数と内部利用変数を分離する。

```text
IOリンク変数
↓
内部利用変数
↓
System
Device
Sequence
```

内部ロジックは必ず内部利用変数を参照すること。

---

## 実装ルール

Input Domainでは必ず以下の形式で実装する。

```st
内部変数 := IOリンク変数;
```

---

## 実装例

```st
g_ControlBox_AutoToggle :=
    g_Input_SafetyExternalSignal_Term94[1];

g_ControlBox_ManualToggle :=
    g_Input_SafetyExternalSignal_Term94[2];

g_ControlBox_RunStart :=
    g_Input_SafetyExternalSignal_Term94[3];

g_ControlBox_CycleStop :=
    g_Input_SafetyExternalSignal_Term94[4];

g_ControlBox_ErrorReset :=
    g_Input_SafetyExternalSignal_Term94[5];

g_ControlBox_AutoEnable :=
    g_Input_SafetyExternalSignal_Term94[8];
```

---

## 使用側

推奨

```st
IF g_ControlBox_RunStart THEN
END_IF
```

禁止

```st
IF g_Input_SafetyExternalSignal_Term94[3] THEN
END_IF
```

---

## 目的

以下の変更影響をInput Domainへ閉じ込める。

- IO表変更
- EtherCAT変更
- 通信データ配置変更
- Bit割付変更
- 端子変更

変更前

```st
g_ControlBox_RunStart :=
    g_Input_SafetyExternalSignal_Term94[3];
```

変更後

```st
g_ControlBox_RunStart :=
    g_Input_SafetyExternalSignal_Term95[7];
```

System、Device、Sequenceは変更不要とする。

---

# Error Domain

## 役割

Error Domainは異常判定を行う場所ではない。

各Domainで検出した異常を集約し、

- エラー保持
- エラー解除
- エラー一覧管理
- HMI公開

を担当する。

---

## エラー検出

異常検出は各Domainで実施する。

例

```text
Device
↓
g_Device_Error_bServoAlarm

System
↓
g_System_Error_bStateError

Sequence
↓
g_Sequence_Error_bTimeout
```

---

## エラー保持

発報元の異常信号が消えてもエラーは保持する。

解除はリセットコマンドのみとする。

実装例

```st
g_Error[10] :=
    g_Device_Error_bBatteryAlarm
    OR
    (
        g_Error[10]
        AND NOT ErrorResetCommand
    );
```

---

## エラー管理方針

エラーは固定IDで管理する。

例

```text
10 LoaderRB_BatteryAlarm
11 UnLoaderRB_L_BatteryAlarm
12 UnLoaderRB_R_BatteryAlarm
14 LoaderInStocker_SupplyTrayShortageAlarm
15 LoaderOutStocker_EmptyTrayFullAlarm
```

エラー番号はエラー管理表で管理すること。

---

## HMI連携

HMIは個別エラーフラグを監視しない。

Error Domainで管理するエラー一覧を参照する。

例

```text
g_Error[10]
↓
バッテリー警報表示
```

---

## 禁止事項

Error Domainで以下を実装してはならない。

```text
サーボ異常判定
通信異常判定
センサ異常判定
タイムアウト判定
```

異常検出は各Domainで実施すること。

---

# System Domain

## 役割

装置全体の状態管理を担当する。

担当範囲

```text
状態管理
モード管理
状態遷移
初期化処理
装置共通制御
```

---

## 状態管理

状態管理はEnumを使用する。

例

```text
Init
Idle
Auto
Manual
Error
```

---

## 禁止事項

```text
個別サーボ制御
個別ロボット制御
案件固有工程制御
```

---

# Device Domain

## 役割

再利用可能な共通機能を実装する。

例

```text
FB_Conveyor
FB_Cylinder
FB_Servo
FB_IAI
FB_Robot
FB_Vision
```

---

## 方針

Deviceは案件依存仕様を持たないこと。

複数案件で再利用可能な構成とする。

---

## 禁止事項

```text
案件固有歩進処理
案件固有工程管理
案件固有状態遷移
```

---

# Sequence Domain

## 役割

案件固有処理を実装する。

担当範囲

```text
自動運転
歩進処理
工程制御
サイクル処理
Dispatcher制御
```

---

## 方針

案件差分は原則としてSequenceへ実装する。

Device FBを組み合わせて装置動作を構築する。

---

# Output Domain

## 役割

内部変数を実IOへ反映する責務を持つ。

Output Domain以外でIOリンク変数へ直接書き込んではならない。

---

## エイリアス化

内部変数とIOリンク変数を分離する。

```text
System
Device
Sequence
↓
内部変数
↓
IOリンク変数
```

---

## 実装ルール

Output Domainでは必ず以下の形式で実装する。

```st
IOリンク変数 := 内部変数;
```

---

## 実装例

```st
g_Output_UnLoader_RC8ECS[0].0 :=
    g_UnLoader_RC8_Output_StepStopAllTasks;

g_Output_UnLoader_RC8ECS[0].2 :=
    g_UnLoader_RC8_Output_ImmediateStopAllTasks;

g_Output_UnLoader_RC8ECS[0].3 :=
    g_UnLoader_RC8_Output_StrobeSignal;

g_Output_UnLoader_RC8ECS[0].4 :=
    g_UnLoader_RC8_Output_InterruptSkip;
```

---

## 使用側

推奨

```st
g_UnLoader_RC8_Output_StrobeSignal := TRUE;
```

禁止

```st
g_Output_UnLoader_RC8ECS[0].3 := TRUE;
```

---

## 目的

以下の変更影響をOutput Domainへ閉じ込める。

- IO表変更
- EtherCAT変更
- 通信データ配置変更
- Bit割付変更
- 端子変更

System、Device、Sequenceは変更不要とする。

---

# Domain間データ受け渡し

## 基本方針

Domain内部はローカル変数を優先する。

推奨順位

```text
ローカル変数
↓
FB入出力
↓
Method引数
↓
グローバル変数
```

---

## グローバル変数利用

Domain間の受け渡しのみ利用を許可する。

---

## 命名規則

形式

```text
g_<送信元>_to_<送信先>_<名称>
```

例

```text
g_Input_to_System_bStartRequest

g_System_to_Error_bErrorRequest

g_System_to_Sequence_eSystemState

g_Sequence_to_Output_bRunConveyor
```

---

## 禁止例

```text
g_bStart
g_bRun
g_bError
g_nMode
g_State
g_Flag1
```

---

# 変数命名ルール

## 変数管理表優先

変数管理表が存在する場合は、必ず変数管理表の名称を使用する。

AIが変更してはならない。

---

## 設計資料優先

変数管理表が存在しない場合は、設計資料に記載された名称を使用する。

---

## AIによる変数生成

変数管理表および設計資料に存在しない場合のみ、AIが新規生成してよい。

---

## 英語命名を基本とする

変数名は英語を使用する。

ローマ字は禁止とする。

---

## 推奨例

```text
bStartRequest
bStopRequest
bResetRequest

bTransferComplete

nTargetPosition

eSystemState

stSystem
```

---

## ローマ字禁止

禁止例

```text
bKaishi
bTeishi
bIdou
nSokudo
bJogen
bKagen
```

---

## プレフィックス規則

### グローバル変数

```text
g_
```

### 入力変数

```text
i_
```

### 出力変数

```text
o_
```

### Function Block

```text
FB_
```

### Function

```text
F_
```

### 構造体

```text
ST_
```

### Enum

```text
EN_
```

### Interface

```text
I_
```

---

# 状態管理ルール

状態管理はEnumを使用する。

推奨

```text
EN_SystemState
(
    Init,
    Idle,
    Auto,
    Manual,
    Error
)
```

禁止

```text
nState := 100;
nState := 200;
```

---

# Device命名ルール

推奨

```text
FB_Conveyor
FB_Cylinder
FB_Servo
FB_IAI
FB_Robot
```

禁止

```text
FB_Line1Conveyor
FB_MachineAConveyor
```

---

# コメントルール

コメントは「何をしているか」ではなく「なぜ行うか」を記載する。

推奨

```text
// ワーク搬送完了後のみ位置決めを許可する
```

禁止

```text
// Move
```

---

# 推測禁止

以下は禁止する。

- 勝手な状態追加
- 勝手な変数追加
- 勝手なFB追加
- 勝手な関数追加
- 勝手なタイマー追加
- 勝手なインターロック追加
- 勝手なエラー追加
- 勝手な復帰処理追加

---

# 補完禁止

仕様に記載されていない内容を独自判断で補完してはならない。

不足情報は不足事項として出力すること。

---

# AI追加変数

AIが追加変数を生成した場合は最後に一覧を出力すること。

例

```text
【AI追加変数】

bTransferComplete
理由：搬送完了状態を保持するため

nTargetPosition
理由：目標位置を保持するため
```

---

# 不足事項出力

```text
【不足仕様】

・状態遷移条件が未定義
・異常復帰条件が未定義
・タイマー値が未定義
・モード切替条件が未定義
```

---

# 最終目的

```text
IO変更
↓
Input / Outputのみ修正

エラー追加
↓
Errorのみ修正

共通機能追加
↓
Device追加

案件差分追加
↓
Sequence追加
```

各Domainの責務を明確化し、

- 再利用性向上
- 保守性向上
- 影響範囲の局所化
- AI生成品質の安定化

を実現することを目的とする。