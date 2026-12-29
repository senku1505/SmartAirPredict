# Architecture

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

## How a reading moves through

1. The ESP32 writes `/AQI_Logs/<unix time in ms>` with `AirQuality` (raw MQ135), `Status`, `Temperature` and `Humidity`.
2. The dashboard and the alert script each correct the raw value for temperature and humidity, estimate PM2.5 as `(corrected - 200) * 0.11`, and apply AQI breakpoints.
3. The alert script sends an SMS when the AQI is above 100.

The database stores raw values, so the AQI formula can change without changing the data. It is repeated in `app.js`, `ml_model.py`, `twilio_alerts.py` and `scripts/generate_csvs.js`.

## The forecast

The dashboard's 7-day chart is **not** produced by the trained model. `app.js` builds it from hand-set weights, daily sine curves and seeded random noise. `ml_model.py` prints its formula and nothing reads it. The history charts are simulated in the browser too.

## Why this design

Firebase sits between the device, the page and the alert script, so none of them needs a server or a direct connection to another.
