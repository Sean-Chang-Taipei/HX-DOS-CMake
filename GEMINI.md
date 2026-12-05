# HX-DOS 專案建置與重構鐵則

以下規則適用於本專案所有建置腳本與重構作業，必須嚴格遵守：

## 1. Out-of-Source Build 絕對隔離原則
- `Src/` 與 `SrcEmu/` 為純淨原始碼區，**嚴禁在任何原始碼目錄下產生 `.obj`、`.lst`、`.dll`、`.lib`、`.map`、`.bak` 或 `.err` 等任何建置產物**。
- 所有中間物件檔（`.obj`）必須落在 `${CMAKE_CURRENT_BINARY_DIR}`（即 `build/...` 對應子目錄）內。
- 所有最終二進位產物必須統一輸出至：
  - 可執行檔與 DLL：`build/build_out/bin/`（`${CMAKE_RUNTIME_OUTPUT_DIRECTORY}`）
  - 靜態庫與 Import Lib：`build/build_out/lib/`（`${CMAKE_ARCHIVE_OUTPUT_DIRECTORY}`）

## 2. 工具鏈執行工作目錄（`WORKING_DIRECTORY`）規範
- 呼叫 `uasm64`、`clang`、`mkimp.exe`、`PATCHPE.exe`（以及 `windres` 等建置工具）時，`WORKING_DIRECTORY` 一律設為 `${CMAKE_CURRENT_BINARY_DIR}` 或 `${CMAKE_ARCHIVE_OUTPUT_DIRECTORY}`，禁止設在 `${CMAKE_CURRENT_SOURCE_DIR}`，防止工具在原始碼資料夾留下殘留檔（如 `mkimp` 預設輸出在當前工作目錄的 `.lib`）。

## 3. 既有工具鏈鐵則
1. **禁止硬編碼工具鏈路徑與 `find_program`**
   - 禁止在任何子目錄的 `CMakeLists.txt` 中硬編碼工具鏈路徑或使用 `find_program`。
   - 所有子目錄一律繼承最外層 `CMakeLists.txt` 注入的工具鏈變數（如 `UASM64`、`UASM_COMPILER`、`JWLINK`、`JWLINK_COMPILER`、`GENDEF`、`DLLTOOL`、`WINDRES`、`CMAKE_C_COMPILER`、`CLANG_COMPILER` 等）。
2. **UASM64 組譯規範**
   - 呼叫 `UASM64` 進行組譯時，必須包含 `-nomlib` 參數，以防止內建巨集與 `macros.inc` 發生衝突。
   - 禁止使用 `|| true`（或任何類似方式）掩蓋組譯錯誤。
3. **Clang 鏈結系統 DLL 規範**
   - 使用 Clang 鏈結系統 DLL（如 `dkrnl32.dll`）時，必須加上 `-nostdlib` 參數以封鎖系統自帶的 `libkernel32.a`，避免符號重複定義。
