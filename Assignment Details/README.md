<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=gradient&amp;customColorList=20,6,12&amp;height=180&amp;section=header&amp;text=Assignment%20Details&amp;fontSize=44&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=38&amp;desc=Nine%20course%20units%2C%20lesson%20by%20lesson&amp;descSize=18&amp;descAlignY=62" width="100%" alt="Assignment Details"/>

![C](https://img.shields.io/badge/C-bare%20metal-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![AVR](https://img.shields.io/badge/ATmega32-8--bit-A71D22?style=for-the-badge&logo=microchip&logoColor=white)
![STM32](https://img.shields.io/badge/STM32F103-Cortex--M3-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![Proteus](https://img.shields.io/badge/Proteus-simulation-1B6E3C?style=for-the-badge)

</div>

## What this is

The weekly labs of the embedded systems master's, kept unit by unit in the order they were delivered. Each lesson is its own project with its own startup code, and many carry a Proteus simulation beside the source.

| Unit | Focus | Where to look |
|---|---|---|
| 2 | Toolchain and first project | Project scaffolding |
| 3 | C libraries, CAN basics, UART, startup | `create library/`, `Lesson2/uart.c`, `Lesson3/lab_startup.c` |
| 4 | Data structures, then a collision-avoidance system | `Lesson_1/Data_Structure/` (FIFO, LIFO, linked list, string), `Lesson_2/collision avoidance system/` (ultrasonic, motor) |
| 6 | Interrupts and startup on ARM | `Lesson3/lab1`, `Lesson3/lab2`, `Lesson4/Assignment/Interrupt` |
| 7 | Linker script, memory map, first full project | `Lesson_1/linker_script.ld`, `Lesson_1/Map_file.map`, `Lesson_2&3/Full_Project_1`, `Lesson_4/Full_Project_1` |
| 8 | UART, SPI and I2C | `UART_Task/`, `SPI_Task/`, `I2C_Task/` (master and slave builds) |
| 9 | Timers and watchdog on the ATmega32 | `Timer_ATMEGA32/Timer/`, `Timer_ATMEGA32/WDT/` |
| 14 | ARM lessons: EXTI, GPIO, application layer | `Lesson_1&2&3/ARM/`, `Lesson_4/ARM/`, `Lesson_5/ARM/`, `Lesson_7/ARM/` |
| 15 | RTOS, first and final builds | `RTOS_1/`, `Final_RTOS/` |

## How to open a lesson

| File type present | Tool |
|---|---|
| `.cproject`, `.project` | Eclipse-based IDE (STM32CubeIDE or Eclipse CDT); import as an existing project |
| `.pdsprj` | Proteus, schematic already wired |
| `Makefile`, `linker_script.ld` | `make` with an ARM toolchain (Unit 7 builds this way) |
| `.uvprojx` | Keil MDK, for some AVR units |

## Honest notes

- **This is raw coursework.** Folder names follow the course (`Unit7`, `Lesson_2&3`) and some folders include IDE backup directories and committed build output (`Debug/`, `.elf`, `.o`, `.map`).
- **No tests and no CI.** Verification was on hardware or in Proteus.
- **The RTOS units here are the course builds.** The documented kernel is [Custom-RTOS](https://github.com/Mahmoud976/Custom-RTOS).

<br/>

<div align="center"><sub>Part of the <a href="../../README.md">Master_Embedded_Systems</a> archive.</sub></div>
