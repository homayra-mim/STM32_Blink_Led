
# STM32 Blue Pill LED Blink

A basic embedded systems project demonstrating GPIO configuration and LED blinking using the STM32 HAL library in STM32CubeIDE.

## Project Overview

This project implements an onboard LED blinking application using the STM32 Blue Pill development board based on the STM32F103C8T6 microcontroller.

The onboard LED is connected to GPIO pin PC13 and is controlled through STM32 HAL GPIO functions.

The LED turns ON for 500 milliseconds and OFF for 500 milliseconds continuously.

## Hardware Requirements

- STM32 Blue Pill development board (STM32F103C8T6)
- ST-Link V2 programmer/debugger
- USB-to-UART TTL converter (3.3V)
- Jumper wires
- USB cable

## Software Requirements

- STM32CubeIDE 2.3.0
- STM32CubeMX
- STM32F1 HAL Firmware Package
- STM32CubeProgrammer
- Git

## Hardware Configuration

| Parameter | Configuration |
|---|---|
| Microcontroller | STM32F103C8T6 |
| Architecture | ARM Cortex-M3 |
| Development Board | STM32 Blue Pill |
| GPIO Pin | PC13 |
| GPIO Mode | Output Push-Pull |
| GPIO Speed | Low |
| LED Logic | Active LOW |
| Programming Interface | SWD |
| Debugger | ST-Link V2 |

## GPIO Configuration

PC13 is configured as a digital output pin.

- GPIO Clock: Enabled for GPIOC
- GPIO Mode: Output Push-Pull
- Pull-up/Pull-down: No Pull
- Output Speed: Low

## LED Blink Implementation

The LED is controlled using STM32 HAL functions.

```c
while (1)
{
    // Turn ON LED
    HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);

    HAL_Delay(1500);

    // Turn OFF LED
    HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);

    HAL_Delay(1500);
}
```

**Note:** The onboard LED is active-low. Therefore, writing RESET turns the LED ON, while writing SET turns it OFF.

## Project Structure

```text
BluePill_LED_Blink/
│
├── Core/
│   ├── Inc/
│   │   └── main.h
│   │
│   └── Src/
│       ├── main.c
│       ├── gpio.c
│       ├── stm32f1xx_it.c
│       └── system_stm32f1xx.c
│
├── Drivers/
│   ├── CMSIS/
│   └── STM32F1xx_HAL_Driver/
│
├── Debug/
├── BluePill_LED_Blink.ioc
└── README.md
```

## How to Build and Run

1. Install STM32CubeIDE 2.3.0.
2. Open the `BluePill_LED_Blink` project.
3. Connect the STM32 Blue Pill board to the ST-Link programmer.
4. Verify the SWD connections:
   - SWDIO → PA13
   - SWCLK → PA14
   - GND → GND
5. Build the project using the Build option.
6. Flash the firmware using STM32CubeIDE.
7. Observe the onboard LED blinking continuously.

## Expected Output

The onboard LED connected to PC13 operates as follows:

- LED ON: 1500 ms
- LED OFF: 1500 ms
- Continuous blinking cycle: 1 second

## Concepts Covered

- STM32 microcontroller architecture
- GPIO configuration and initialization
- STM32 HAL library
- Digital output control
- GPIO clock enabling
- Embedded C programming
- Firmware compilation and flashing
- SWD programming and debugging

## Learning Objectives

This project provides practical experience with:

- STM32CubeMX peripheral configuration.
- STM32CubeIDE project development.
- GPIO programming using HAL drivers.
- Firmware building and debugging.
- Programming an STM32 microcontroller using ST-Link.

## Author

**Homayra Akter Mim**

Embedded Systems | IoT | Firmware Development

---

*Developed as a hands-on STM32 embedded systems learning project.*
