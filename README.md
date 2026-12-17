# ECE 528/L - Homework 2

## Section I: Review Questions


### Question 1

#### What is a hardware timer? What kinds of tasks do embedded systems commonly use hardware timers for?

A hardware timer is a dedicated counter peripheral that increments or decrements on each edge of a clock signal, independently of the CPU. Once it is configured, it runs on its own and can set flags or generate interrupts when it reaches specific count values.

Embedded systems commonly use hardware timers for:
- Creating precise delays and timeouts
- Generating periodic interrupts to schedule tasks
- Generating PWM signals for motors, servos, and LEDs
- Capturing input events to measure pulse widths, frequencies, or motor speed
- Timestamping events
- Watchdog timers that reset the system if the software stops responding


### Question 2

#### What is a clock signal used for in embedded systems? List the primary clock sources available on the MSP432P401R microcontroller and briefly describe each clock source.

A clock signal is a timing reference that keeps the CPU and peripherals synchronized. It determines how fast instructions run and how fast peripherals like timers count.

Clock sources on the MSP432P401R:
- LFXT – low-frequency external crystal (32.768 kHz)
- HFXT – high-frequency external crystal (up to 48 MHz)
- DCO – internal digitally controlled oscillator (up to 48 MHz), the default source
- VLO – internal very-low-power oscillator (about 9.4 kHz)
- REFO – internal reference oscillator (32.768 kHz or 128 kHz)
- MODOSC – internal 25 MHz module oscillator
- SYSOSC – internal 5 MHz system oscillator


### Question 3

#### Consider a 16-bit timer (e.g. Timer_A configured in up mode). If it counts upward, what is the maximum count value before it rolls over? Show your work.

Max count = 2^16 - 1 = 65536 - 1 = 65535 (0xFFFF)


### Question 4

#### If a 24-bit timer counts upward from zero at 10 MHz, what is its overflow period? Show your work.

Counts until overflow = 2^24 = 16,777,216

Clock period = 1 / 10 MHz = 0.1 us

Overflow period = 16,777,216 * 0.1 us = 1.68 s


### Question 5

#### Describe the SysTick timer on the MSP432P401R microcontroller. Provide two example applications for SysTick in embedded systems. Which clock sources can the SysTick timer use and how can they be selected?

SysTick is a 24-bit down counter built into the ARM Cortex-M4 core. It counts down from the reload value to 0, sets the COUNT flag, can trigger an interrupt, and then reloads and starts again.

Example applications:
- Creating delays
- Generating periodic interrupts

The clock is selected with the CLKSOURCE bit (bit 2) in the STCSR register. On the MSP432P401R the only option is the system clock (MCLK), so CLKSOURCE must be set to 1.


### Question 6

#### How many registers does the SysTick timer have on the MSP432P401R microcontroller and what is the purpose of each? Name them and provide a short description per register.

SysTick has 3 registers:
- STCSR (Control and Status Register) – enables the timer, enables the interrupt, selects the clock source, and has the COUNT flag that shows when the counter reached 0
- STRVR (Reload Value Register) – the value loaded into the counter when it reaches 0, which sets the period
- STCVR (Current Value Register) – the current count value; writing to it clears it to 0


### Question 7

#### Describe the Timer_A peripheral on the MSP432P401R microcontroller. List the main operating modes of Timer_A and briefly explain each.

Timer_A is a 16-bit timer with multiple capture/compare registers. It can be used for periodic interrupts, interval timing, capturing events, and PWM.

Modes:
- Stop – the timer is halted
- Up – counts from 0 up to TAxCCR0, then back to 0
- Continuous – counts from 0 up to 0xFFFF, then back to 0
- Up/Down – counts from 0 up to TAxCCR0, then back down to 0


### Question 8

#### Briefly state the purpose of the following Timer_A registers.

- TAxCTL – control register (clock source, clock divider, mode, clear timer)
- TAxCCTLn – capture/compare control (capture or compare mode, output mode, interrupt enable)
- TAxR – current count value of the timer
- TAxCCRn – capture/compare value
- TAxIV – interrupt vector, shows which interrupt is pending
- TAxEX0 – expansion register, extra clock divider (TAIDEX)


### Question 9

#### What is PWM? Provide at least three example applications that use PWM in embedded systems.

