# 🌦️ AI-Based Weather Advisory System

A probabilistic advisory engine that uses **Bayesian inference** to estimate weather risk from temperature, humidity and wind speed, and turns it into clear, actionable alerts.

🔗 **Live demo:** https://laxmikantrakhade.github.io/AI-Based_Weather_Advisory_System_AI_PROJECT/

---

## ✨ Features

- **Bayesian risk estimation:** computes `P(Risk | Evidence) = P(Evidence | Risk) × P(Risk) / P(Evidence)` from the three readings
- **Rule-based advisories:** detects conditions such as
  - ⛈️ Thunderstorm (high humidity + strong wind)
  - 🌧️ Heavy rain (very high humidity + cooler air)
  - 🔥 Dry heatwave (very high temperature + low humidity)
  - 🥵 Humid heat stress (high temperature + high humidity)
- **Confidence score** for every advisory, plus the rule that triggered it
- **Step-by-step calculation view** that shows how the result was reached
- **Recommended actions** for each advisory (e.g. "Stay indoors", "Carry umbrella")
- **Reading history and charts**, saved in the browser with `localStorage`
- **Export** the chart as an image
- A separate **theory page** that explains the concepts behind the system

---

## 🛠️ Tech Stack

- **JavaScript:** inference engine, advisory rules, charts
- **HTML & CSS:** user interface
- **Python:** small local web server (`app.py`)

---

## 🚀 Run Locally

**Option 1:** open `index.html` directly in your browser.

**Option 2:** use the included Python server:
```bash
python app.py
```
Then open http://127.0.0.1:8000

---

## 📁 Files

| File | Purpose |
|---|---|
| `index.html` | Main app: inputs, advisory output, calculation flow, history and charts |
| `theory.html` | Theory behind the system |
| `app.py` | Minimal Python HTTP server for local use |
| `REPORT.pdf` | Project report |

---

## 👤 Author

**Laxmikant Rakhade** · [LinkedIn](https://www.linkedin.com/in/laxmikant-rakhade2006/) · [GitHub](https://github.com/LaxmikantRakhade)
