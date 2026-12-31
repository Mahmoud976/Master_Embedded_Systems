<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=gradient&amp;customColorList=20,14,4&amp;height=180&amp;section=header&amp;text=bxCAN%20on%20STM32&amp;fontSize=44&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=38&amp;desc=Two%20nodes%2C%20one%20bus%2C%20two%20ways%20to%20service%20a%20mailbox&amp;descSize=18&amp;descAlignY=62" width="100%" alt="bxCAN on STM32"/>

![STM32](https://img.shields.io/badge/STM32F103-Cortex--M3-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![CAN](https://img.shields.io/badge/bxCAN-Classic%20CAN-0091BD?style=for-the-badge)
![HAL](https://img.shields.io/badge/STM32%20HAL-CubeMX%20generated-0F766E?style=for-the-badge)
![CANoe](https://img.shields.io/badge/CANoe-bus%20captures-1B6E3C?style=for-the-badge)

</div>

## What this is

Two STM32F103 boards exchanging frames over classic CAN, with the same protocol implemented twice so the two service models can be compared directly: one firmware receives in an interrupt, the other polls the mailbox. A CANoe capture folder records what actually appeared on the bus.

| Folder | Nodes | Design |
|---|---|---|
| `bxCAN_IRQ/` | `Node_1_Highet_Priority`, `Node_2_lowest_priority` | Interrupt-driven receive; the two nodes differ in CAN priority |
| `bxCAN_Polling/` | Single project | Polling receive of the same frames |
| `CANoe/` | Two screenshots | The frames as the analyser saw them |

## What to read first

1. `bxCAN_IRQ/Node_1_Highet_Priority/Core/Src/main.c`: filter configuration, start, interrupt enable, and the receive callback that handles the frame.
2. The same file in `Node_2_lowest_priority`, diffed against node 1: the priority and identifier handling are what change.
3. `bxCAN_Polling/Core/Src/main.c`: the same exchange with `HAL_CAN_GetRxMessage` in the main loop instead of an ISR.

## How it runs

- Toolchain: STM32CubeIDE or any Eclipse CDT with the STM32 HAL, plus ST-Link for flashing.
- Both boards need a CAN transceiver wired to the same bus, terminated at 120 Ω on each end.
- Bit timing is configured in `MX_CAN_Init`; both nodes must agree on it or nothing is received.
- `CANoe/` holds the analyser screenshots, not a project file.

> [!NOTE]
> This is coursework: the firmware demonstrates filter setup, interrupt versus polling receive, and priority on a real bus. It is not a CAN stack with diagnostics, error handling policy or a defined application protocol.

<br/>

<div align="center"><sub>Part of the <a href="../../README.md">Master_Embedded_Systems</a> archive.</sub></div>
