## Great Cow BASIC curriculum: ATmega8 at 12 MHz

Assume you know basic programming and have an ATmega8 board, a programmer, and a breadboard. Plan for **six weeks**, about **3–4 hours per week**. Great Cow BASIC’s `#chip` directive sets the microcontroller model and clock frequency; its documentation also covers programming and peripheral examples. <citation src="3,2"></citation>

### Week 1 — Set up and blink an LED
- Install Great Cow BASIC and select a programmer.
- Create, compile, and flash a minimal program.
- Set the target to ATmega8 at **12 MHz**.
- Blink an LED; change the delay and explain how the clock setting affects timing.
- Check LED polarity and use a current-limiting resistor.

**Deliverable:** A working blink program and a short note describing the pin and clock setup.

### Week 2 — Digital inputs and outputs
- Review digital I/O, pin direction, pull-ups, and logic levels.
- Read a pushbutton and control an LED.
- Add debouncing, first with a simple delay and then with a more robust approach.
- Build a two-button, two-LED interaction.

**Deliverable:** A button-controlled LED pattern that behaves consistently.

### Week 3 — Variables, decisions, and reusable code
- Practice byte and word variables, constants, `If` statements, loops, and `Select Case`.
- Use subroutines to organize repeated actions.
- Make a traffic-light sequence or a simple reaction timer.
- Turn on `#option explicit` so undeclared variables are caught.

**Deliverable:** A small, readable program with named constants and at least one subroutine. `#option explicit` is recommended in Great Cow BASIC’s demonstration guidance. <citation src="1"></citation>

### Week 4 — Timers and interrupts
- Learn what a hardware timer does and how prescalers and timer counts relate to timing.
- Use a timer for periodic events rather than relying only on long blocking delays.
- Introduce interrupts and keep interrupt routines short.
- Build a steady heartbeat LED or millisecond counter.

**Deliverable:** A periodic output whose timing remains steady while the main loop performs other work.

### Week 5 — ADC and serial communication
- Read an analog input with the ADC, such as a potentiometer.
- Convert readings into a useful output, such as LED brightness or a threshold warning.
- Send readings over serial to a terminal; begin at **9600 baud**.
- Check wiring, ground connections, and serial settings when output is garbled.

**Deliverable:** A live sensor reading visible on a computer.

### Week 6 — Capstone and debugging
Choose one:
- **Temperature monitor:** sensor reading plus threshold alarm.
- **Reaction timer:** button input, timer measurement, serial result.
- **Mini controller:** potentiometer input and PWM LED or motor-driver control.
- **Code lock:** button sequence with success/failure feedback.
- **Light meter:** ADC reading displayed over serial.
- **Traffic-light controller:** timed sequence with a pedestrian button.
- **Pulse counter:** count input events and report them over serial.
- **Simple data logger:** periodically sample an input and print values.
- **PWM dimmer:** adjust LED brightness from a potentiometer.

Test one failure at a time: confirm the target and clock, inspect pin wiring, compile before flashing, and change only one thing between tests. The Great Cow BASIC guide describes compiling to a HEX file and using a programmer to flash the target. <citation src="2"></citation>

**Top three starter capstones:** The traffic-light controller is best for practicing program structure; the light meter combines ADC and serial; the reaction timer is a good next step once timers and interrupts make sense.

**24-hour prototype:** Build the light meter with a potentiometer. First verify the ADC reading changes, then print it over serial, and finally add a threshold that turns an LED on or off.

**Creativity exercise — SCAMPER:** Take the light meter and *Adapt* it into a plant-light monitor: add a light threshold, a warning LED, and a serial message when light stays low.

One detail to confirm before wiring: make sure the ATmega8’s clock source and fuse settings match your actual 12 MHz clock hardware; a `#chip` frequency setting alone does not configure the physical clock source.
