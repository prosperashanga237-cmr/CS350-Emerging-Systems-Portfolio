# Thermostat State Machine

The full diagram (PDF and editable draw.io file) was submitted with the final project. This page shows the same state machine in Mermaid so it renders on GitHub.

```mermaid
stateDiagram-v2
    [*] --> off
    off --> heat: cycle (green button, GPIO 24)
    heat --> cool: cycle (green button)
    cool --> off: cycle (green button)
    off: off - entry / red and blue LEDs off
    heat: heat - entry / updateLights(), exit / red LED off
    cool: cool - entry / updateLights(), exit / blue LED off
```

| State | LED behavior |
|---|---|
| off | Both LEDs off |
| heat | Red LED fades (pulses) while temp < set point; solid once temp >= set point |
| cool | Blue LED fades (pulses) while temp > set point; solid once temp <= set point |

**Internal events (any state):** red button (GPIO 25) raises the set point by 1 (max 90F); blue button (GPIO 12) lowers it by 1 (min 50F); both call `updateLights()`.

**Display thread (every 1 s):** LCD line 1 shows date and time; line 2 alternates every 5 s between the temperature and the state with set point; `updateLights()` runs every 10 s; every 30 s the thermostat sends `state,tempF,setPoint` over UART (115200 baud, 8N1).
