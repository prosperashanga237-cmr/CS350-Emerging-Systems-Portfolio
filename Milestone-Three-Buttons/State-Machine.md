# Milestone Three: Morse Code State Machine

The full diagram (PDF) was submitted with Milestone Three. This page shows the same state machine in Mermaid so it renders on GitHub.

~~~mermaid
stateDiagram-v2
    [*] --> off
    off --> dot: doDot
    dot --> off: doDot
    off --> dash: doDash
    dash --> off: doDash
    off --> dotDashPause: doDDP
    dotDashPause --> off: doDDP
    off --> letterPause: doLP
    letterPause --> off: doLP
    off --> wordPause: doWP
    wordPause --> off: doWP
~~~

| State | Output | Time |
|---|---|---|
| dot | Red LED on | 500 ms |
| dash | Blue LED on | 1500 ms |
| dotDashPause | LEDs off | 250 ms |
| letterPause | LEDs off | 750 ms |
| wordPause | LEDs off | 3000 ms |

The button (GPIO 24) toggles the message between **SOS** and **OK**; the change takes effect after the current message finishes, and the LCD shows the message being sent.
