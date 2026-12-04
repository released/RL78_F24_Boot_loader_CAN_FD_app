# RL78／F24 MCU CAN FD Device App

[繁體中文](README.zh-TW.md) | [English](README.md)

搭配相容 `RL78_F24_Boot_loader_CAN_FD` Boot 的 App 韌體。App 自帶 board／CAN／clock／metadata sources 與 SC output。

## 執行行為

- Nominal 500K、data 2M、BRS，standard request 0x700、response 0x701。App INFO 在初始化後回報 live identity 與 APP_READY。
- CAN 接收路徑為 RXMB0 interrupt → 八-entry RAM queue → main loop。`app_irq_handlers.h` 將 0x4C 對應至 global、no-vect `Device_CanRxIsr`，physical vectors 仍由 Boot 擁有。Driver ISR generation 關閉，避免重複 physical vectors。
- UART 識別 receiver，並在週期 runtime counter 旁回報非零 sticky RX faults／discard counts。ENTER 先 ACK，再 reset 進入 Boot。
- 診斷 UART115200 列印 Boot handoff／update provenance，每秒輸出 `log(timer)-V1: <counter>`。觀察 tag 在 `app_runtime_log.h` 修改，映像 release identity 仍在 `app_image_config.h`。

## 編輯與建置

- `app_image_config.h` 設定 release identity／version policy，`app_irq_handlers.h` 設定 App 本地 ISR mappings。
- 使用 global、no-vect interrupt handlers，Boot／App 為分別 linked 的映像。
- 產生的 `ftable.inc`、`app_identity.h`、`app_irq_table.inc` 與 ASM 不是手動設定輸入，工程契約位於本地 configuration headers。

App 使用自己的 source tree 與 PowerShell 建置工具。

從此 App 目錄執行選用的命令列入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

- CS+ CC-RL 建置使用既有 Windows PowerShell 5.1／.NET hooks。Pre-build 產生 metadata／vectors，post-build 驗證實際 linked bytes 並輸出 packaged image／report。
- App code 從 0x2200 開始，table 位於 0x2000，metadata 為 0x2100..0x21FF。容量為 0x3DC00，最後 1 KiB 保留。

## 產物與操作

| 產物 | 用途 |
| --- | --- |
| `DefaultBuild/RL78_F24_Boot_loader_CAN_FD_app_update.bin` | Tool CAN FD App 更新 |
| `DefaultBuild/flash_app_variable_CRC.hex` | 燒錄器安裝 App |
| `DefaultBuild/flash2000_3FBFF.hex` | 固定範圍 App 燒錄映像 |
| `boot_app.hex`／`boot_app.bin` | 合併燒錄映像，raw BIN 從 0 開始 |
| `DefaultBuild/app_build_report.html` | 瀏覽器可讀的實際 build summary |

