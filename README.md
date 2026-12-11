# CS 350: Emerging Systems Architecture and Technologies Portfolio

**PROSPER ASHANGA**, Southern New Hampshire University

This repository holds two artifacts from CS 350 that show my work writing interface software to control hardware on a Raspberry Pi and recommending a hardware architecture based on business requirements.

| Folder | Artifact | What it shows |
|---|---|---|
| [`Final-Project-Thermostat`](Final-Project-Thermostat) | Smart thermostat prototype: [Python code](Final-Project-Thermostat/Thermostat_PROSPER%20ASHANGA.py), [state machine](Final-Project-Thermostat/State-Machine.md), and [architecture report](Final-Project-Thermostat/Final-Project-Report.md) | I2C sensor, GPIO buttons with interrupts, PWM LEDs, LCD, UART output, state machine design, and an architecture recommendation (Raspberry Pi vs. Microchip vs. NXP) |
| [`Milestone-Three-Buttons`](Milestone-Three-Buttons) | Morse code lab: [Python code](Milestone-Three-Buttons/Milestone3_PROSPER%20ASHANGA.py) and [state machine](Milestone-Three-Buttons/State-Machine.md) | Button input switching between "SOS" and "OK" messages blinked in Morse code on red and blue LEDs, with status on the LCD |

## Reflection

### Summarize the project and what problem it was solving.
The final project was a low-level thermostat prototype for SysTec, a company that wants to enter the smart thermostat market. The thermostat reads the room temperature from an AHT20 sensor over I2C, uses three buttons to switch between off, heat, and cool and to raise or lower the set point, and shows the state with red and blue LEDs that fade while heating or cooling and stay solid once the set point is reached. A 16x2 LCD shows the date, time, temperature, and state, and the thermostat sends its state, temperature, and set point over UART every 30 seconds to simulate reporting to a cloud server. I also wrote a report comparing the Raspberry Pi, the Microchip WFI32E01, and the NXP RW612 against SysTec's requirements for peripherals, Wi-Fi, and memory, and recommended an architecture for the production version.

### What did you do particularly well?
I designed the logic as a state machine first and then made the code follow the diagram, which made the behavior easy to reason about and test. In Milestone Three I wired the LEDs, button, and resistors on the breadboard myself and got the Morse code message switching between SOS and OK when the button was pressed. When my kit turned out to be missing the QWIIC cable for the temperature sensor, I contacted my instructor and finished the code without the hardware, and I added a fallback so the program keeps running if a sensor read fails.

### Where could you improve?
I fell behind in the middle of the term, and getting my wiring and lab environment working took longer than planned, such as when I had to connect to the Pi over SSH by its IP address because the hostname would not resolve. I also could not test the final thermostat on real hardware because of the missing cable. Next time I would check my kit and set up the lab environment at the start of the course, and add automated unit tests for the state machine.

### What tools and/or resources are you adding to your support network?
The Raspberry Pi documentation and pinout references, the gpiozero and python-statemachine library documentation, the Adafruit guides for the AHT20 sensor and character LCD, manufacturer data sheets from Microchip and NXP, SSH for working on the Pi remotely, draw.io for state diagrams, my instructor, and my classmates in the course discussions.

### What skills from this project will be particularly transferable to other projects and/or course work?
Modeling behavior as a state machine, handling input with interrupts instead of polling, working with I2C, UART, GPIO, and PWM, reading hardware data sheets, and comparing architectures against business requirements. These apply to embedded and IoT work and to software design in general.

### How did you make this project maintainable, readable, and adaptable?
I kept to the course template's structure and made the set point limits named constants (`MIN_SETPOINT` and `MAX_SETPOINT`), so changing the allowed range happens in one place. Each class and function has comments and docstrings, and the change history at the top of each file records what I changed. Because the state machine is separate from the hardware code, the same design could be ported to a microcontroller in C, which is what my report recommends for production.

---
*AI use: I used Claude (Anthropic) to help draft and check this work, and I reviewed it.*
