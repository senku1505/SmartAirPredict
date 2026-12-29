# Decisions

## Hard problems and trade-offs

**A cheap gas sensor.** The MQ135 does not measure PM2.5. The code corrects for temperature and humidity and applies a linear estimate, so the AQI is indicative only. The sensor has not been calibrated against a reference in this repository.

**No hardware at hand.** Seeded random data gives the same simulated series every time.

**Analog reads with Wi-Fi.** The sensor uses GPIO 34, on ADC1, because ADC2 is shared with Wi-Fi.

## Known limits

- The dashboard does not load its scripts
- The forecast on the page does not use the model
- The model's target is calculated from its own inputs by the same formula, so its R² says nothing about forecast accuracy
- The AQI formula is copied in four places
- The sketch computes the database key as seconds with `000` added, so two readings in one second would collide

## What to improve next

1. Restore the three script tags
2. Calibrate against a reference monitor, or use a PM2.5 sensor
3. Train on measured data to predict a later time, and use that model in the dashboard
4. Add `requirements.txt` and tests for the AQI formula
5. Restrict Firebase read and write rules
