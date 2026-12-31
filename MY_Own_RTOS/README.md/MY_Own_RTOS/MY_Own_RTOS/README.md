<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=gradient&amp;customColorList=20,18,6&amp;height=180&amp;section=header&amp;text=MY_Own_RTOS&amp;fontSize=44&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=38&amp;desc=The%20kernel%20as%20it%20was%20built%20in%20the%20course%2C%20V0%20then%20V1&amp;descSize=18&amp;descAlignY=62" width="100%" alt="MY_Own_RTOS"/>

![C](https://img.shields.io/badge/C-bare%20metal-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![ARM](https://img.shields.io/badge/ARM-Cortex--M3-0091BD?style=for-the-badge&logo=arm&logoColor=white)
![RTOS](https://img.shields.io/badge/preemptive-scheduler-0E7490?style=for-the-badge)

</div>

## What this is

The RTOS kernel written during the embedded master's course, kept in both versions so the evolution is visible: `Final_RTOS_V0` and `Final_RTOS_V1`.

| Piece | File |
|---|---|
| Scheduler: priority, preemption, round robin | `STM32/MY_RTOS/scheduler.c` |
| Cortex-M port, PendSV context switch | `STM32/MY_RTOS/CortexMx_OS_Porting.c` |
| FIFO queue | `STM32/MY_RTOS/My_RTOS_FIFO.c` |
| MCAL the kernel runs on | `STM32/MCAL/` (GPIO, EXTI, device and CMSIS headers) |
| Tasks | `STM32/APP/App.c`, `STM32/Src/main.c` |

## V0 and V1

Both versions contain the same four kernel units. Read V0 first, then diff V1 against it: that diff is the record of what the second pass fixed, and it is more honest than any changelog written after the fact.

## How it runs

- Target: STM32F103 (Cortex-M3). Open `STM32/` in an Eclipse-based IDE, or build with the project's makefile if present.
- No hardware needed for the basics: a Proteus simulation of the same project sits beside the source in the course tree.
- The kernel is cooperative about interrupts only where it says so: critical sections are the short disable/restore pairs in the scheduler.

> [!NOTE]
> This is the course version. The documented version with the public API, five example firmwares and its own repository is [Custom-RTOS](https://github.com/Mahmoud976/Custom-RTOS).

<br/>

<div align="center"><sub>Part of the <a href="../../README.md">Master_Embedded_Systems</a> archive.</sub></div>
