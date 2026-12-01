# Flood Relief Resource Allocation & Priority Estimation System

A Flask web application that uses **Random Forest** models to predict the **priority** and **severity** of flood-affected areas in Kerala and coordinates rescue and relief work through three role-based dashboards with real-time notifications.

> **Note:** The dataset is synthetic and the Priority/Severity labels are derived from a scoring rule (see [Machine Learning](#machine-learning)). Model accuracy shows how well the model recovers that rule, not real-world prediction skill.

## Features

- **Random Forest prediction** of flood-area Priority (Low / Medium / High / Critical) and Severity (Low / Moderate / Severe)
- **Three role-based portals:** Admin, Rescue Team and Relief Team
- **Real-time notifications** between portals using Flask-SocketIO
- **Automated pipeline:** simulated flood feed, then model prediction, then instant Rescue Team alert (Admin can switch auto-dispatch off)
- **9-step operation tracking** from detection to relief completion
- **Relief inventory management** that stops distribution from exceeding stock or pending need
- **Guarded status transitions** that reject out-of-order or duplicate actions (HTTP 409)
- **Admin dashboard** with live district feed and model performance charts (Chart.js)

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask, Flask-SocketIO |
| Database | SQLite |
| Machine Learning | scikit-learn (Random Forest), pandas, NumPy, Joblib |
| Frontend | HTML, CSS, JavaScript, Bootstrap, Chart.js, Socket.IO |
| Data | Kerala flood dataset (`data/Kerala.xlsx`, 1,204 areas) |

## Workflow

```
Flood detected / entered by Admin
        -> Random Forest predicts Priority + Severity
        -> Rescue Team notified
        -> Rescue accepts and goes for rescue (Rescue in Progress)
        -> Rescue completed, people secured (people count + safe location required)
        -> Relief support requested
        -> Relief Team accepts request
        -> Relief provided / marked completed
        -> Admin views the 9-step Operation Tracking timeline
```

## Machine Learning

- **Models:** two Random Forest classifiers (Priority and Severity)
- **Input features (10):** rainfall, water level, flood depth, duration, population affected, houses affected, road status, distance to relief centre, past flood frequency, vulnerable population ratio
- **Training:** median imputation, stratified 80/20 split (seed 42), 5-fold grid search on macro-F1
- **Saved with Joblib** and loaded, never retrained, at prediction time

| Model | Accuracy | Macro F1 |
|---|---|---|
| Priority | 87.1% | 85.5% |
| Severity | 93.0% | 93.0% |

**Labels:** The supplied workbook has no Priority or Severity column, so labels are derived in `ml/labeling.py` using a weighted scoring rule. The weights are assumptions. Edit `ml/labeling.py` or supply real labels, then retrain.

## Getting Started

### 1. Clone and install

```bash
git clone https://github.com/PriyankamaryJ/flood-relief-system.git
cd flood-relief-system

python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # Linux / macOS

pip install -r requirements.txt
```

### 2. Train the model (optional)

A trained model is included. To retrain on `data/Kerala.xlsx`:

```bash
python -m ml.train_model
```

### 3. Run the app

```bash
python app.py
```

Open **http://127.0.0.1:5000** and choose a portal. The database (`flood_relief.db`) is created on first start with demo operations.

### 4. Run the tests

```bash
python -m tests.test_workflow
```

## Demo Logins

| Role | Portal | Username | Password |
|---|---|---|---|
| Admin | `/admin/login` | `admin` | `Admin@123` |
| Rescue Team | `/rescue/login` | `rescue1` | `Rescue@123` |
| Relief Team | `/relief/login` | `relief1` | `Relief@123` |

These are demo credentials only. Change them before any real use:

```bash
python manage.py set-password admin
python manage.py add-user rescue2 rescue
```

For real use, set a fixed session key: `set SECRET_KEY=your-long-random-string` (Windows) or `export SECRET_KEY=...` (Linux/macOS).

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `SECRET_KEY` | random per start | Flask session key |
| `DEMO_SEED` | `1` | Set `0` to skip pre-loading 36 demo operations |
| `LIVE_FEED` | `1` | Set `0` to disable the simulated district feed |

## Project Structure

```
flood_relief/
├── app.py            # Routes, API, Socket.IO
├── db.py             # SQLite schema and sample data
├── manage.py         # CLI: add users, reset operations
├── sim.py            # Simulated live district feed
├── ml/               # Labeling, training, prediction
├── model/            # Trained model and metrics.json
├── data/             # Kerala.xlsx dataset
├── templates/        # HTML templates
├── static/           # CSS and JavaScript
└── tests/            # End-to-end workflow test
```

## Limitations

- The live feed is **simulated** (random variation around dataset statistics) and labelled as such in the UI. To use real data, replace the `_tick` logic in `sim.py` with a source such as IMD, India-WRIS or SDMA.
- Starting stock in `db.py` is demo data.
- The UI loads Bootstrap, Chart.js and Socket.IO from a CDN, so an internet connection is needed.

## Author

**Priyanka Mary J**, B.Tech Artificial Intelligence and Data Science, CARE College of Engineering, Trichy
GitHub: [@PriyankamaryJ](https://github.com/PriyankamaryJ)
