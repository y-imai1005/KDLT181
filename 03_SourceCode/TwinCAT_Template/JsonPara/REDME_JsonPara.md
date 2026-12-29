# JSONパラメータ管理

## 概要

TwinCAT標準開発プラットフォームでは、装置設定値や各種パラメータをJSONファイルで管理する。

PLCはJSONファイルを読み込み、構造体へ変換した後、グローバル変数へ反映して使用する。

これにより、設定変更時にPLCコードを変更せず、JSONファイルのみを更新する運用を実現する。

---

# 管理方針

JSONファイルは以下の2箇所で管理する。

## ① 標準化リポジトリ

テンプレートおよび初期値の管理場所。

```text
TwinCAT-Standard-Platform
└─03_SourceCode
   └─TwinCAT_Template
      └─JsonPara
         └─Config
            └─Parameter.json
```

---

## ② TwinCAT Runtime

PLCが実際に参照する場所。

### Kernel Runtime

```text
C:\ProgramData\Beckhoff\TwinCAT\3.1\Boot\Config
```

### Usermode Runtime

```text
C:\ProgramData\Beckhoff\TwinCAT\3.1\Runtimes\UmRT_Default\3.1\Boot\Config
```

---

# PLC参照方法

PLCは実パスを指定せず、`PATH_BOOTPATH` を使用して参照する。

```pascal
sPathName := 'Config\Parameter.json';
ePath := PATH_BOOTPATH;
```

これにより、Kernel RuntimeとUsermode Runtimeの違いを意識せずに同一コードで利用できる。

---

# JSON例

```json
{
    "Conveyor": {
        "OnOff": true,
        "Speed": 100
    }
}
```

---

# 構造体例

JSONの階層と構造体の階層は一致させること。

```pascal
TYPE ST_Conveyor :
STRUCT
    OnOff : BOOL;
    Speed : INT;
END_STRUCT
END_TYPE

TYPE ST_Config :
STRUCT
    Conveyor : ST_Conveyor;
END_STRUCT
END_TYPE
```

---

# グローバル変数

```pascal
VAR_GLOBAL
    g_stConfig : ST_Config;
END_VAR
```

---

# JSON読込シーケンス

```text
Parameter.json
    ↓
FB_FileOpen
    ↓
FB_FileRead
    ↓
FB_FileClose
    ↓
SetSymbolFromJson
    ↓
g_stConfig更新
```

---

# JSON反映処理

```pascal
bResult := fbJsonDataType.SetSymbolFromJson(
    sJson,
    'ST_Config',
    SIZEOF(g_stConfig),
    ADR(g_stConfig)
);
```

実行後

```pascal
g_stConfig.Conveyor.OnOff = TRUE;
g_stConfig.Conveyor.Speed = 100;
```

となる。

---

# 他JSONファイルへの適用

本機能は `Parameter.json` および `ST_Config` 専用ではない。

読み込むJSONファイル名と構造体を変更することで、同一ロジックを利用して任意のJSONファイルを読込可能である。

例

```pascal
sPathName := 'Config\Recipe.json';
```

```pascal
bResult := fbJsonDataType.SetSymbolFromJson(
    sJson,
    'ST_Recipe',
    SIZEOF(g_stRecipe),
    ADR(g_stRecipe)
);
```

JSON

```json
{
    "RecipeNo": 1,
    "Speed": 500
}
```

構造体

```pascal
TYPE ST_Recipe :
STRUCT
    RecipeNo : INT;
    Speed : INT;
END_STRUCT
END_TYPE
```

グローバル変数

```pascal
VAR_GLOBAL
    g_stRecipe : ST_Recipe;
END_VAR
```

JSONと構造体の階層が一致していれば、同一の読込処理を利用できる。

以下のような設定ファイルへ展開可能である。

```text
Config
├─Parameter.json
├─Recipe.json
├─Alarm.json
├─System.json
└─IoMapping.json
```

---

# 運用手順

## 初回配置

標準化リポジトリのJSONファイルをTwinCAT RuntimeのConfigフォルダへ配置する。

```text
03_SourceCode\TwinCAT_Template\JsonPara\Config\Parameter.json
                                    ↓
                         Boot\Config\Parameter.json
```

---

## パラメータ変更

Runtime側のJSONファイルを編集する。

```text
Boot\Config\Parameter.json
```

---

# 命名規則

```text
Config
   ├─Parameter.json
   ├─Recipe.json
   ├─Alarm.json
   └─System.json
```

全ての設定ファイルは `Config` 配下で管理する。

---

# JSON構造ルール

JSONの階層とTwinCAT構造体の階層は一致させること。

JSON

```json
{
    "Conveyor": {
        "OnOff": true,
        "Speed": 100
    }
}
```

構造体

```pascal
TYPE ST_Conveyor :
STRUCT
    OnOff : BOOL;
    Speed : INT;
END_STRUCT
END_TYPE

TYPE ST_Config :
STRUCT
    Conveyor : ST_Conveyor;
END_STRUCT
END_TYPE
```

---

# 標準ルール

- JSONファイルは `Config` フォルダで管理する
- PLCは必ず `PATH_BOOTPATH` を使用して参照する
- JSON階層と構造体階層は一致させる
- DeviceおよびSequenceからJSONファイルを直接参照しない
- JSON読込はConfigManagerへ集約する
- 設定値は対応するグローバル構造体を経由して利用する
- FileOpen後は必ずFileCloseを実行する
- パラメータ変更時はJSONのみ変更し、PLCプログラム変更を不要とする
- 標準化リポジトリのJSONを正本とする
- JSONファイル名および構造体名は用途ごとに変更可能とする
- SetSymbolFromJson()を利用してJSONと構造体を自動マッピングする
- Parameter、Recipe、Alarm、System等の設定は同一方式で管理する

---

全ての設定情報をJSONで統一管理することで、TwinCAT標準開発プラットフォーム全体で共通利用可能な設定管理基盤とする。