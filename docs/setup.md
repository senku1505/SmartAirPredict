# Setup

## Firebase

Create a Realtime Database, then put its URL in `app.js` and `twilio_alerts.py`.

## Firmware

1. In Arduino IDE add ESP32 board support, the DHT sensor library and the Firebase ESP32 Client library.
2. Copy `hardware/secrets.h.example` to `hardware/smartair_esp32/secrets.h` and fill it in.
3. Upload `hardware/smartair_esp32/smartair_esp32.ino`.

Wiring is in [SETUP.md](../SETUP.md). The firmware was not compiled or tested while writing these docs.

## Dashboard

```bash
python3 -m http.server 8080
```

## Model and sample data

```bash
pip install numpy pandas requests scikit-learn
python3 ml_model.py
node scripts/generate_csvs.js
```

`ml_model.py` needs internet access for Open-Meteo. `generate_csvs.js` overwrites the files in `data/`.

## SMS alerts

```bash
pip install requests twilio
cp .env.example .env
set -a; . ./.env; set +a
python3 twilio_alerts.py
```

Set all four values in `.env`. The script does not read the file by itself. The threshold is `ALERT_THRESHOLD` in the script.

## Common problems

| What you see | Cause and fix |
| --- | --- |
| Dashboard has empty charts and `--` values | `index.html` is missing its scripts. Add the three lines below before `</body>` |
| `secrets.h: No such file or directory` | It must sit in the same folder as the `.ino` file |
| `SMS skipped - Twilio credentials not set` | Load `.env` as shown above |

```html
<script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>
<script src="app.js"></script>
```
