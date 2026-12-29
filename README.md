# 🚕 FareWise: the right price, before the ride

A complete web application that runs **on your own computer, without internet**, from the database to the model.
In a VTC app (ride-hailing) in Algiers, the passenger sees a price **before** the ride, and the driver is paid what the
**meter** says at the end (distance, minutes in traffic, demand). Shown too low, the driver loses money and refuses
rides; too high, the passenger cancels. FareWise estimates the **price of the meter** before each ride and the **price
to show** to the passenger.

> **Starter kit** of a student project (Advanced Programming, ING3 Data Science, Université Blida 1).
> The app works, and the **data science is your job** (sections 3 and 4). **All the data are simulated: no real
> driver, no real passenger.**

![City this morning](docs/city.png)

---

## 1 · What you see

The app has 3 parts, which are also the 3 parts of your presentation: **the demo** (the city), **the problem**
(the challenge), **the answers** (insights).

| Part | Page | What it does |
|---|---|---|
| 🎬 The city | **City this morning** | a plan of Algiers with the requests of this morning, and the list of rides: old tariff, estimate, price shown |
| | **Price a ride** | choose a ride → the estimated meter price, a range, the price shown, and the same route really driven (by hour) |
| | **What if?** | one ride: move the hour slider; the price over the day (dry and rainy), and with rain, demand, Friday, comfort car |
| ❓ The problem | **The challenge** | the problem, your mission, the 4 questions, the rules, your data, your 3 weeks |
| 💡 The answers | **Insights** | the 4 answers with charts (Q1 is an example, **Q2–Q4 are yours**) + the table of your models on the test months |

| | |
|---|---|
| ![Price a ride](docs/price.png) | ![What if?](docs/whatif.png) |
| ![The challenge](docs/challenge.png) | ![Insights](docs/insights.png) |

The demo "today" is fixed at **Wednesday 2 December 2026** (a rainy morning), so every team works with the same data and
gets the same numbers.

## 3 · The challenge

### The problem
Today the estimate is a **placeholder**: the old fixed tariff *"150 DA + 50 DA per km"*. It ignores the hour, the
traffic, the rain, the demand, the airport, the night and the car. On the recent rides it is wrong by **about 35 %**,
and it is below the meter on almost every ride: the drivers are underpaid.

### Your question
*Before each ride: how much will the meter say?*

| | |
|---|---|
| One row | one ride |
| Target | `fare_da` (the price of the meter, DA → **regression**) |
| When | when the ride is ordered: use only the **zones, the planned distance, the hour, the day, the rain, the demand and the car** |
| Decision | the price shown to the passenger = estimate × MARGIN |
| Success | ✅ your model's **error is smaller** than the baseline *"median price per km of the hour"*<br>✅ your price shown **balances** the drivers underpaid and the passengers overcharged |

### Your data (folder `data/`, also in PostgreSQL)

| File | One row = | Columns |
|---|---|---|
| `rides.csv` | one ride of the last 2 years (Jan 2025 → Dec 2026) | ride_id, day, weekday, pickup_zone, dropoff_zone, distance_km (planned), hour, rain, requests_nearby, drivers_nearby, car, duration_min, wait_min, rating, tip_da, fare_da |
| `requests.csv` | one ride requested this morning (7h–10h) | the same, without duration_min, wait_min, rating, tip_da, fare_da |
| `zones.csv` | one of the 12 zones of Algiers | zone, x_km, y_km (position on a plan, in km) |

Read these before you start:
- **Never use** `duration_min`, `wait_min`, `rating` or `tip_da` as features: they are known only **after** the ride.
  The duration explains the meter very well… but nobody knows it before.
- **Like real data, it must be cleaned:** some fares are typed in centimes (100 × too big), some distances are 0 (the
  GPS was lost), pickup zones are typed in many ways, some rain values are empty, some rides are duplicated.
- **Demand matters:** `requests_nearby / drivers_nearby` > 1 means more passengers than free drivers: the price goes up.

## 5 · How it is built (you do not need to change it)

```
Browser (HTML/CSS/JS, no internet)  ──►  FastAPI (Python)  ──►  PostgreSQL
   city · price · what if            /api/...  + the model       the tables
   challenge · insights (SVG charts)      (pandas, scikit-learn)
        └──────────────── 2 Docker containers: api + db ────────────────┘
```

```
farewise/
├── docker-compose.yml        the 2 containers (db = PostgreSQL, api = FastAPI)
├── data/                     the CSV files (loaded into PostgreSQL at the first start)
├── api/
│   ├── Dockerfile            Python image + libraries
│   ├── requirements.txt
│   ├── app/
│   │   ├── ml.py             ⭐ YOUR JOB: cleaning, features, baseline, model, price margin
│   │   ├── insights.py       ⭐ YOUR JOB: the answers of the Insights page (Q2–Q4)
│   │   ├── main.py           the API routes + serves the web pages
│   │   ├── core.py           database, first loading of the data, login and roles
│   │   └── security.py       password hashing, signed session cookie
│   └── tests/                unit tests + API tests (pytest)
├── web/                      login, city, price, whatif, challenge, insights (.html) + core.js (charts) + kit.js + CSS
└── docs/                     screenshots + capture.mjs (takes them again: node docs/capture.mjs docs/shots)
```

**Database** (PostgreSQL): `rides`, `requests`, `zones`, `estimates` (estimate and price shown for this morning's requests),
`users` (username, password hash, role).
