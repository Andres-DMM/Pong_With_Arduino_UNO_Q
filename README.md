# UNO Q Two-Player Pong

A two-player Pong-style game for the **Arduino UNO Q**. Gameplay is rendered on the built-in **8×13 LED matrix**, controlled with four pushbuttons, tracked with six score LEDs, and accompanied by sound effects from a passive piezo buzzer.

## Gameplay & Controls

- **Player 1 controls:** Buttons on **D2** (up) and **D3** (down)
- **Player 2 controls:** Buttons on **D4** (up) and **D5** (down)
- **Ball speed:** Increases each time a paddle hits the ball
- **Scoring & win condition:** Score LEDs light up as points are earned; the first player to reach **3 points** wins
- **Restart:** Press any button after the win animation finishes to start a new match

## Hardware Requirements

- Arduino UNO Q (built-in 8×13 LED matrix requires no external wiring)
- 4× pushbuttons
- 6× LEDs
- 6× current-limiting resistors (220–330 Ω)
- 1× passive piezo buzzer
- Breadboard and jumper wires

## Wiring

All components must share a common `GND` connection. Pushbuttons use `INPUT_PULLUP` and connect their pin to `GND` when pressed, so external pull-up resistors are not needed.

| Component | UNO Q Pin | Connection |
| :--- | :--- | :--- |
| Player 1 up button | `D2` | Button between `D2` and `GND` |
| Player 1 down button | `D3` | Button between `D3` and `GND` |
| Player 2 up button | `D4` | Button between `D4` and `GND` |
| Player 2 down button | `D5` | Button between `D5` and `GND` |
| Player 1 score LED 1 | `D6` | `D6` → resistor → LED anode; cathode → `GND` |
| Player 1 score LED 2 | `D7` | `D7` → resistor → LED anode; cathode → `GND` |
| Player 1 score LED 3 | `D8` | `D8` → resistor → LED anode; cathode → `GND` |
| Player 2 score LED 1 | `D9` | `D9` → resistor → LED anode; cathode → `GND` |
| Player 2 score LED 2 | `D10` | `D10` → resistor → LED anode; cathode → `GND` |
| Player 2 score LED 3 | `D11` | `D11` → resistor → LED anode; cathode → `GND` |
| Piezo buzzer (+) | `D12` | Buzzer `+` to `D12` |
| Piezo buzzer (−) | `GND` | Buzzer `−` to `GND` |

## Setup & Uploading

1. Wire the buttons, LEDs, and buzzer according to the table above.
2. Open the C++ sketch in the **Arduino IDE**, select the **UNO Q**, and upload it. The sketch uses the `Arduino_LED_Matrix` library for the built-in display.

### Notes on Python App Lab

The C++ game runs standalone on the UNO Q. The App Lab Python runner is separate: `App.run(user_loop=loop)` expects a Python function named `loop` and cannot directly invoke the `loop()` function inside your C++ sketch. If you want a Python App Lab app to control the game, add a communication bridge between the Python app and the C++ sketch.

## Demo Video

[Watch the gameplay video on TikTok](https://www.tiktok.com/@francheskitoll/video/7724522484141133074)
