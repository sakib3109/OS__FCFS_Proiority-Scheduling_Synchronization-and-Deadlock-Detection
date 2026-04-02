# DUOS: Dhaka University Operating System

## Overview

DUOS (Dhaka University Operating System) is an experimental, educational operating system designed to support OS course assignments for Computer Science and Engineering (CSE) students at the University of Dhaka. It provides a platform to understand core operating system concepts and technologies through practical implementation on modern embedded hardware.

**Project Timeline:** Continuous development since July 2022
**Target Platform:** ARM Cortex-M4 v7 Architecture (STM32F446RE)
**Language:** C

## Key Features

### Process & Thread Management
- **Task Creation & Management:** Create and manage multiple tasks/threads
- **Task States:** READY, RUNNING, TERMINATED, KILLED, BLOCKED
- **Context Switching:** Efficient context switching mechanism for task switching

### CPU Scheduling Algorithms
- **FCFS (First Come First Serve):** Simple scheduling algorithm
- **Priority-based Scheduling:** Support for task priorities
- **Ready & Blocked Queues:** Manage task queues based on state

### Synchronization Mechanisms
- **Semaphores:** Binary and counting semaphores for mutual exclusion and synchronization
- **Task Blocking/Unblocking:** Manage task states for synchronization primitives

### Deadlock Detection
- Built-in deadlock detection mechanism to prevent system deadlocks

### System Calls
- Kernel API for task management and system operations
- Error reporting and exception handling

### Device Interface Layer
- **Clock Management:** System clock initialization and configuration
- **GPIO Control:** General Purpose Input/Output operations
- **Timer:** Hardware timer support for task scheduling and timing
- **USART:** Serial communication interface for debugging/logging

### Standard Library Functions
- **String Operations:** `kstring.h/c` - String manipulation functions
- **Mathematical Operations:** `kmath.h/c` - Math utilities
- **Floating Point:** `kfloat.h/c` - Floating point operations
- **Input/Output:** `kstdio.h/c` - Standard I/O operations
- **Time Functions:** `ktimes.h/c` - Time measurement and management

## Project Structure

```
.
├── README.MD
├── Question/                           # Assignment/Problem statements
├── src/
│   ├── compile/
│   │   ├── Makefile                   # Build configuration
│   │   ├── mapfiles/                  # Linker map files
│   │   ├── object/                    # Compiled object files
│   │   └── target/                    # Final executable
│   │
│   ├── doc/
│   │   └── Readme.txt                 # Project documentation
│   │
│   ├── kern/                          # Kernel source code
│   │   ├── arch/                      # Architecture-specific code
│   │   │   ├── cm4/                   # Cortex-M4 core support
│   │   │   └── stm32f446re/           # STM32F446RE MCU specific
│   │   │       ├── dev/               # Device drivers
│   │   │       │   ├── clock.c/h
│   │   │       │   ├── gpio.c/h
│   │   │       │   ├── timer.c/h
│   │   │       │   └── usart.c/h
│   │   │       ├── linker/            # Linker scripts
│   │   │       └── sys/               # System startup code
│   │   │
│   │   ├── include/                   # Kernel headers
│   │   │   ├── kern/                  # Kernel-specific headers
│   │   │   │   ├── schedule.h         # Scheduling algorithms
│   │   │   │   ├── syscall_def.h      # System call definitions
│   │   │   │   ├── types.h            # Kernel types
│   │   │   │   └── errmsg.h/errno.h   # Error handling
│   │   │   └── *.h                    # Library headers
│   │   │
│   │   ├── kmain/                     # Main kernel entry point
│   │   ├── lib/                       # Kernel library implementations
│   │   ├── syscall/                   # System call implementations
│   │   └── thread/                    # Thread management
│   │
│   └── userland/                      # User-space code
│       ├── include/                   # User library headers
│       └── utils/                     # Utility implementations
```

## Compilation

### Prerequisites
- ARM GCC Compiler (arm-none-eabi-gcc)
- Make utility
- STM32CubeMX or STM32 development tools

### Build Instructions

```bash
cd src/compile
make clean
make all
```

The compiled binary will be generated in the `target/` directory.

## Hardware Support

### Microcontroller
- **MCU:** STM32F446RE (ARM Cortex-M4 v7 architecture)
- **Flash Memory:** 512 KB
- **SRAM:** 128 KB
- **Clock Speed:** Up to 180 MHz

### Peripherals
- GPIO (General Purpose I/O)
- System Clock Controller
- Hardware Timers
- USART (Serial Communication)

## Future Expansion

DUOS plans to extend support to include:
- ARMv8 architecture
- ARMv9 architecture
- 64-bit processors
- Additional embedded platforms

## Learning Objectives

This project helps students understand:
- Operating system fundamentals and architecture
- Process/thread management and context switching
- CPU scheduling algorithms and their implementation
- Synchronization primitives (semaphores, mutexes)
- Deadlock detection and prevention
- Memory management in embedded systems
- Device driver development
- System call design and implementation

## Credits

Initial development: 25th batch of CSE, University of Dhaka
Mehedi Hasan sakib: csedu 28 batch

## License

MIT License

Copyright (c) 2022-2026 University of Dhaka, Department of Computer Science and Engineering

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


This project is an educational initiative of the University of Dhaka, Department of Computer Science and Engineering.

## Contact & Support

For questions or contributions related to DUOS development, contact the CSE Department at University of Dhaka.


