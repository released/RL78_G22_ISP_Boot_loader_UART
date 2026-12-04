# RL78_G22_ISP_Boot_loader_UART

[繁體中文](README.zh-TW.md) | [English](README.md)

UART ISP Boot for R7F102GGE2DFB. This device Boot supports only this update interface/protocol.

[G22 configuration and board results](https://released.github.io/slide_boot_loader_for_RL78/uart-device.html#upgrade-g22-uart).
## Board and interface

| Item | Configuration |
| --- | --- |
| Clock | HOCO / CPU 32 MHz |
| Update link | UART1 TX / RX P00 / P01, 115200 8-N-1 |
| Diagnostic Log | UART0 TX / RX P12 / P11, 115200 8-N-1 |
| Update interrupt | UART1 RX vector 0x26 |
| Timer vector | 0x2E |
| Flash implementation | RFD Type01; startup copies the Flash driver to RAM |

Vector values are physical byte addresses, not channel numbers. UART0 carries text only. Cross UART TX/RX. Share ground and verify logic levels.

## Image and interrupt ownership

Boot is 0x0000..0x1FFF (8 KiB), with at least 512 bytes spare. App vectors are 0x2000..0x20FF, metadata is 0x2100..0x21FF (256 bytes), and App code starts at 0x2200.
Maximum complete App BIN is 54 KiB. Code Flash erase blocks are 2 KiB. The final block at 0x0F800..0x0FFFF is protected. Size includes vectors, metadata, padding and the four-byte CRC32.
Boot owns physical vectors: AA selects Boot handlers; 55 forwards through the App table. Normal handlers use RETI; BRK retains RETB.

## Configuration and application editing

- `image_metadata_config.h`: neutral MCU/Flash/format/Boot identity.
- `isp_transport_config.h`: selected ISP bus/protocol settings; metadata readers use the same values.
- `boot_app_handoff.h`: reserved RAM and AA/55 owner.
- `hal/isp/`: ISP protocol and transport. Device adapters are under `hal/device/` and `hal/flash/`.
- `image_metadata.c/.h`, `image_metadata_profile.c`: independent parser and expected profile.

App release/IRQ edits belong to the paired [App project](https://github.com/released/RL78_G22_ISP_Boot_loader_UART_app).

## Smart Configurator

- Open this project's same-name `.scfg` from the CS+ Smart Configurator node.
- After editing, use **Generate Code**, then **Rebuild** in CS+.
- The command-line build below is optional.
- Framed UART updates use UART1. UART0 carries diagnostic text only.

Pre-build checks the MCU, pins, clocks, serial contract and actual generated
registers, then creates this project's `sc_peripheral_config.generated.h` for
runtime initialization. This header is an output, not an authoring input.
Update-link changes also need the paired Boot's `isp_transport_config.h` and
matching Boot/App/Transfer SC settings.

The existing runtime retains ISR, queue, mailbox, protocol and vector handling.
Configuration steps and the seven-bit I2C / SVA conversion are in the
[SC workflow](https://released.github.io/slide_boot_loader_for_RL78/serial-device.html#serial-scfg-workflow).

## Build and files

Open this project's `.mtpj` in CS+ with CC-RL and select **Build / Rebuild**. Existing project build hooks run automatically.

<details><summary>Optional command-line build</summary>

Run in this project root using installed CS+/CC-RL and Windows PowerShell:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

</details>

Use `-Compiler <CubeSuite+.exe>` for a different installed CS+ path. Firmware authoring/build requires no Python or JSON editor. Generated INC/identity files are outputs, not inputs. App/Transfer wrappers build only themselves.

| File under DefaultBuild | Use |
| --- | --- |
| `boot0000_1FFF.hex` | Programmer installation of only the 8-KiB Boot region |

The full project HEX/MOT/ABS may contain IDE/device-file regions; it is not the Boot-only installation file.

## Tool operation and protocol

App/Transfer can advertise optional command0x25 UART diagnostics. Device RX
errors/drops,TX timeouts and queue snapshots are separate from bridge counters.
See [diagnostic fields](https://released.github.io/slide_boot_loader_for_RL78/serial-device.html#serial-uart-diagnostics).

Install Boot with a programmer, then select **UART / Xmodem > UART ISP** in the Tool. Load the paired App update BIN and **Discover Target**. If App is running, use **Enter Boot**, then **Start Device Update** before the 30-second valid-App inactivity window expires. Discovery of Boot can proceed directly to update.

Framed ISP requests stage metadata and check START before ordered 64-byte writes. END checks complete length, stored trailer, full CRC32, metadata and App vectors before reset.

Only a valid installed App supplies the version floor. Enabled policy permits same/newer versions. The explicit force operation skips version ordering for one transaction only; identity, layout, minimum Boot, metadata, vector and CRC checks remain active.

See [PROTOCOL.md](PROTOCOL.md) for byte layouts and transport behavior.
[Tool operation and wiring](https://released.github.io/slide_simple_renesas_isp_tool/uart.html) provides the common operation flow and report links.
Offline build/model results do not establish electrical, physical IRQ/Flash, dynamic-stack, restart or power-interruption acceptance.

## User code entry

`custom_func.c` provides `hardware_init()` for initialization and `loop()` for
foreground service. Add application initialization and foreground work through
these callbacks, retaining the existing communication service calls.
The selected main/startup adapter owns entry and handoff. Generated peripheral
files remain under `src/`; retain the project's MTPJ source selection when using
Code Generator or Smart Configurator, then rebuild to validate the image and vectors.

## Project layout and standalone build

This project includes its own source files, configuration headers and build tools.
A sibling Boot, App or Transfer checkout is not required to compile it.
Keep the project directory name aligned with its `.mtpj` filename; remove a ZIP download suffix when necessary.
Build with CS+ Rebuild, or run the local PowerShell entry:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

| Location | Responsibility |
| --- | --- |
| `custom_func.c` | Project initialization in `hardware_init()` and recurring work in `loop()`; runtime orchestration stays here |
| `hal/can` | CAN service, controller driver and CAN adapter, when used by this project |
| `hal/device` | Device, clock, peripheral and CPU handoff APIs |
| `hal/image` | Metadata parser/profile, image validation and software CRC |
| `hal/flash` | Flash access/geometry APIs, when required by the selected image |
| `hal/isp` | Update/Transfer protocol and transport processing APIs |
| Root configuration headers | Local MCU/Flash, handoff and communication contract |
| `tools` and root PowerShell helpers | Local metadata/IRQ generation and linked-image checks |
| `src` | Code Generator or Smart Configurator peripheral sources |

Only the sources registered in this project's CS+ configuration are linked.
Generated main/vector implementations must not become a second active entry.
Retain the `custom_func.c` callbacks and the selected startup adapter after code generation.

- Boot and App each carry local contracts. Keep MCU, Flash layout, image format, IRQ ABI, handoff and communication settings compatible when installing a pair.
- Edit App releases in `app_image_config.h` and `app_irq_handlers.h` in the App project. Rebuild the selected App to regenerate metadata, vectors, update BIN and timing BINs.
- An App-only build does not require Boot sources and does not rewrite Boot. Optional combined-image packaging may read validated Boot artifacts when available.

## Third-party components

Renesas Flash Driver RL78 Type 01 and generated Renesas components retain their original notices. See the [Renesas G22 support notice](https://www.renesas.com/en/document/tnn/notification-added-rl78g22-group-renesas-flash-driver-rl78-type-01-and-eeprom-emulation-software).

## Role and startup flow

- Role: Boot.
- [G22 / UART Boot/App flow and platform differences](https://released.github.io/slide_boot_loader_for_RL78/architecture.html#boot-flow-g22-uart).
- Transfer uses its own programmer HEX and has no Flash-update path.
- Boot and App must retain matching image and IRQ contracts.
