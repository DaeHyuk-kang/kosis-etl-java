# KOSIS ETL Pipeline (Java)

## Overview

This project implements a simple **ETL (Extract–Transform–Load) pipeline** in Java that collects statistical data from the **KOSIS (Statistics Korea) Open API**, processes the raw response, and exports cleaned data into structured JSON format.

The goal of this project is to demonstrate how public API data can be automatically collected, normalized, and prepared for further analysis or visualization.

---

## Background

This pipeline collects regional indicators (crime counts and population) for a system that scores housing listings. Stale data lowers users' trust in a score, so collection is automated to run daily.

It started in May 2025 as a Python (pandas) script, scheduled with crontab at 04:00 every day, with the results visualized in Tableau. This repository is the Java implementation.

## Scheduling

The Python version was registered in crontab like this:

```
0 4 * * * /usr/bin/python3 /path/to/script.py >> /path/to/cron_log.txt 2>&1
```

To schedule the Java version the same way (keep the API key out of the repository):

```
0 4 * * * cd /path/to/kosis-etl-java && KOSIS_API_KEY=YOUR_API_KEY ./gradlew run --args="--userStatsId=YOUR_STATS_ID" >> cron_log.txt 2>&1
```

---

## Features

* Collect statistical data from the **KOSIS Open API**
* Convert raw API responses into structured JSON
* Normalize inconsistent fields and remove unnecessary data
* Export cleaned datasets for downstream analysis
* CLI-based execution for reproducible data collection

---

## Architecture

```
KOSIS API
   │
   ▼
Data Fetcher
   │
   ▼
Raw JSON Data
   │
   ▼
Data Cleaning / Normalization
   │
   ▼
Structured JSON Output
```

---

## Project Structure

```
kosis-etl-java
 ├ src
 │   └ main/java
 │        └ (ETL source code)
 │
 ├ build.gradle
 ├ README.md
 └ out
     └ cleaned-data.json
```

---

## How It Works

### 1. Extract

The program sends a request to the **KOSIS Open API** and retrieves statistical data in JSON format.

### 2. Transform

The raw response often contains unnecessary metadata and inconsistent field naming.
The transformation step:

* removes unused fields
* normalizes field names
* restructures the dataset

### 3. Load

The processed dataset is saved locally as a **clean JSON file** that can be used for analytics or visualization tools.

---

## How to Run

### 1. Set the KOSIS API Key

Before running the program, set your **KOSIS API key** as an environment variable.

Mac / Linux:

```
export KOSIS_API_KEY="YOUR_API_KEY"
```

Windows:

```
setx KOSIS_API_KEY "YOUR_API_KEY"
```

---

### 2. Provide `userStatsId`

You must provide a valid **KOSIS userStatsId** when running the program.

Run the program using Gradle:

```
./gradlew run --args="--userStatsId=YOUR_STATS_ID"
```

Example:

```
./gradlew run --args="--userStatsId=kangdh0430/135/DT_13501N_A120/2/1/20250525213809"
```

---

### 3. Output

The processed data will be saved as a JSON file in the output directory.

Example output:

```json
{
  "date": "2024",
  "region": "서울",
  "crime": 321091,
  "population": 9331828
}
```

---

## Limitations

* The pipeline assumes a consistent response structure from the KOSIS API.
* Some statistical tables may require different parameter combinations.
* Error handling for network failures can be further improved.

---

## Future Improvements

* Support multiple statistical tables
* Integrate with visualization tools (e.g., Tableau)

---

## Tech Stack

* Java
* Gradle
* REST API
* JSON Processing

---

## Author

**DaeHyuk Kang**

Computer Science & Software Engineering Student
Interested in backend systems, data pipelines, and service reliability.
