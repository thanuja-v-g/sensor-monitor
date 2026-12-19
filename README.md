
# Sensor Pipeline (STM32F4 / FreeRTOS)

A bare-metal embedded C demonstration that runs a simulated temperature sensor pipeline on an **STM32F407** microcontroller using **FreeRTOS** and **Renode**.

## Architecture

- **`main.c`:** Defines a 10-value temperature sequence and runs two core tasks:
  - **Sampling Task:** Emits readings every `500 ms` into an 8-item FreeRTOS queue.
  - **Processing Task:** Computes a 4-reading moving average, reports values over `USART2`, and prints an alert when the average exceeds `30°C`.
- **`startup.c`:** Provides the interrupt vector table and reset initialization.
- **`linker.ld`:** Maps the STM32F407's `1 MB` Flash and `128 KB` RAM.
- **`FreeRTOSConfig.h`:** Enables a `1 kHz` preemptive scheduler, dynamic heap allocation, queues, stack-overflow checks, and allocation-failure hooks.
- **FreeRTOS Kernel:** Included as a Git submodule.

## Build & Simulation

### Prerequisites

- `arm-none-eabi-gcc`
- [Renode](https://renode.io/)

### Clone

```bash
git clone --recursive [https://github.com/thanuja-v-g/sensor-monitor.git](https://github.com/thanuja-v-g/sensor-monitor.git)
cd sensor-monitor
