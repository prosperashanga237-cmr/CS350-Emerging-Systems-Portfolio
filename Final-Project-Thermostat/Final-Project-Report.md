PROSPER ASHANGA

CS 350: Emerging Systems Architecture and Technologies, Southern New Hampshire University

December 10, 2026

# Final Project Report: Thermostat Architecture Recommendation

The SysTec prototype reads an AHT20 sensor over I2C, drives two PWM status LEDs and three interrupt-driven buttons over GPIO, shows status on a 16x2 LCD, and reports its status over UART every 30 seconds. My sensor cable was missing, so I wrote and tested the code without the sensor attached, as my instructor advised. Below, I compare three production architectures against SysTec's requirements.

|  | Raspberry Pi 4 Model B | Microchip WFI32E01 (PIC32MZ W1) | NXP RW612 |
|---|---|---|---|
| Processor | 1.8 GHz quad-core Cortex-A72 | 200 MHz MIPS32 MCU | 260 MHz Cortex-M33 (TrustZone) |
| Memory | 1-8 GB RAM; microSD storage | 1 MB Flash, 256 KB SRAM | 1.2 MB SRAM; external XIP Flash |
| Peripherals | 40-pin GPIO: I2C, UART, SPI, PWM | 3 UART, I2C, 2 SPI, 37 GPIO | Up to 5 Flexcomm (UART/SPI/I2C), PWM, LCD interface |
| Wi-Fi | Dual-band 802.11ac | 2.4 GHz 802.11 b/g/n, WPA3 | Dual-band Wi-Fi 6, WPA3 |

## Peripheral Support

All three architectures support every peripheral in the prototype. The Raspberry Pi exposes I2C, UART, and PWM on its 40-pin header and runs my Python code unchanged (Raspberry Pi Ltd., 2025). The WFI32E01 provides three UARTs, I2C, and 37 GPIO pins (Microchip Technology, n.d.), and the RW612 offers up to five Flexcomm interfaces configurable as UART, SPI, or I2C (NXP Semiconductors, 2024). On both microcontrollers, the buttons would use GPIO interrupts and the LEDs would use PWM timers, as in the prototype.

## Connecting to the Cloud via Wi-Fi

Each option includes Wi-Fi on the board or chip, so no separate radio is needed. The Pi's dual-band 802.11ac Wi-Fi is managed by Linux, so the UART message could simply be replaced by an MQTT or HTTPS message to SysTec's server. The WFI32E01 has integrated 2.4 GHz Wi-Fi with WPA3 and TLS support, plus a hardware security accelerator and an optional Trust&GO secure element for storing cloud credentials (Microchip Technology, n.d.). The RW612 adds dual-band Wi-Fi 6 with target wake time for lower power use, WPA3, and support for Matter, the smart-home standard (NXP Semiconductors, 2024).

## Capabilities That Support the Code

The Raspberry Pi has far more memory than the thermostat needs, which is why it can run Python, Linux, and its libraries. The microcontrollers cannot run this Python program as written, so production firmware would be rewritten in C using Microchip's MPLAB Harmony or NXP's MCUXpresso SDK. The state machine maps naturally to a switch statement, and the interrupts and timers map to the same hardware features. The thermostat logic is small, so the main memory cost is the Wi-Fi and TLS stack. The WFI32E01's 1 MB Flash and 256 KB SRAM should be enough, while the RW612's 1.2 MB SRAM and external Flash leave more room for future features such as over-the-air updates.

## Recommendation

I recommend keeping the Raspberry Pi for prototyping and moving production to the NXP RW612, which meets all three requirements with the most memory headroom, Wi-Fi 6, and built-in security. The Microchip WFI32E01 is a strong alternative if SysTec prefers a pre-certified module.

## References

Microchip Technology. (n.d.). WFI32E01PC: Global regulatory certified, RF ready, compact Wi-Fi MCU module. Retrieved December 10, 2026, from https://www.microchip.com/en-us/product/wfi32e01pc

NXP Semiconductors. (2024). RW612: Wireless MCU with integrated tri-radio Wi-Fi 6 + Bluetooth Low Energy 5.4 / 802.15.4 [Data sheet]. https://www.nxp.com/docs/en/data-sheet/RW612.pdf

Raspberry Pi Ltd. (2025). Raspberry Pi 4 Model B product brief. https://www.raspberrypi.com/products/raspberry-pi-4-model-b/specifications/

Anthropic. (2026). Claude [Large language model]. https://claude.ai

*AI use: I used Claude (Anthropic) to help draft and check this work, and I reviewed it.*
