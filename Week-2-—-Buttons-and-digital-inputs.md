## Week 2 — Buttons and digital inputs

**Goal:** Press a button to turn an LED on; release it to turn the LED off. You’ll learn to read an input pin and handle a button’s active-low signal.

### Wire it

Keep the LED circuit from Week 1 on PB0. Add a pushbutton between **PD2** and **GND**. Configure PD2’s internal pull-up so the input reads high when the button is released and low when pressed. ATmega8 port pins can be read through the `PINx` registers; the internal pull-up is enabled by writing a high value to the corresponding `PORTx` bit while the pin is an input. <citation src="3"></citation>

### Program

```basic
#chip mega8, 12

' LED on PB0; button on PD2
DIR PORTB.0 OUT
DIR PORTD.2 IN

' Enable the internal pull-up on PD2
PORTD.2 = 1

Do
    If PIND.2 = 0 Then
        PORTB.0 = 1
    Else
        PORTB.0 = 0
    End If
Loop
```

The button is **active low**: pressing it connects PD2 to ground, so the input becomes `0`. Releasing it lets the pull-up hold the input at `1`. Great Cow BASIC documents `DIR` for pin direction and `PINx.n` for reading input state. <citation src="3"></citation>

### Test and experiment

1. Compile and flash the program.
2. Press and hold the button: the LED should turn on.
3. Release it: the LED should turn off.
4. Reverse the `0` and `1` in the `If` condition. Observe how the behavior changes.

**If it doesn’t work:** Check that the button actually connects PD2 to GND when pressed, and that the LED remains on PB0. Don’t leave an input pin floating; an unconnected input can change state unpredictably.

**Quick check:** Why does the program test `PIND.2 = 0` when the button is pressed?