- 先以燒錄器安裝 Boot。Tool 使用已驗證且具有 FD burst capability bit13 的 host，選 CAN FD／500K／2M、Discover，必要時 Enter Boot，再使用 update BIN。
- App／Boot metadata 要求 FD mode，Classical update images 會被拒絕。見 [CAN FD 操作](https://released.github.io/slide_simple_renesas_isp_tool/#can-fd-update)與 [metadata／vector 編輯](https://released.github.io/slide_boot_loader_for_RL78/#device-metadata-vector-workshop)。
- Clean-build／model 結果不代表實體 FD update acceptance。一般 500K／2M／BRS 的 App → ENTER → update → APP_READY 已實板驗證，含 UART counter 及該次更新 Host error counters 無增加。
- 持續壓力及 power／fault recovery 須另有證據。接收設定、queue limits 與 Flash／IRQ ownership 見 [FD 工程指南](https://released.github.io/slide_boot_loader_for_RL78/#can-fd-device-rx)。

## App 計時測試映像

- 成功建置 App 後，`test_bins/auto/` 會產生以 FF 填充的測試 BIN。`test_bins/auto/index.html` 依實際 size、CRC 與 hash 列出可選映像。
- 測試集包含支援的 Flash-budget tiers 與宣告的 App capacity。小於可執行映像或大於實體 Flash 的 tier 會略過。
- `DefaultBuild/*_update.bin`、code、IRQ tables 與 release 設定保持不變。僅更新測試映像的長度、FF padding 與最後 CRC。
- 自動重建僅更新這組受管理的檔案，遇到已變更或未知的檔案時停止取代。手動 `generate_test_bins.bat` 另建一批。
- 量測時使用相符的 ISP workflow，保留 JSON／HTML operation report。

詳見 [測試映像指南](https://released.github.io/slide_boot_loader_for_RL78/#device-test-images)。

## 工程入口

- `custom_func.c` 提供 `hardware_init()` 初始化與 `loop()` 前景服務。應用程式的初始化與前景工作放在這些 callback，保留既有通訊 service 呼叫。
- 所選的 main／startup adapter 管理入口與交接。
- 產生的周邊原始檔留在 `src/`。使用 Code Generator 或 Smart Configurator 後，保留 MTPJ 的來源檔選擇，再重建檢查映像與向量。

## 專案配置與獨立建置

此專案包含自己的來源碼、設定 header 與建置工具，不需要相鄰的 Boot、App 或 Transfer checkout 才能編譯。資料夾名稱須與 `.mtpj` 檔名相符，必要時移除 ZIP 下載附加的尾碼。可在 CS+ 執行 Rebuild，或使用以下本地 PowerShell 入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

| 位置 | 責任 |
| --- | --- |
| `custom_func.c` | `hardware_init()` 初始化、`loop()` 週期工作與 runtime orchestration |
| `hal/can` | 此專案使用的 CAN service、controller driver 與 adapter |
| `hal/device` | Device、clock、peripheral 與 CPU handoff APIs |
| `hal/image` | Metadata parser／profile、映像驗證與軟體 CRC |
| `hal/flash` | 所選映像需要的 Flash 存取與 geometry APIs |
| `hal/isp` | Update／Transfer protocol 與 transport APIs |
| 根目錄設定 header | 本地 MCU／Flash、handoff 與通訊契約 |
| `tools` 與根目錄 PowerShell helpers | 本地 metadata／IRQ 產生與已連結映像檢查 |
| `src` | Code Generator 或 Smart Configurator 周邊原始碼 |

- 只有目前 CS+ 專案設定註冊的原始檔會參與連結。
- 產生的 main／vector 實作不得成為第二個有效入口。
- 程式碼產生後，保留 `custom_func.c` callbacks 與所選 startup adapter。

- Boot 與 App 各自持有本地契約。安裝配對映像時，MCU、Flash layout、image format、IRQ ABI、handoff 與通訊設定須相容。
- App release 在 App 專案的 `app_image_config.h` 與 `app_irq_handlers.h` 編輯。重建所選 App 後，重新產生 metadata、vectors、update BIN 與 timing BINs。
- App-only 建置不需要 Boot sources，也不改寫 Boot。選用的合併映像封裝可在 validated Boot artifacts 存在時讀取它們。

## UART0 本機 reset

- 診斷 UART0 使用 115200、8-N-1。Terminal TX 接 Device UART0 RX，兩端共地。
- 傳送 `z` 或 `Z`，由前景迴圈要求一般 MCU reset。
- App 重啟沿用既有 Boot／App 驗證流程。Tool Enter Boot 仍為獨立的更新模式操作。

## 角色與啟動流程

- 角色：App。
- [F24／CAN FD Boot／App 流程與平台差異](https://released.github.io/slide_boot_loader_for_RL78/architecture.html#boot-flow-f24-can-fd)。
- Transfer 使用自己的 programmer HEX，不進入 Flash 更新路徑。
- Boot 與 App 維持配對的映像及 IRQ 契約。
