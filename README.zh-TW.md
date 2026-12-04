# RL78_G22_ISP_Boot_loader_UART

[繁體中文](README.zh-TW.md) | [English](README.md)

R7F102GGE2DFB 的 UART ISP Boot。此 Device Boot 僅接受所選的更新介面與協定。

[G22 設定與實板結果](https://released.github.io/slide_boot_loader_for_RL78/uart-device.html#upgrade-g22-uart)。

## 板級與介面

| 項目 | 設定 |
| --- | --- |
| Clock | HOCO／CPU 32 MHz |
| 更新介面 | UART1 TX／RX P00／P01，115200 8-N-1 |
| 診斷 Log | UART0 TX／RX P12／P11，115200 8-N-1 |
| 更新 interrupt | UART1 RX vector 0x26 |
| Timer vector | 0x2E |
| Flash 實作 | RFD Type01，startup 將 Flash driver 複製至 RAM |

Vector 值為實體 byte 位址，不是 channel 編號。UART0 只傳送文字，UART TX／RX 交叉連接。須共地並確認邏輯電位。

## 映像與中斷所有權

- Boot 為 0x0000..0x1FFF（8 KiB），至少保留 512 bytes spare。
- App vectors 為 0x2000..0x20FF，metadata 為 0x2100..0x21FF（256 bytes），App code 從 0x2200 開始。
- 完整 App BIN 上限為 54 KiB，包含 vectors、metadata、padding 與四-byte CRC32。
- Code Flash erase block 為 2 KiB，最後 0x0F800..0x0FFFF 的 block 受保護。
- Boot 擁有 physical vectors：AA 選 Boot handlers，55 經 App table 轉送。一般 handler 使用 RETI，BRK 保留 RETB。

## 設定與應用程式編輯

- `image_metadata_config.h`：中立的 MCU／Flash／format／Boot identity。
- `isp_transport_config.h`：選用的 ISP bus／protocol 設定，metadata reader 使用相同值。
- `boot_app_handoff.h`：保留 RAM 與 AA／55 owner。
- `hal/isp/`：ISP protocol 與 transport，Device adapters 位於 `hal/device/` 與 `hal/flash/`。
- `image_metadata.c/.h`、`image_metadata_profile.c`：獨立 parser 與 expected profile。

App release／IRQ 修改由配對的 [App 工程](https://github.com/released/RL78_G22_ISP_Boot_loader_UART_app)負責。

## Smart Configurator

- 從 CS+ Smart Configurator 節點開啟此工程的同名 `.scfg`。
- 修改後執行 **Generate Code**，再於 CS+ 執行 **Rebuild**。
- 下列命令列建置為選用入口。
- Framed UART 更新使用 UART1。UART0 僅傳送診斷 Log。

- Pre-build 檢查 MCU、腳位、時脈、serial contract 與實際產生的暫存器值。
- 檢查後產生此專案的 `sc_peripheral_config.generated.h`，供 runtime 初始化。此 header 是輸出，不是手動編輯的輸入。
- 更新連線設定變更時，配對 Boot 的 `isp_transport_config.h` 以及 Boot／App／Transfer 的 SC 設定也須相容。

既有 runtime 保留 ISR、queue、mailbox、protocol 與 vector handling。設定步驟及 seven-bit I2C／SVA 換算見 [SC 流程](https://released.github.io/slide_boot_loader_for_RL78/serial-device.html#serial-scfg-workflow)。

## 建置與檔案

以 CS+ 與 CC-RL 開啟此工程的 `.mtpj`，執行 **Build / Rebuild**。既有工程建置 hooks 會自動執行。

<details><summary>選用命令列建置</summary>

可直接使用已安裝的 CS+／CC-RL 建置。以下為在工程根目錄透過 Windows PowerShell 執行的替代入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

</details>

- 不同 CS+ 安裝路徑可使用 `-Compiler <CubeSuite+.exe>`。韌體編寫與建置不需要 Python 或 JSON editor。
- 產生的 INC／identity 檔案為輸出，不作為設定輸入。App／Transfer wrapper 只建置各自工程。

| DefaultBuild 內的檔案 | 用途 |
| --- | --- |
| `boot0000_1FFF.hex` | 以燒錄器僅安裝 8-KiB Boot 區域 |

完整 project HEX／MOT／ABS 可能包含 IDE／device-file 區域，不能當作 Boot-only 安裝檔。

## Tool 操作與協定

- App／Transfer 可透過選用的 command 0x25 提供 UART 診斷。
- Device RX errors／drops、TX timeouts 與 queue snapshot，和 Bridge counter 分開計算。
- 欄位說明見 [diagnostic fields](https://released.github.io/slide_boot_loader_for_RL78/serial-device.html#serial-uart-diagnostics)。

1. 以燒錄器安裝 Boot，在 Tool 選擇 **UART / Xmodem > UART ISP**。
2. 載入配對 App 的更新 BIN，執行 **Discover Target**。
3. 目前為 App 時先執行 **Enter Boot**，再於有效 App 的 30-second 閒置期限內執行 **Start Device Update**。若已發現 Boot，可直接開始更新。

- Framed ISP request 先暫存 metadata，在依序寫入 64-byte 資料前檢查 START。
- END 在 reset 前檢查完整長度、儲存的 trailer、完整 CRC32、metadata 與 App vectors。

- 只有有效的已安裝 App 會提供版本下限。政策啟用時，允許相同或較新的版本。
- 明確的 force 操作僅針對單次 transaction 略過版本排序。Identity、layout、最低 Boot 版本、metadata、vector 與 CRC 檢查仍然有效。

[PROTOCOL.md](PROTOCOL.md) 說明 byte layout 與 transport 行為。[Tool 操作與接線](https://released.github.io/slide_simple_renesas_isp_tool/uart.html) 提供共用流程與報告入口。

離線建置與 model 結果，不能代表電氣、實體 IRQ／Flash、動態 stack、restart 或斷電情境已通過實板驗證。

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

## 第三方元件

Renesas Flash Driver RL78 Type 01 與產生的 Renesas 元件保留原始聲明。見 [Renesas G22 支援聲明](https://www.renesas.com/en/document/tnn/notification-added-rl78g22-group-renesas-flash-driver-rl78-type-01-and-eeprom-emulation-software)。

## 角色與啟動流程

- 角色：Boot。
- [G22／UART Boot／App 流程與平台差異](https://released.github.io/slide_boot_loader_for_RL78/architecture.html#boot-flow-g22-uart)。
- Transfer 使用自己的 programmer HEX，不進入 Flash 更新路徑。
- Boot 與 App 維持配對的映像及 IRQ 契約。
