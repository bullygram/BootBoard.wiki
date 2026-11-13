## Week 1 — Set up and blink an LED

**Goal:** Compile and program the ATmega8, then blink an LED on **PB0** with a one-second on/off cycle.

### You’ll need
- ATmega8 running from a **12 MHz clock** and a compatible programmer
- LED and **1 kΩ resistor**
- Breadboard and jumper wires
- Great Cow BASIC installed

**Clock reminder:** The `#chip` line tells Great Cow BASIC what clock speed to use when calculating delays. It does not, by itself, guarantee the chip is physically configured to run at 12 MHz. The ATmega8’s clock-source fuse settings must match your hardware; otherwise, the LED timing may be wrong or the chip may not run from the intended clock. <citation src="3,2"></citation>

### Wire the LED

Connect **PB0 → resistor → LED anode**; connect the LED cathode to **GND**. The anode is usually the longer LED lead. The resistor can go on either side of the LED, as long as it is in series.

### Write the program

```basic
#chip mega8, 12
#define LED PORTB.0

DIR LED OUT

Do
    LED = 1
    Wait 1 sec
    LED = 0
    Wait 1 sec
Loop
```

The `#chip` directive identifies the ATmega8 and its clock in MHz; `DIR LED OUT` sets the pin as an output. The loop repeatedly turns the output on and off with timed waits. <citation src="3,1"></citation>

### Compile and test

1. Save the file as `blink.gcb`.
2. Compile it and check for errors.
3. Use your programmer to flash the resulting program to the ATmega8.
4. The LED should stay on for about one second, then off for about one second.

If the LED stays dark, first check its direction, resistor, ground, and PB0 wiring. If it blinks but the timing is far off, check that the physical clock source and fuse settings match the `12` MHz setting in the code.

**Practice:** Change both waits to `250 ms`. Then make the LED blink three times quickly, pause for two seconds, and repeat.

**Quick check:** What does `DIR LED OUT` do? What might cause the LED’s timing to be wrong even if the program compiles?