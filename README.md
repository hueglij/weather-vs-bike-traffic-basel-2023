![Header](images/header.png)

# Weather vs. Bike Traffic in Basel 2023

> **Note:** This project was originally created during the early days of my data science studies and published to GitHub at a later point in time. It represents one of my first hands-on projects combining NoSQL databases, public API data, and data analysis in Python.

---

## About the Project

Inspired by a discussion at work about whether weather actually affects how many people cycle, this project analyzes bike traffic data across Basel in 2023 and correlates it with local weather data.

The canton of Basel-Stadt provides a variety of open datasets via a public API. This project combines two of them:

- **[Traffic Count Data for Bikes and Pedestrians](https://data.bs.ch/explore/dataset/100013/table/?sort=datetimefrom)** — hourly cyclist counts at 4 measurement points
- **[Regional Weather Data](https://data.bs.ch/explore/dataset/100254/table/?disjunctive.jahr&sort=date)** — daily weather metrics (temperature, rain, snow, sunshine)

The data is fetched via API, stored in a local **MongoDB** database, and analyzed using an ELT (Extract, Load, Transform) pipeline inside a Jupyter Notebook.

### Key findings
- Bike traffic peaks in summer and drops in winter, largely driven by temperature
- Two clear rush-hour peaks appear at 07:00–08:00 and 17:00, matching typical Swiss working hours
- On warmer days (10–25°C), rainy days consistently show fewer cyclists than dry days
- July and August see a noticeable dip across all sites, likely due to summer holidays

---

## Data Model

The project uses an embedded MongoDB document model. Weather data is nested directly inside each bike record (one-to-many relationship), creating a single `combined` collection for all analyses.

![Data Model](images/class_diagramm.png)

Three collections are used in total:

| Collection  | Description                                      |
|-------------|--------------------------------------------------|
| `weather`   | Raw daily weather records from the API           |
| `bike_data` | Raw hourly bike counts per site and direction    |
| `combined`  | Transformed & nested documents used for analysis |

---

## Prerequisites

### Python
Python **3.11** or higher is recommended.

### MongoDB (required — local instance)
This project stores all data in a **local MongoDB instance**. You must have MongoDB installed and running before executing the notebook.

- Download: [https://www.mongodb.com/try/download/community](https://www.mongodb.com/try/download/community)
- The notebook connects to: `localhost:27017`
- Database name: `bike_weather_basel`

No authentication is configured — a default local MongoDB installation works out of the box.

> **Every time you run the notebook from the top, existing collections are dropped and rebuilt from the API.** This is intentional — the notebook is designed to be re-run cleanly.

---

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/Weather_vs_Bike_Traffic_Basel_2023.git
cd Weather_vs_Bike_Traffic_Basel_2023
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

- **Windows (PowerShell):** `.\venv\Scripts\Activate.ps1`
- **Windows (Git Bash):** `source venv/Scripts/activate`
- **macOS / Linux:** `source venv/bin/activate`

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Register the venv as a Jupyter kernel

```bash
pip install ipykernel
python -m ipykernel install --user --name=venv --display-name "Python (venv)"
```

### 5. Start Jupyter and select the kernel

```bash
jupyter notebook
```

Open `weather_vs_bike_traffic_basel_2023.ipynb` and select the kernel **"Python (venv)"** from the kernel menu.

---

## Project Structure

```
Weather_vs_Bike_Traffic_Basel_2023/
├── images/
│   ├── header.png
│   ├── bike.png
│   └── class_diagramm.png
├── weather_vs_bike_traffic_basel_2023.ipynb   # Main notebook
├── weather_vs_bike_traffic_basel_2023.pdf     # Exported PDF
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Dependencies

| Package      | Purpose                        |
|--------------|--------------------------------|
| `pymongo`    | MongoDB connection & queries   |
| `dnspython`  | Required by pymongo            |
| `pandas`     | Data manipulation & display    |
| `matplotlib` | Plotting                       |
| `seaborn`    | Statistical visualizations     |
| `folium`     | Interactive map of sites       |
| `requests`   | API calls to data.bs.ch        |

---

## Data Sources

All data is publicly available from the canton of Basel-Stadt:

- Bike traffic: [data.bs.ch — Dataset 100013](https://data.bs.ch/explore/dataset/100013)
- Weather: [data.bs.ch — Dataset 100254](https://data.bs.ch/explore/dataset/100254)

---

## Context

This was created as the semester project for the module **BDL — NoSQL Lab with Python & MongoDB** at **HSLU (Hochschule Luzern)**, during the early stages of my studies. It was published to GitHub at a later point in time.

The focus of the module was on learning:

- How to work with public REST APIs and handle pagination
- Storing and querying data in MongoDB
- Designing embedded document models
- Building aggregation pipelines for analysis
- Combining data from multiple sources in a Jupyter Notebook workflow
