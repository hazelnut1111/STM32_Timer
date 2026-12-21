# STM32 Timer Interrupt

## 1. Timer Interrupt – LED Blinking

### 1.1 Overview

This project uses TIM2 to toggle an external red LED
every 500 ms using timer interrupts instead of HAL_Delay().

### 1.2 Hardware and Wiring

- STM32F103C8T6
- ST-Link V2
- Traffic light LED module
- Resistor
- Breadboard and jumper wires

| STM32 | Traffic Light Module |
|---|---|
| PA0 | R (through a resistor) |
| GND | GND |

<img src="docs/images/HW_setup.png" width="500">

*Figure 1. Hardware setup*

### 1.3 TIM2 Configuration

| Parameter | Setting |
|---|---|
| Clock Source | Internal Clock |
| Timer Clock | 8 MHz |
| Prescaler (PSC) | 7999 |
| Counter Period (ARR) | 499 |
| Counter Mode | Up |
| TIM2 Global Interrupt | Enabled |

<img src="docs/images/setup.png" width="600">

*Figure 2. TIM2 configuration in STM32CubeMX*

### 1.4 Timer Calculation

The timer clock is 8 MHz.

**Counter frequency:**

```
8,000,000 / (7999 + 1) = 1,000 Hz
```

**Interrupt interval:**

```
(499 + 1) / 1,000 = 0.5 s (500 ms)
```

TIM2 generates an interrupt every 500 ms.
The LED toggles on each interrupt, resulting in
a complete blinking cycle of 1 second.

### 1.5 Implementation

**Start TIM2 interrupt:**

```c
HAL_TIM_Base_Start_IT(&htim2);
```

**Timer interrupt callback:**

```c
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
    if (htim->Instance == TIM2)
    {
        HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_0);
    }
}
```

The callback toggles the red LED every 500 ms.
The main loop remains empty, and no HAL_Delay()
is needed for LED blinking.

### 1.6 Demo

The red LED toggles every 500 ms using the TIM2 interrupt.

Demo video:



https://github.com/user-attachments/assets/f3d5e99b-cee6-44a7-aeae-57c57b7bdb08



### 1.7 Troubleshooting

#### External LED Not Blinking

The red LED did not light up even after successful flashing.

- Tested PA0 using HAL_GPIO_WritePin().
- Tested the LED directly with 3.3V through a resistor.
- Found that the STM32 board was not fully seated
  in the breadboard.
- Reseated the board and confirmed that the LED worked.
- Restored the timer interrupt code and flashed it again.

The LED then blinked normally every 500 ms.
