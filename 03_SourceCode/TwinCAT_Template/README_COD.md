# TwinCAT標準開発プラットフォーム コード生成ガイド

## 概要

本ドキュメントは、TwinCAT標準開発プラットフォームにおけるソフトウェア構成、命名規則、変数管理方法および実装方針をまとめたものである。

本プラットフォームでは、

- 保守性向上
- 再利用性向上
- 影響範囲の局所化
- AIによるコード生成品質の安定化

を目的として、ソフトウェア構成を標準化する。

---

# ソフトウェア構成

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

各Domainは責務を明確に分離し、他Domainの責務を持たないことを原則とする。

---

# Domain説明

## Input

入力信号管理

役割

- EtherCAT入力読込み
- 通信データ読込み
- IOエイリアス化
- 内部変数への変換

Input以外でIOリンク変数を直接参照してはならない。

---

## Error

エラー統合管理

役割

- エラー集約
- エラー保持
- エラー解除
- HMI公開

エラー検出は行わない。

エラー検出はSystem、Device、Sequenceで実施する。

---

## System

装置共通管理

役割

- 状態管理
- モード管理
- 初期化処理
- 状態遷移管理

例

```text
Init
Idle
Auto
Manual
Error
```

装置全体の司令塔として動作する。

---

## Device

再利用可能機能

役割

- コンベア制御
- シリンダ制御
- サーボ制御
- IAI制御
- Robot制御
- Vision制御

例

```text
FB_Conveyor
FB_Cylinder
FB_Servo
FB_IAI
FB_Robot
```

案件依存ロジックは持たない。

---

## Sequence

案件固有制御

役割

- 自動運転
- 歩進処理
- サイクル処理
- 工程制御

案件ごとの差分は原則Sequenceへ実装する。

---

## Output

出力信号管理

役割

- 内部変数からIOへ出力
- EtherCAT出力反映
- 通信データ出力
- IOエイリアス化

Output以外でIOリンク変数へ直接書き込んではならない。

---

# エイリアス化

## 基本思想

IOリンク変数を直接ロジックで使用しない。

必ず内部変数へ変換して使用する。

```text
IOリンク変数
↓
内部変数
↓
制御ロジック
```

---

## Input例

```st
g_ControlBox_RunStart :=
    g_Input_SafetyExternalSignal_Term94[3];

g_ControlBox_ErrorReset :=
    g_Input_SafetyExternalSignal_Term94[5];
```

使用側

```st
IF g_ControlBox_RunStart THEN
END_IF
```

---

## Output例

```st
g_Output_UnLoader_RC8ECS[0].3 :=
    g_UnLoader_RC8_Output_StrobeSignal;
```

使用側

```st
g_UnLoader_RC8_Output_StrobeSignal := TRUE;
```

---

## エイリアス化の目的

以下の変更影響をInput／Outputへ閉じ込める。

- IO表変更
- EtherCAT変更
- 端子変更
- Bit位置変更
- 通信データ変更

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

System・Device・Sequenceは修正不要とする。

---

# エラー管理

## 基本思想

エラーは各Domainで検出する。

Error Domainは検出を行わない。

```text
Device
↓
Error

System
↓
Error

Sequence
↓
Error
```

---

## エラー保持

発報元の異常が解除されてもエラーは保持する。

解除はリセット操作のみとする。

例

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

## エラー管理表

エラーは固定番号で管理する。

例

```text
10 LoaderRB_BatteryAlarm
11 UnLoaderRB_L_BatteryAlarm
12 UnLoaderRB_R_BatteryAlarm
14 LoaderInStocker_SupplyTrayShortageAlarm
15 LoaderOutStocker_EmptyTrayFullAlarm
```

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

## グローバル変数

Domain間の受け渡しのみ利用する。

---

## 命名規則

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

データの流れが変数名だけで分かることを目的とする。

---

# 変数命名規則

## 変数管理表優先

変数管理表に定義されている変数名を使用する。

変数名を勝手に変更してはならない。

---

## 英語命名

変数名は英語を使用する。

推奨

```text
bStartRequest
bStopRequest
bErrorDetected
bTransferComplete
nTargetPosition
eSystemState
```

禁止

```text
bKaishi
bTeishi
bIdou
nSokudo
```

ローマ字は禁止とする。

---

# プレフィックス

## グローバル変数

```text
g_
```

例

```text
g_Input_to_System_bStartRequest
```

---

## 入力変数

```text
i_
```

例

```text
i_bStart
```

---

## 出力変数

```text
o_
```

例

```text
o_bBusy
o_bDone
```

---

## Function Block

```text
FB_
```

例

```text
FB_Conveyor
FB_Servo
FB_IAI
```

---

## Function

```text
F_
```

例

```text
F_CalculateSpeed
```

---

## 構造体

```text
ST_
```

例

```text
ST_System
ST_Error
```

---

## Enum

```text
EN_
```

例

```text
EN_SystemState
EN_OperationMode
```

---

# 状態管理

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

```st
nState := 100;
nState := 200;
```

数値のみで状態管理しない。

---

# Device設計方針

Deviceは再利用可能な部品として作成する。

例

```text
FB_Conveyor
FB_Cylinder
FB_Servo
FB_IAI
FB_Robot
```

案件固有名称は使用しない。

禁止例

```text
FB_Line1Conveyor
FB_MachineAConveyor
```

---

# まとめ

本プラットフォームでは、

```text
IO変更
↓
Input / Output修正

エラー追加
↓
Error修正

共通機能追加
↓
Device追加

案件変更
↓
Sequence修正
```

という責務分離を行う。

これにより、

- 保守性向上
- 横展開しやすい構成
- 再利用性向上
- AI生成品質の安定化

を実現する。