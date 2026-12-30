# Direction alert

**A glove that lets a blind person feel how close an obstacle is.** This is part of my graduation project: a smart cane measures the distance, and the glove turns it into vibration on the hand.

<img src="docs/vibration.svg" width="100%" alt="The closer the obstacle, the stronger the vibration. Over 60: off. Up to 60: low. Up to 30: medium. Up to 20: constant.">

This repo holds the glove's code. It runs on an M5Stack Atom Lite, a tiny ESP32 board.

## How it works

```mermaid
flowchart LR
  O([Obstacle]) -.-> A
  A["Smart cane<br/>Raspberry Pi"] -- "distances over WiFi" --> B["Glove<br/>M5Stack Atom Lite"]
  B --> C["Vibration"]
  B --> D["Status light"]
```

1. The glove joins the same WiFi network as the cane.
2. It keeps asking the cane for the distances to the front, left and right.
3. It picks a vibration level from the front distance.

The light on the board shows the connection: **red** means no WiFi, **green** means connected.

## What the glove and the cane say to each other

The cane runs a small web server on the Raspberry Pi. The glove calls three addresses on it:

| Address | When | Purpose |
| --- | --- | --- |
| `/sayConnectedGlove` | once, after joining WiFi | tells the cane that the glove is ready |
| `/getDistances` | every second or two | returns the distances as JSON: `f` front, `l` left, `r` right |
| `/sayHello` | when the button is pressed | sends a signal to the cane |

## Built with

- **Board:** M5Stack Atom Lite (ESP32)
- **Language:** C++ with Arduino
- **Libraries:** M5Atom, Arduino_JSON, and the ESP32 WiFi, HTTPClient and Ticker libraries

The code is in one file, [`atomProgram`](atomProgram).
