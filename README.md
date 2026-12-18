# driving-behaviour
# Driving Behaviour Score (Automobile + ML)
 
Reads live data from a car's OBD-II port, detects harsh braking and aggressive acceleration
with machine learning, and gives each trip a score from 0 to 100.
 
> Status: in progress. Building the ML pipeline on a public dataset first, then on my own trip data.
 
## How it works
 
```
OBD-II adapter (ELM327) → log speed, RPM, throttle, engine load → trip CSV
      → features per 3–5 s window (acceleration, jerk, throttle rate)
      → model labels each window: smooth / harsh brake / aggressive acceleration
      → trip score 0–100 + events on a timeline → dashboard
```
 
## Plan
 
| Round | What | Status |
|---|---|---|
| 0 | Set up the OBD-II adapter + `python-OBD`, test the connection | ⬜ |
| 1 | Data logger: save live readings to CSV during normal drives | ⬜ |
| 2 | Features: acceleration, jerk, throttle rate, RPM vs speed, per time window | ⬜ |
| 3 | Labels: rule-based thresholds (~0.3–0.4 g), checked against hand-noted events | ⬜ |
| 4 | Models: rule baseline → Random Forest / XGBoost → (optional) 1D CNN / LSTM | ⬜ |
| 5 | Trip score + FastAPI / React dashboard | ⬜ |
 
## Tech stack
 
Python, `python-OBD`, pandas, scikit-learn, (optional) PyTorch, FastAPI, React
 
## Data
 
- **Public dataset first:** UAH-DriveSet (drives labelled normal / aggressive / drowsy)
- **Own data:** trips logged with an ELM327 adapter (optionally plus a phone accelerometer for higher-rate acceleration)
 
## Evaluation
 
- Train and test on **different trips** (splitting by window would leak data)
- Compare ML against the rule-based baseline
- Report precision / recall for harsh braking and aggressive acceleration
 
## Safety
 
- **Read-only:** the code only reads data and never sends commands to the car
- The driver never touches the laptop; data is logged automatically and analysed afterwards
- No deliberate aggressive driving on public roads to collect data
 
## Future work
 
- Fuel efficiency prediction from driving style
- Anomaly detection / predictive maintenance on sensor trends
- Driver drowsiness detection with a webcam (computer vision)
 