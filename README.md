<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=gradient&amp;customColorList=20,14,4&amp;height=210&amp;section=header&amp;text=Master%20Embedded%20Systems&amp;fontSize=44&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=36&amp;desc=Two%20terms%20of%20bare-metal%20firmware%2C%20CAN%20bus%20nodes%20and%20a%20hand-written%20RTOS&amp;descSize=19&amp;descAlignY=60" width="100%" alt="Master Embedded Systems"/>

<a href="https://github.com/Mahmoud976/Master_Embedded_Systems">
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=600&amp;size=22&amp;pause=1100&amp;color=B45309&amp;center=true&amp;vCenter=true&amp;width=920&amp;height=40&amp;lines=Register-level+MCAL+and+ECUAL+drivers+from+scratch;bxCAN+on+two+STM32+nodes%2C+interrupt+and+polling;A+preemptive+kernel+with+PendSV+context+switching;Assignments%2C+projects+and+datasheets+in+one+place" alt="Master Embedded Systems typing animation"/>
</a>

<br/>

![C](https://img.shields.io/badge/C-bare%20metal-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![STM32](https://img.shields.io/badge/STM32F103-Cortex--M3-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![AVR](https://img.shields.io/badge/ATmega32-AVR%208--bit-A71D22?style=for-the-badge&logo=microchip&logoColor=white)
![CAN](https://img.shields.io/badge/bxCAN-bus-0091BD?style=for-the-badge)
![RTOS](https://img.shields.io/badge/RTOS-scheduler%20%2B%20IPC-B45309?style=for-the-badge)
![Proteus](https://img.shields.io/badge/Proteus-simulation-1B6E3C?style=for-the-badge)

![Areas](https://img.shields.io/badge/areas-5-B45309?style=flat-square)
![Units](https://img.shields.io/badge/assignment%20units-9-2EA44F?style=flat-square)
![Licence](https://img.shields.io/badge/licence-educational-6B7280?style=flat-square)

<br/>

<table align="center">
<tr>
<td align="center"><h2>700+</h2><sub>C and header files</sub></td>
<td align="center"><h2>9</h2><sub>assignment units</sub></td>
<td align="center"><h2>2</h2><sub>CAN nodes</sub></td>
<td align="center"><h2>2</h2><sub>RTOS builds, V0 and V1</sub></td>
<td align="center"><h2>2</h2><sub>terms of projects</sub></td>
</tr>
</table>

<br/>

[What this is](#what) · [The map](#map) · [Assignment units](#units) · [CAN bus](#can) · [RTOS](#rtos) · [Term projects](#projects) · [How to open it](#open) · [Honest notes](#notes)

</div>

<br/>

<a id="what"></a>

<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=What%20This%20Repository%20Is&amp;fontSize=34&amp;color=gradient&amp;customColorList=20%2C14%2C4&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="What This Repository Is"/>

One repository holding everything from my embedded systems master's work: the weekly assignment labs, the two term projects, the CAN bus node exercises, and two versions of a preemptive RTOS kernel written from scratch. It is kept as a working archive rather than a curated showcase, so the folders mirror how the course was actually delivered: unit by unit, lesson by lesson.

The work is bare-metal C against the datasheet. Drivers are written at register level (GPIO, EXTI, RCC, UART, SPI, I2C, timers, CAN) and layered MCAL → ECUAL → APP, so the same structure carries from an 8-bit ATmega32 lab to an STM32F103 project.

> [!NOTE]
> These are course assignments and personal builds, not production firmware. Some folders contain generated build output (`Debug/`, `.elf`, `.o`, `.map`) because they were committed from the IDE as-is. Each of the four areas has its own README explaining what it covers and which folder to open first; the table below is the index.

<br/>

<a id="map"></a>

<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=The%20Map&amp;fontSize=34&amp;color=gradient&amp;customColorList=20%2C14%2C4&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="The Map"/>

| Area | What is inside | Start here |
|---|---|---|
| `Assignment Details/` | Nine course units, from C libraries and startup code through interrupts, timers, I2C/SPI/UART and ARM | [Assignment Details](Assignment%20Details/README.md) |
| `Master_CAN_BUS/` | bxCAN on two STM32 nodes, interrupt-driven and polling, plus CANoe captures | [Master_CAN_BUS](Master_CAN_BUS/README.md) |
| `MY_Own_RTOS/` | The RTOS kernel as it was built in the course: `Final_RTOS_V0` and `Final_RTOS_V1` | [MY_Own_RTOS](MY_Own_RTOS/README.md) |
| `Projects/` | The two term projects: a C management system and a pressure monitor, then a full MCAL/ECUAL firmware | [Projects](Projects/README.md) |
| `Data/` | The datasheets the work was written against (ATmega32A, TM4C123, reference manuals) | `Data/` |

```mermaid
flowchart LR
    A["C, pointers,<br/>data structures"] --> B["Startup code,<br/>linker script,<br/>memory map"]
    B --> C["MCAL drivers:<br/>GPIO, EXTI, RCC"]
    C --> D["Peripherals:<br/>UART, SPI, I2C,<br/>timers, ADC"]
    D --> E["bxCAN:<br/>interrupt + polling<br/>two nodes"]
    D --> F["ECUAL:<br/>LCD, keypad,<br/>EEPROM, servo"]
    E --> G["RTOS:<br/>scheduler, context<br/>switch, mutex, FIFO"]
    F --> G
    G --> H["Term projects<br/>and final firmware"]
```

<br/>

<a id="units"></a>

<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Assignment%20Units&amp;fontSize=34&amp;color=gradient&amp;customColorList=20%2C14%2C4&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Assignment Units"/>

| Unit | Focus | Evidence in the folder |
|---|---|---|
| Unit 2 | Course setup and toolchain | Project scaffolding |
| Unit 3 | C libraries, CAN basics, UART, startup | `create library/`, `uart.c`, `lab_startup.c` |
| Unit 4 | Data structures, then a collision-avoidance system | `FIFO.c`, `LIFO.c`, `Linked_List.c`, `ultrasonic.c`, `motor.c` |
| Unit 6 | Interrupts and startup on ARM | `Interrupt/`, `lab_in_lec/` |
| Unit 7 | Linker script, memory map, first full project | `linker_script.ld`, `Map_file.map`, `Full_Project_1` |
| Unit 8 | UART, SPI and I2C labs | `UART_Task/`, `SPI_Task/`, `I2C_Task/` with master and slave builds |
| Unit 9 | Timers and watchdog on ATmega32 | `Timer_ATMEGA32/Timer/`, `Timer_ATMEGA32/WDT/` |
| Unit 14 | ARM lessons: EXTI, GPIO, application layer | `Lesson_1&2&3/ARM/`, `Lesson_4/`, `Lesson_5/`, `Lesson_7/` |
| Unit 15 | RTOS: first build, then the final one | `RTOS_1/`, `Final_RTOS/` |

<br/>

<a id="can"></a>

<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=CAN%20Bus&amp;fontSize=34&amp;color=gradient&amp;customColorList=20%2C14%2C4&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="CAN Bus"/>

Two STM32F103 firmwares talk to each other over bxCAN, and the folder keeps both designs:

| Folder | Design | What it shows |
|---|---|---|
| `Master_CAN_BUS/bxCAN_IRQ/Node_1_Highet_Priority` | Interrupt-driven receive | The higher-priority node answering on the bus |
| `Master_CAN_BUS/bxCAN_IRQ/Node_2_lowest_priority` | Interrupt-driven receive | The lower-priority node, same protocol |
| `Master_CAN_BUS/bxCAN_Polling/` | Polling receive | The same exchange without interrupts, for comparison |
| `Master_CAN_BUS/CANoe/` | Bus captures | Screenshots of the frames as CANoe saw them |

Reading the two node firmwares side by side is the point: same protocol, two ways of servicing the mailbox, and the trade-off between latency and code simplicity is visible in the diff.

<br/>

<a id="rtos"></a>

<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=The%20RTOS%20Kernel&amp;fontSize=34&amp;color=gradient&amp;customColorList=20%2C14%2C4&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="The RTOS Kernel"/>

`MY_Own_RTOS/` holds the kernel twice, `Final_RTOS_V0` and `Final_RTOS_V1`, each with the scheduler, the Cortex-M port, the FIFO queue and the MCAL drivers it runs on. The same kernel later grew into its own repository with the API documented and example firmwares: [Custom-RTOS](https://github.com/Mahmoud976/Custom-RTOS).

| Piece | File |
|---|---|
| Scheduler (priority, preemptive, round robin) | `STM32/MY_RTOS/scheduler.c` |
| Cortex-M port and context switch | `STM32/MY_RTOS/CortexMx_OS_Porting.c` |
| FIFO queue | `STM32/MY_RTOS/My_RTOS_FIFO.c` |
| MCAL it depends on | `STM32/MCAL/` (GPIO, EXTI, device headers) |
| Application tasks | `STM32/APP/App.c`, `STM32/Src/main.c` |

<br/>

<a id="projects"></a>

<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Term%20Projects&amp;fontSize=34&amp;color=gradient&amp;customColorList=20%2C14%2C4&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Term Projects"/>

| Project | Term | What it is |
|---|---|---|
| `Student_Information_Management_System` | First | A modular C system with its own string library and binary object-file persistence |
| `pressure monitoring system` | First | Bare-metal kit project: sensor reading, thresholds, alarm |
| `Full_Project_2` | Second | Full layered firmware: MCAL (GPIO, RCC, EXTI, SPI, I2C, UART, timers) plus ECUAL (LCD, keypad, button, LED, EEPROM AT24C512B, servo) and an application layer |

`Full_Project_2` is the one to read if you only read one: it is the same layering the course taught, applied end to end, with every driver written against the reference manual rather than generated.

<br/>

<a id="open"></a>

<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=How%20to%20Open%20a%20Project&amp;fontSize=34&amp;color=gradient&amp;customColorList=20%2C14%2C4&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="How to Open a Project"/>

| Folder type | Tool | Note |
|---|---|---|
| `.cproject` / `.project` | Eclipse-based IDE (STM32CubeIDE, or the course's Eclipse CDT setup) | Import as an existing project; the `Debug/` folder is committed build output and can be deleted |
| `.pdsprj` | Proteus | The simulation files for the AVR and STM32 labs, with the schematic already wired |
| `Makefile` + `linker_script.ld` | `make` with an ARM toolchain | Unit 7 builds this way, and the `.map` file shows the resulting memory layout |
| Keil `.uvprojx` | Keil MDK | Present in some AVR units |

There is no single build entry point at the root: each lesson is its own project, opened in its own tool. That is how the course delivered it.

<br/>

<a id="notes"></a>

<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Honest%20Notes&amp;fontSize=34&amp;color=gradient&amp;customColorList=20%2C14%2C4&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Honest Notes"/>

- **This is an archive, not a polished product.** Folder names follow the course (`Unit7`, `Lesson_2&3`), and some contain IDE backup folders and build output.
- **No automated tests and no CI.** These are firmware exercises verified on hardware or in Proteus, and the repository says so rather than implying a pipeline that does not exist.
- **The datasheets in `Data/` are vendor documents**, included because the code was written against them; they are not mine and carry their own licences.
- **The RTOS here is the course version.** The documented, example-driven version is [Custom-RTOS](https://github.com/Mahmoud976/Custom-RTOS).

<br/>

<div align="center">

<sub>Bare-metal C, from a linker script to a scheduler, kept in the order it was learned.</sub>

⭐ **If this repository is useful to you, a star helps it reach other embedded engineers.**

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:B45309,50:78350F,100:0B1F3A&amp;height=120&amp;section=footer" width="100%" alt="footer"/>

</div>
