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

## Docs

- [Architecture](docs/architecture.md)
- [Setup](docs/setup.md)
- [Wiring](SETUP.md)
- [Decisions](docs/decisions.md)

## License

[MIT](LICENSE)
