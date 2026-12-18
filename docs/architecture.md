# Audio and control paths

[Back to Sairo](../README.md)

The Daisy Seed handles real-time audio and physical controls. The CM5 runs embedded Linux, processes part of the effects chain and hosts the touchscreen editor.

```mermaid
flowchart TD
  A[Guitar or bass] --> B[Daisy Seed · STM32]
  C[Physical controls] --> B
  B --> E[Audio output]
  B <-->|I²S audio| D[Compute Module 5]
  B <-->|UART commands and status| D
  D -->|MIPI DSI video| F[Touchscreen]
  F -->|I²C touch input| D
```

The CM5 sends commands to the Daisy and receives acknowledgments and status over UART. Audio travels both ways over I²S. The display receives video over MIPI DSI, and the CM5 reads touch events over I²C.

[Digital timing measurements](validation.md)
