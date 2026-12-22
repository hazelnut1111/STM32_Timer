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


## 2. Timer Interrupt – Traffic Light FSM

### 2.1 Overview

This part extends the timer interrupt project to control
a traffic light using a finite state machine (FSM).

The red, green, and yellow LEDs switch automatically
without using HAL_Delay().

### 2.2 Hardware and Wiring

The same hardware from Part 1 is used,
with two additional resistors and jumper wires.

| STM32 | Traffic Light Module |
|---|---|
| PA0 | R (Red) |
| PA1 | Y (Yellow) |
| PA2 | G (Green) |
| GND | GND |

Each LED is connected through a separate resistor.

<img src="docs/images/traffic_setup.png" width="500">

*Figure 3. Traffic light hardware setup*

### 2.3 GPIO Configuration

PA0, PA1, and PA2 are configured as GPIO outputs.

| Parameter | Setting |
|---|---|
| Output Level | Low |
| GPIO Mode | Output Push Pull |
| Pull-up/Pull-down | No Pull |
| Maximum Output Speed | Low |

<img src="docs/images/pin_setup.png" width="500">

*Figure 4. GPIO configuration*

### 2.4 FSM Design

The traffic light has three states: RED, GREEN, and YELLOW.

TIM2 generates an interrupt every 500 ms.
A tick counter is used to control the duration of each state.

| State | Duration | Timer Ticks | Next State |
|---|---|---|---|
| RED | 5 seconds | 10 | GREEN |
| GREEN | 5 seconds | 10 | YELLOW |
| YELLOW | 2 seconds | 4 | RED |

State transition:

RED → GREEN → YELLOW → RED

### 2.5 Implementation

An enum is used to define the three traffic light states.

```c
typedef enum
{
    RED,
    GREEN,
    YELLOW
} TrafficLightState;
```

TIM2 is started in interrupt mode.

```c
HAL_TIM_Base_Start_IT(&htim2);
```

The timer callback increments the tick counter every 500 ms.

A switch-case statement checks the current state and
changes the LED when the required duration is reached.

Example: RED to GREEN

```c
case RED:
    if (tickCount >= RED_DURATION)
    {
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_0, GPIO_PIN_RESET);
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_2, GPIO_PIN_SET);

        currentState = GREEN;
        tickCount = 0;
    }
    break;
```

The main loop remains free for other tasks without
using HAL_Delay().

### 2.6 Demo

The traffic light automatically cycles through:

- Red: 5 seconds
- Green: 5 seconds
- Yellow: 2 seconds

The sequence repeats continuously using TIM2 interrupts.

**Demo Video**



https://github.com/user-attachments/assets/190deb40-695e-4a61-8926-16532db3f3c6



### 2.7 Troubleshooting

During testing, the red and yellow LEDs did not light up.

- Checked the GPIO configuration and pin connections.
- Repositioned the jumper wires on the breadboard.
- Confirmed that all three LEDs worked correctly.

The issue appeared to be related to the breadboard connections.

## 3. PWM – LED Brightness Control

### 3.1 Objective

Use TIM3 to generate a PWM signal and control
LED brightness by changing the duty cycle.

TIM2 continues to control the traffic light
through timer interrupts.
### 3.2 PWM Configuration

| Parameter | Setting |
|---|---|
| Timer | TIM3 |
| Clock Source | Internal Clock |
| Timer Clock | 8 MHz |
| Channel | PWM Generation CH1 |
| Output Pin | PA6 |
| Prescaler (PSC) | 7 |
| Counter Period (ARR) | 999 |
| Pulse (CCR) | 500 |
| PWM Mode | PWM Mode 1 |
| Polarity | High |

<p align="center">
  <img src="docs/images/pin2.png" width="600">
</p>

<p align="center">
  TIM3 PWM configuration in STM32CubeMX
</p>

#### 3.2.1 PWM Frequency Calculation

- PSC: Controls the counter clock.
- ARR: Determines the PWM period.
- CCR: Controls the duty cycle.

The timer clock is 8 MHz.

```
Counter Clock = Timer Clock / (PSC + 1)
              = 8,000,000 / (7 + 1)
              = 1 MHz

PWM Frequency = Counter Clock / (ARR + 1)
              = 1,000,000 / (999 + 1)
              = 1 kHz

PWM Period = 1 / PWM Frequency
           = 1 ms
```

#### 3.2.2 Duty Cycle Calculation

```
Duty Cycle = CCR / (ARR + 1) × 100%

Initial Duty Cycle = 500 / 1000 × 100%
                   = 50%
```

| Duty Cycle | CCR | High Time |
|---|---|---|
| 10% | 100 | 0.1 ms |
| 50% | 500 | 0.5 ms |
| 100% | 1000 | 1 ms |

The counter counts from 0 to ARR, so ARR + 1
is used in the calculation.

Changing CCR adjusts the duty cycle without
changing the PWM frequency.

### 3.3 Wiring

| LED | Original Pin | PWM Test Pin |
|---|---|---|
| Red | PA0 | PA6 (TIM3_CH1) |
| Yellow | PA1 | PA1 |
| Green | PA2 | PA2 |

The red LED was moved from PA0 to PA6 for PWM testing.
All other connections remained unchanged.

### 3.4 Implementation

Start TIM3 PWM output after initialization.

```c
HAL_TIM_PWM_Start(&htim3, TIM_CHANNEL_1);
```

Change the duty cycle every two seconds in the main loop.

```c
// 10% duty cycle
__HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_1, 100);
HAL_Delay(2000);

// 50% duty cycle
__HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_1, 500);
HAL_Delay(2000);

// 100% duty cycle
__HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_1, 1000);
HAL_Delay(2000);
```

TIM2 and TIM3 operate independently.

Although `HAL_Delay()` blocks the main loop, TIM2 interrupts and TIM3 hardware PWM continue to operate.

`HAL_Delay()` is used here only for PWM testing.

### 3.5 Results

- Successfully generated a 1 kHz PWM signal using TIM3.
- The red LED changed brightness every two seconds.
- The duty cycle changed from 10% to 50% to 100%.
- PWM frequency remained unchanged.
- TIM2 interrupts and TIM3 PWM operated independently.

The PWM test demonstrated LED brightness control
by changing CCR during runtime.

#### Demo Video



https://github.com/user-attachments/assets/ddd56bd3-0836-45ea-9d50-39c3d23caf0e



## 4. Conclusion

Through this project, I learned how to use GPIO, FSM,
timer interrupts, and PWM on STM32.

I implemented a traffic light controller using FSM
and TIM2 interrupts instead of blocking delays.

I also used TIM3 to generate PWM and control LED
brightness by changing the duty cycle during runtime.

This project helped me understand how hardware timers
and interrupts work independently of the main loop,
as well as the relationship between PSC, ARR, CCR,
PWM frequency, and duty cycle.

## 4.1 小結

- 使用 FSM 管理紅綠燈的狀態切換。
- 使用 Timer Interrupt 實現非阻塞式控制。
- 使用 PWM 與 Duty Cycle 調整 LED 亮度。
- 理解 PSC、ARR、CCR 與 PWM 頻率的關係。
- 了解不同硬體 Timer 如何獨立運作。

