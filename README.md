# SmartAir Predict

SmartAir Predict reads air quality from an ESP32 sensor into Firebase, with a web dashboard and SMS alerts.

![Dashboard history chart for Wadala, drawn from simulated data](docs/screenshot.png)

*History view, showing simulated data.*

## Features

- ESP32 firmware that logs MQ135, temperature and humidity to Firebase every 5 seconds
- Dashboard for live readings on India's AQI scale
- SMS alert through Twilio when the AQI passes a threshold
- Simulated 6-hour data for Wadala, Bandra and Kalyan, so charts work without hardware
- A 7-day estimate in the dashboard, and a separate Linear Regression script

## Tech stack

ESP32 (Arduino C++), Firebase Realtime Database, HTML, CSS, JavaScript, Chart.js, Python, scikit-learn, Twilio

[Quick start](#quick-start) · [Architecture](#architecture) · [Wiring](#wiring) · [Setup](#setup) · [Decisions](#decisions)

## Quick start

The dashboard runs without hardware; its history charts use simulated data:

```bash
git clone https://github.com/senku1505/SmartAirPredict.git
cd SmartAirPredict
python3 -m http.server 8080
```

Open http://localhost:8080. The model script needs no hardware or keys either:

```bash
python3 -m venv venv && . venv/bin/activate
pip install numpy pandas requests scikit-learn
python3 ml_model.py
```


## Architecture

```mermaid
flowchart LR
    S[MQ135 + DHT22] --> E[ESP32]
    E -->|every 5 s| F[(Firebase Realtime DB)]
    F -->|latest 20 readings| D[Dashboard app.js]
    F -->|latest reading, every 60 s| A[twilio_alerts.py]
    A --> T[SMS]
    O[Open-Meteo] --> M[ml_model.py]
    C[data/*.csv, simulated] --> M
    M --> P[prints a formula]
```

### How a reading moves through

1. The ESP32 writes `/AQI_Logs/<unix time in ms>` with `AirQuality` (raw MQ135), `Status`, `Temperature` and `Humidity`.
2. The dashboard and the alert script each correct the raw value for temperature and humidity, estimate PM2.5 as `(corrected - 200) * 0.11`, and apply AQI breakpoints.
3. The alert script sends an SMS when the AQI is above 100.

The database stores raw values, so the AQI formula can change without changing the data. It is repeated in `app.js`, `ml_model.py`, `twilio_alerts.py` and `scripts/generate_csvs.js`.

### The forecast

The dashboard's 7-day chart is **not** produced by the trained model. `app.js` builds it from hand-set weights, daily sine curves and seeded random noise. `ml_model.py` prints its formula and nothing reads it. The history charts are simulated in the browser too.

### Why this design

Firebase sits between the device, the page and the alert script, so none of them needs a server or a direct connection to another.

### Files

```
index.html, style.css, app.js     dashboard
hardware/smartair_esp32/          ESP32 sketch
hardware/secrets.h.example        template for Wi-Fi and Firebase secrets
scripts/generate_csvs.js          simulated data
data/                             simulated CSV files
ml_model.py                       model training
twilio_alerts.py                  SMS alerts
```

## Wiring

### Hardware components

1. ESP32 Development Board (e.g., ESP32 NodeMCU)
2. MQ135 Gas Sensor
3. DHT22 Temperature and Humidity Sensor
4. Half-size or Full-size Breadboard
5. Jumper Wires (Male-to-Male and Male-to-Female)
6. Micro-USB Cable (for power and programming)

### Pin Connection Table

| Component | Component Pin | ESP32 Pin | Description |
|---|---|---|---|
| MQ135 Gas Sensor | VCC | Vin (5V) | Power supply (MQ135 requires 5V for heating element) |
| MQ135 Gas Sensor | GND | GND | Ground |
| MQ135 Gas Sensor | AOUT | GPIO 34 | Analog output (Air Quality measurement) |
| MQ135 Gas Sensor | DOUT | Not Connected | Digital threshold output (not used) |
| DHT22 Sensor | VCC (Pin 1) | 3V3 (3.3V) | Power supply |
| DHT22 Sensor | DATA (Pin 2) | GPIO 15 | Digital signal output |
| DHT22 Sensor | NC (Pin 3) | Not Connected | No connection |
| DHT22 Sensor | GND (Pin 4) | GND | Ground |

### Step-by-Step Breadboard Instructions

### Step 1: Place the ESP32 on the Breadboard
Straddle the ESP32 over the middle divider channel of the breadboard so that the pins on the left and right sides occupy separate pin rows. Ensure there is at least one open column of holes on both sides for connecting jumper wires.

### Step 2: Wire the MQ135 Gas Sensor
1. Connect a male-to-male or male-to-female jumper wire from the VCC pin of the MQ135 to the Vin (5V output pin) of the ESP32.
2. Connect a jumper wire from the GND pin of the MQ135 to a GND pin of the ESP32.
3. Connect a jumper wire from the AOUT (Analog Output) pin of the MQ135 to GPIO 34 of the ESP32.

### Step 3: Wire the DHT22 Sensor
If using a bare DHT22 sensor:
1. Connect Pin 1 (VCC) of the DHT22 to the 3.3V (3V3) pin of the ESP32.
2. Connect Pin 2 (DATA) of the DHT22 to GPIO 15 of the ESP32. Place a 4.7k or 10k Ohm pull-up resistor between Pin 1 (VCC) and Pin 2 (DATA) if your DHT22 module does not have a built-in resistor.
3. Connect Pin 4 (GND) of the DHT22 to a GND pin of the ESP32.

### Important Notes

- MQ135 Preheating: The MQ135 gas sensor uses an internal heating element. It will feel warm to the touch. It requires at least 24-48 hours of initial burn-in time for stable operation, and a 2-5 minute warm-up period every time it is powered on.
- Analog Pins: GPIO 34 is on ADC1. Avoid using pins on ADC2 (GPIO 0, 2, 4, 12, 13, 14, 15, 25, 26, 27) for analog reads when Wi-Fi is active, as ADC2 is shared with the Wi-Fi module and analog reads will fail or return incorrect values.

## Setup

### Firebase

Create a Realtime Database, then put its URL in `app.js` and `twilio_alerts.py`.

### Firmware

1. In Arduino IDE add ESP32 board support, the DHT sensor library and the Firebase ESP32 Client library.
2. Copy `hardware/secrets.h.example` to `hardware/smartair_esp32/secrets.h` and fill it in.
3. Upload `hardware/smartair_esp32/smartair_esp32.ino`.

Connect the parts as in [Wiring](#wiring). The firmware was not compiled or tested while writing these docs.

### Dashboard

```bash
python3 -m http.server 8080
```

### Model and sample data

```bash
pip install numpy pandas requests scikit-learn
python3 ml_model.py
node scripts/generate_csvs.js
```

`ml_model.py` needs internet access for Open-Meteo. `generate_csvs.js` overwrites the files in `data/`.

### SMS alerts

```bash
pip install requests twilio
cp .env.example .env
set -a; . ./.env; set +a
python3 twilio_alerts.py
```

Set all four values in `.env`. The script does not read the file by itself. The threshold is `ALERT_THRESHOLD` in the script.

### Common problems

| What you see | Cause and fix |
| --- | --- |
| Live cards stay at `Connecting...` | No data in the database, or its URL or read rules are wrong |
| `secrets.h: No such file or directory` | It must sit in the same folder as the `.ino` file |
| `SMS skipped - Twilio credentials not set` | Load `.env` as shown above |

## Decisions

### Hard problems and trade-offs

**A cheap gas sensor.** The MQ135 does not measure PM2.5. The code corrects for temperature and humidity and applies a linear estimate, so the AQI is indicative only. The sensor has not been calibrated against a reference in this repository.

**No hardware at hand.** Seeded random data gives the same simulated series every time.

**Analog reads with Wi-Fi.** The sensor uses GPIO 34, on ADC1, because ADC2 is shared with Wi-Fi.

### Known limits

- The forecast on the page does not use the model
- The model's target is calculated from its own inputs by the same formula, so its R² says nothing about forecast accuracy
- The AQI formula is copied in four places
- The sketch computes the database key as seconds with `000` added, so two readings in one second would collide

### What to improve next

1. Calibrate against a reference monitor, or use a PM2.5 sensor
2. Train on measured data to predict a later time, and use that model in the dashboard
3. Add `requirements.txt` and tests for the AQI formula
4. Restrict Firebase read and write rules

## License

[MIT](LICENSE)
