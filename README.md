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

A clock signal is a timing reference that keeps the CPU and peripherals in sync. It decides how fast instructions run and how fast timers count.

The MSP432P401R has these clock sources. LFXT is an external low-frequency crystal at 32.768 kHz. HFXT is an external high-frequency crystal that goes up to 48 MHz. DCO is an internal oscillator that can be tuned up to 48 MHz, and it is the default source. VLO is an internal very low power oscillator at about 9.4 kHz. REFO is an internal reference oscillator at 32.768 kHz or 128 kHz. MODOSC is an internal 25 MHz oscillator, and SYSOSC is an internal 5 MHz oscillator.


### Question 3

#### Consider a 16-bit timer (e.g. Timer_A configured in up mode). If it counts upward, what is the maximum count value before it rolls over? Show your work.

The max count is 2^16 - 1 = 65536 - 1 = 65535, which is 0xFFFF.


### Question 4

#### If a 24-bit timer counts upward from zero at 10 MHz, what is its overflow period? Show your work.

The timer counts 2^24 = 16,777,216 times before it overflows. Each count takes 1 / 10 MHz = 0.1 us. So the overflow period is 16,777,216 * 0.1 us = 1.68 seconds.


### Question 5

#### Describe the SysTick timer on the MSP432P401R microcontroller. Provide two example applications for SysTick in embedded systems. Which clock sources can the SysTick timer use and how can they be selected?

SysTick is a 24-bit down counter that is built into the ARM Cortex-M4 core. It counts down from a reload value to 0, sets a flag, can trigger an interrupt, and then reloads and starts over.

Two example uses are creating delays and generating periodic interrupts.

The clock is selected with the CLKSOURCE bit (bit 2) in the STCSR register. On the MSP432P401R the only option is the system clock (MCLK), so this bit is set to 1.


### Question 6

#### How many registers does the SysTick timer have on the MSP432P401R microcontroller and what is the purpose of each? Name them and provide a short description per register.

SysTick has 3 registers. STCSR is the control and status register. It turns the timer on, enables the interrupt, picks the clock source, and has a COUNT flag that shows when the counter hit 0. STRVR is the reload value register. It holds the value the counter reloads to, which sets the period. STCVR is the current value register. It holds the current count, and writing to it clears it to 0.


### Question 7

#### Describe the Timer_A peripheral on the MSP432P401R microcontroller. List the main operating modes of Timer_A and briefly explain each.

Timer_A is a 16-bit timer with several capture/compare registers. It is used for periodic interrupts, timing, capturing events, and PWM.

It has 4 modes. In stop mode the timer is halted. In up mode it counts from 0 to TAxCCR0 and then goes back to 0. In continuous mode it counts from 0 to 0xFFFF and then goes back to 0. In up/down mode it counts from 0 up to TAxCCR0 and then back down to 0.


### Question 8

#### Briefly state the purpose of the following Timer_A registers.

TAxCTL is the main control register. It sets the clock source, clock divider, and mode.

TAxCCTLn is the capture/compare control register. It sets capture or compare mode, the output mode, and the interrupt enable.

TAxR holds the current count of the timer.

TAxCCRn holds the capture/compare value.

TAxIV is the interrupt vector register. It shows which interrupt is pending.

TAxEX0 is the expansion register. It adds an extra clock divider.


### Question 9

#### What is PWM? Provide at least three example applications that use PWM in embedded systems.

PWM stands for pulse width modulation. It turns a signal on and off at a fixed period and changes how long it stays on, which is called the duty cycle. This controls the average power sent to a device.

Three examples are controlling DC motor speed, controlling servo position, and dimming LEDs.


### Question 10

#### How many Timer_A modules are available and how many PWM outputs can each module provide?

There are 4 Timer_A modules: TA0, TA1, TA2, and TA3. Each one has 5 capture/compare registers, CCR0 to CCR4. CCR0 is used to set the period, so each module can make 4 PWM outputs using CCR1 to CCR4.


### Question 11

#### Describe the steps needed to initialize P2.4 as a PWM output driven by Timer_A0 CCR1 (TA0.1).

First, set P2.4 to its primary module function and make it an output. Then select SMCLK and divide it by 2 in TA0CTL, and set the TA0EX0 divider to 1. Next, set CCR0 for the 20 ms period, set CCR1 to Toggle/Reset mode, and set CCR1 for a 50% duty cycle. Last, clear the timer and start it in up/down mode.

The timer clock is 12 MHz / 2 = 6 MHz. In up/down mode the period is 2 * CCR0 / 6 MHz, so CCR0 = (20 ms * 6 MHz) / 2 = 60000. For 50% duty cycle, CCR1 = 60000 / 2 = 30000.

```c
void Timer_A0_PWM_Init(void)
{
    // Set P2.4 to primary module function (TA0.1) and make it an output
    P2->SEL0 |= 0x10;
    P2->SEL1 &= ~0x10;
    P2->DIR |= 0x10;

    // Select SMCLK and divide by 2
    TIMER_A0->CTL |= 0x0200;
    TIMER_A0->CTL |= 0x0040;

    // Extra divider set to divide by 1
    TIMER_A0->EX0 = 0x0000;

    // 20 ms period
    TIMER_A0->CCR[0] = 60000;

    // Toggle/Reset output mode
    TIMER_A0->CCTL[1] |= 0x0040;

    // 50% duty cycle
    TIMER_A0->CCR[1] = 30000;

    // Clear the timer and start in up/down mode
    TIMER_A0->CTL |= 0x0034;
}
```


### Question 12

#### Describe the steps needed to configure Timer_A0 to generate a periodic interrupt every 2 ms with an interrupt priority level of 2. Note that Timer_A0 has an interrupt number of 8.

First, stop the timer. Then select SMCLK with a divider of 1 and enable the CCR0 interrupt. Next, set CCR0 for a 2 ms period and set the TA0EX0 divider to 1. Then set interrupt 8 to priority 2 and enable it in the NVIC. Last, clear the timer and start it in up mode.

The timer clock is 12 MHz. In up mode the period is (CCR0 + 1) / 12 MHz, so CCR0 = (2 ms * 12 MHz) - 1 = 23999. The priority for interrupt 8 goes in bits 7 to 5 of IPR2, so priority 2 is 2 << 5 = 0x40.

```c
void Timer_A0_Interrupt_Init(void)
{
    // Stop the timer
    TIMER_A0->CTL &= ~0x0030;

    // Select SMCLK with divide by 1
    TIMER_A0->CTL |= 0x0200;

    // Enable CCR0 interrupt
    TIMER_A0->CCTL[0] |= 0x0010;

    // 2 ms period
    TIMER_A0->CCR[0] = (24000 - 1);

    // Extra divider set to divide by 1
    TIMER_A0->EX0 = 0x0000;

    // Set interrupt 8 to priority 2
    NVIC->IP[2] = (NVIC->IP[2] & 0xFFFFFF00) | 0x00000040;

    // Enable interrupt 8
    NVIC->ISER[0] |= 0x00000100;

    // Clear the timer and start in up mode
    TIMER_A0->CTL |= 0x0014;
}
```
