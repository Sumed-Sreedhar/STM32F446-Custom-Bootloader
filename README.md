# STM32F446RE Custom Bootloader

A custom Flash-partitioned bootloader and application architecture for the **STM32F446RE** microcontroller.

## Flash Memory Layout

| Region | Start Address | Notes |
| --- | ---: | --- |
| Bootloader | `0x08000000` | Runs on reset; validates and jumps to the application |
| Application Header | `0x08008000` | Dedicated 16 KB metadata region (`AppHeader`) |
| Application | `0x0800C000` | Linked to start after the header region |

```mermaid
flowchart LR
    B["Bootloader\n0x08000000"] --> H["App Header (16 KB)\n0x08008000"] --> A["Application\n0x0800C000"]
```

## Boot Handoff Flow

```mermaid
flowchart TD
    R["Reset → Bootloader"] --> V{"Magic number valid &\nReset Handler in Flash?"}
    V -- No --> F["Enter failure state"]
    V -- Yes --> C["Disable IRQs, stop SysTick,\nset MSP, relocate VTOR"]
    C --> J["Jump to Application Reset Handler"]
```

## Features

- Separate `bootloader/` and `application/` STM32CubeIDE projects
- Custom Flash partitioning with a dedicated 16 KB `AppHeader` region at `0x08008000`
- Magic-number and Reset Handler Flash-range validation before jump
- Clean handoff: interrupt disable, SysTick cleanup, MSP initialization, and VTOR relocation

## Application Header

```c
typedef struct
{
    uint32_t magic;
    uint32_t app_size;
    uint32_t version;
    uint32_t crc;
} AppHeader;
```

## Repository Structure

```text
├── bootloader/     # STM32CubeIDE project (F446_Bootloader.ioc, STM32F446RETX_FLASH.ld)
└── application/    # STM32CubeIDE project (F446_Application.ioc, linked at 0x0800C000)
```

## Build and Flash (STM32CubeIDE)

### Prerequisites

- **STM32CubeIDE**
- **STM32 Nucleo-F446RE** with onboard ST-LINK/V2-1

### Steps

1. Clone this repository:
   ```bash
   git clone https://github.com/adarshaudupa/STM32F446-Custom-Bootloader.git
   ```
2. Open **STM32CubeIDE** → **File** → **Import...** → **General** → **Existing Projects into Workspace**.
3. Import **both** `bootloader/` and `application/` as separate projects.
4. Build and flash `bootloader/` first (`Ctrl+B`, then `Run` / `Debug`).
5. Build and flash `application/` (verify its linker script places the vector table at `0x0800C000` and header at `0x08008000`).
6. Reset the board; the bootloader validates the header and hands off execution to the application.

## License

No license file is currently set in the upstream repository (`Sumed-Sreedhar/STM32F446-Custom-Bootloader`). Add a license with upstream agreement before redistributing.
