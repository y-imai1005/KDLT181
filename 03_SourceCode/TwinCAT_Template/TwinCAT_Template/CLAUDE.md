## 言語

- コード内コメントは日本語で書く。

## 編集ルール

### 編集禁止

- `*.tsproj` は編集しない。
- I/O 構成（デバイス・ターミナル・リンク設定）は編集しない。
-  `_Config/IO/` 配下の `*.xti` も I/O 構成として編集しない。
-  自動生成物（`*.tmc`、`_CompileInfo/`、`_Boot/` など）は編集しない。

### XML 編集時の注意

- ST コードは XML 内の `<![CDATA[ ... ]]>` に格納されている。CDATA の外側の XML 構造は変更しない。
- 既存要素の `Id`（GUID）は変更しない。
- 新しい POU・Method・Property・Action などを追加する場合は、新しい GUID を生成して付与する。既存の GUID を流用・複製しない。
- 既存ファイルの文字コード・BOM の有無・改行コードを維持する。
- 変更は必要な箇所に限定し、無関係な整形（インデント変更・空白削除など）は行わない。

### 新規 POU / DUT / GVL の追加手順

1. 適切なフォルダ（POUs / DUTs / GVLs）に XML ファイルを作成する。既存の同種ファイルの構造を参考にする。
2. `*.plcproj` にファイルを登録する（既存の登録エントリと同じ形式で追加する）。

## 命名規則

ルートの README.md「命名規則」を正とする。ここではそれを具体的にしたものを書く。

### 共通

- 名前本体は PascalCase で書く（例: `MotorSpeed`）。

### POU・DUT・GVL の接頭辞

| 種別 | 接頭辞 | 例 |
|---|---|---|
| Function Block | `FB_` | `FB_Conveyor` |
| Function | `F_` | `F_Clamp` |
| 構造体（STRUCT） | `ST_` | `ST_Config` |
| 列挙型（ENUM） | `EN_` | `EN_SystemState` |
| Interface | `I_` | `I_Axis` |
| Program | `PRG_`（`MAIN` は例外） | `PRG_Conveyor` |
| 共用体（UNION） | `U_` | `U_Data` |
| エイリアス（ALIAS） | `T_` | `T_Position` |
| グローバル変数リスト | `GVL_` | `GVL_IO` |
| Method / Property | 接頭辞なし | `Start()`, `Speed` |

### 変数の型プレフィックス

| 型 | プレフィックス | 例 |
|---|---|---|
| BOOL | `b` | `bReady` |
| 整数型全般（BYTE, WORD, DWORD, INT, DINT, UDINT など） | `n` | `nCount` |
| REAL / LREAL | `f` | `fSpeed` |
| STRING / WSTRING | `s` / `ws` | `sName` |
| TIME / LTIME | `t` | `tDelay` |
| DATE / DATE_AND_TIME / TIME_OF_DAY | `d` / `dt` / `tod` | `dtStart` |
| ARRAY | `a` | `aValues` |
| STRUCT インスタンス | `st` | `stRecipe` |
| ENUM インスタンス | `e` | `eState` |
| FB インスタンス | `fb` | `fbMotor` |
| POINTER / REFERENCE | `p` / `ref` | `pData`, `refAxis` |
| Interface インスタンス | `ip` | `ipAxis` |

### スコープ別のルール

| 宣言区分 | ルール | 例 |
|---|---|---|
| VAR_INPUT | `i_` ＋ 型プレフィックス ＋ 名前 | `i_bStart` |
| VAR_OUTPUT | `o_` ＋ 型プレフィックス ＋ 名前 | `o_bRunning` |
| VAR_IN_OUT | スコープ表示なし、型プレフィックスあり | `stData` |
| VAR_GLOBAL | `g_` ＋ 名前（形式は `.claude/rules/AI_COD_Generation_Rule.md` の「グローバル変数利用」を参照） | `g_System_to_Error_bErrorRequest` |
| VAR など（上記以外） | 型プレフィックスあり | `nCount` |
| VAR CONSTANT | 大文字 ＋ `_` 区切り | `MAX_SPEED` |

## コード体裁

### 空白

- 代入演算子 `:=` の前後には半角空白を 1 つ入れる。
- 行末コメントは、`;` の後に半角空白を 1 つ空けてから `//` を書く。
- 比較演算子（`=`, `<>`, `<`, `>` など）や算術演算子の前後も同様に半角空白を 1 つ入れる。

```st
a := b; //コメント
```

### 論理演算の改行

- 複数の条件を `AND` でつなぐ場合は、`AND` の位置で改行し、TAB でインデントを揃える。
- `OR` でつなぐ場合も同様に扱う。

```st
IF bA
	AND bB
	AND bC THEN
	bResult := TRUE;
END_IF
```

### 処理の区切り

- 処理の内容が変わる箇所では、以下の形式のコメントで区切り、処理内容を明記する。

```st
//*************************************
//処理内容
//*************************************
```

## コーディング規約

- マジックナンバーを使わず、VAR CONSTANT で名前を付ける。
- FB 内部からグローバル変数を直接参照せず、入出力（i_ / o_ / VAR_IN_OUT）経由で受け渡す。
- 1 サイクル内でループが長時間回る処理（大きな WHILE / FOR）は避ける。

## 作業後の報告 

自動テストがなく、Claude はビルド・実機確認ができないため、作業後は以下を報告する。

- 変更・追加したファイルの一覧（`*.plcproj` を変更した場合はその旨も明記）
- 新規に生成した GUID がある場合はその対象
- TwinCAT XAE でのビルド時に確認してほしい点
- 行った修正によって問題が起こる場合の原因と修正案
