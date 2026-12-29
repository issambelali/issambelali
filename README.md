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

##  · What you see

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



##  · How it is built 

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