PWM (pulse width modulation) switches a signal on and off at a fixed period and changes the duty cycle (the percent of time it is high). This controls the average power delivered to a load.

Applications:
1. DC motor speed control
2. Servo position control
3. LED brightness dimming


### Question 10

#### How many Timer_A modules are available and how many PWM outputs can each module provide?

There are 4 Timer_A modules (TA0, TA1, TA2, TA3). Each has 5 capture/compare registers (CCR0 to CCR4). CCR0 is used for the period, so each module can give 4 PWM outputs (CCR1 to CCR4).


### Question 11

#### Describe the steps needed to initialize P2.4 as a PWM output driven by Timer_A0 CCR1 (TA0.1).

Steps:
1. Set P2.4 to its primary module function (SEL0 = 1, SEL1 = 0) and make it an output
2. Select SMCLK and divide by 2 in TA0CTL
3. Set TAIDEX = 0 in TA0EX0
4. Set CCR0 for a 20 ms period
5. Set OUTMOD of CCTL[1] to Toggle/Reset
6. Set CCR1 for a 50% duty cycle
7. Clear the timer and start it in up/down mode

Calculations:

Timer clock = 12 MHz / 2 = 6 MHz

In up/down mode, period = 2 * CCR0 / 6 MHz, so CCR0 = (20 ms * 6 MHz) / 2 = 60000

CCR1 = 50% of 60000 = 30000

```c
void Timer_A0_PWM_Init(void)
{
    // P2.4 -> primary module function (TA0.1), output
    P2->SEL0 |= 0x10;
    P2->SEL1 &= ~0x10;
    P2->DIR |= 0x10;

    // SMCLK (TASSEL = 10b), divide by 2 (ID = 01b)
    TIMER_A0->CTL |= 0x0200;
    TIMER_A0->CTL |= 0x0040;

    // TAIDEX = 000b (divide by 1)
    TIMER_A0->EX0 = 0x0000;

    // 20 ms period in up/down mode
    TIMER_A0->CCR[0] = 60000;

    // Toggle/Reset output mode (OUTMOD = 010b)
    TIMER_A0->CCTL[1] |= 0x0040;

    // 50% duty cycle
    TIMER_A0->CCR[1] = 30000;

    // Clear timer (TACLR) and start in up/down mode (MC = 11b)
    TIMER_A0->CTL |= 0x0034;
}
```


### Question 12

#### Describe the steps needed to configure Timer_A0 to generate a periodic interrupt every 2 ms with an interrupt priority level of 2. Note that Timer_A0 has an interrupt number of 8.

Steps:
1. Halt the timer
2. Select SMCLK with ID = 00b (divide by 1)
3. Enable the CCR0 interrupt (CCIE)
4. Set CCR0 for a 2 ms period
5. Set TAIDEX = 000b in TA0EX0
6. Set the priority of IRQ 8 to 2 (IPR2, bits 7-5)
7. Enable IRQ 8 in the NVIC
8. Clear the timer and start it in up mode

Calculation:

Up mode period = (CCR0 + 1) / 12 MHz, so CCR0 = (2 ms * 12 MHz) - 1 = 23999

Priority 2 in bits 7-5 = 2 << 5 = 0x40

```c
void Timer_A0_Interrupt_Init(void)
{
    // Halt the timer (MC = 00b)
    TIMER_A0->CTL &= ~0x0030;

    // SMCLK (TASSEL = 10b), ID = 00b (divide by 1)
    TIMER_A0->CTL |= 0x0200;

    // Enable CCR0 interrupt (CCIE)
    TIMER_A0->CCTL[0] |= 0x0010;

    // 2 ms period
    TIMER_A0->CCR[0] = (24000 - 1);

    // TAIDEX = 000b (divide by 1)
    TIMER_A0->EX0 = 0x0000;

    // IRQ 8 -> priority 2 (IPR2, bits 7-5)
    NVIC->IP[2] = (NVIC->IP[2] & 0xFFFFFF00) | 0x00000040;

    // Enable IRQ 8
    NVIC->ISER[0] |= 0x00000100;

    // Clear timer (TACLR) and start in up mode (MC = 01b)
    TIMER_A0->CTL |= 0x0014;
}
```
