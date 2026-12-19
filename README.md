[intro_to_data_science_readme.md](https://github.com/user-attachments/files/36586212/intro_to_data_science_readme.md)
# Introduction to Data Science (2025–2026)

> **A Comprehensive R-Based Data Science Portfolio Covering Exploratory Data Analysis, Relational Data Modeling, and Domain-Specific Case Studies in Publishing and Motorsport Analytics.**

**Course / Term:** Introduction to Data Science — Academic Year 2025–2026

**Primary Language & Environment:** R / RStudio (`.R`, `.Rproj`)

## Abstract

Modern data science relies on reproducible workflows that transform raw, multi-table datasets into actionable insights. This repository documents the coursework, scripts, and applied analytical projects completed for **Introduction to Data Science (2025–2026)**. Implemented entirely in **R**, the repository is organized around foundational programming exercises (`Codes.R`) and two end-to-end analytical case studies:

1. **Bookshop Trends (`Bookshop-Trends/`):** An analysis of cleaned publishing and book-market data (`books_clean.csv`) to uncover catalog patterns, ratings, and market trends.

2. **Formula 1 Data Analytics (`F1 data analytics/`):** A large-scale, multi-relational analysis spanning 14 interconnected motorsport datasets—including granular lap-time records, pit stops, qualifying sessions, and championship standings.

This document outlines the repository architecture, data schemas, analytical methodology, and instructions for reproducing all results locally in RStudio.

## Table of Contents

1. [Introduction & Objectives](#1-introduction--objectives)

2. [Repository Architecture](#2-repository-architecture)

3. [Methodology & Analytical Pipeline](#3-methodology--analytical-pipeline)

4. [Case Study I: Bookshop Trends](#4-case-study-i-bookshop-trends)

5. [Case Study II: Formula 1 Data Analytics](#5-case-study-ii-formula-1-data-analytics)

6. [Foundational Coursework (`Codes.R`)](#6-foundational-coursework-codesr)

7. [Reproducibility & Execution Guide](#7-reproducibility--execution-guide)

8. [Conclusion & Future Work](#8-conclusion--future-work)

## 1. Introduction & Objectives

The primary goal of this repository is to apply core data science principles—data ingestion, wrangling, relational joining, statistical summarization, and data visualization—to real-world datasets using the R ecosystem.

**Key Objectives:**

* Establish clean, modular RStudio project environments (`.Rproj`) to ensure path reproducibility.

* Perform exploratory data analysis (EDA) on single-table cleaned datasets (`Bookshop-Trends`).

* Handle high-volume, multi-table relational datasets requiring complex joins and aggregations (`F1 data analytics`).

* Document analytical workflows, findings, and code clearly for academic review and collaborative version control.

## 2. Repository Architecture

The repository is structured into two self-contained RStudio project directories alongside a root-level practice script:

```
Intro-To-Data-Science2526-main/
├── .gitignore
├── README.md
├── Codes.R                         # Core R exercises and data science snippets
├── Bookshop-Trends/
│   ├── Project2.Rproj              # RStudio project configuration
│   ├── Main.R                      # Primary analysis & visualization script
│   ├── Details.md                  # Project-specific notes and documentation
│   └── books_clean.csv             # Cleaned bookshop dataset
└── F1 data analytics/
    ├── Project.Rproj               # RStudio project configuration
    ├── Main.R                      # Multi-table F1 analysis script
    ├── Details.md                  # Project-specific notes and documentation
    └── datasets/                   # 14 relational CSV tables
        ├── circuits.csv
        ├── constructor_results.csv
        ├── constructor_standings.csv
        ├── constructors.csv
        ├── driver_standings.csv
        ├── drivers.csv
        ├── lap_times.csv
        ├── pit_stops.csv
        ├── qualifying.csv
        ├── races.csv
        ├── results.csv
        ├── seasons.csv
        ├── sprint_results.csv
        └── status.csv

```

> **Note:** Temporary R session files (such as `.RDataTmp`) should be excluded from version control via `.gitignore` to keep the repository lightweight.

## 3. Methodology & Analytical Pipeline

Both case studies follow a standardized four-stage data science workflow:

1. **Data Ingestion:** Loading structured `.csv` files into R data frames/tibbles within isolated `.Rproj` working directories.

2. **Data Wrangling & Integration:** Cleaning missing values, standardizing data types, and performing relational joins across primary and foreign keys (e.g., linking `driverId`, `constructorId`, and `raceId` in the F1 dataset).

3. **Exploratory Data Analysis (EDA):** Computing descriptive statistics, distributions, rankings, and longitudinal trends.

4. **Visualization & Reporting:** Generating publication-ready charts and documenting interpretations in each project's respective `Details.md`.

## 4. Case Study I: Bookshop Trends

* **Directory:** `Bookshop-Trends/`

* **Project File:** `Project2.Rproj`

* **Primary Script:** `Main.R`

* **Documentation:** `Details.md`

### Dataset Overview

The analysis operates on `books_clean.csv`, a preprocessed dataset representing bookshop inventory and market attributes. `Main.R` executes the complete exploratory pipeline—examining catalog distributions, pricing/rating trends, and category-level insights.

## 5. Case Study II: Formula 1 Data Analytics

* **Directory:** `F1 data analytics/`

* **Project File:** `Project.Rproj`

* **Primary Script:** `Main.R`

* **Documentation:** `Details.md`

### Relational Dataset Schema

The `datasets/` directory contains **14 interconnected CSV files** of historical Formula 1 data, enabling deep longitudinal analysis across drivers, constructors, circuits, and race strategies:

| Dataset File | Description |
| :--- | :--- |
| `lap_times.csv` | Granular lap-by-lap timing records for drivers across races. |
| `results.csv` | Final race classifications, points scored, and finishing times. |
| `driver_standings.csv` | Cumulative driver championship standings per race. |
| `qualifying.csv` | Qualifying session results (Q1, Q2, Q3) and grid positions. |
| `pit_stops.csv` | Pit stop durations, lap numbers, and stop counts. |
| `constructor_standings.csv` | Cumulative constructor championship standings per race. |
| `constructor_results.csv` | Constructor-level points earned per Grand Prix. |
| `races.csv` | Race calendar metadata, dates, rounds, and circuit links. |
| `drivers.csv` | Driver profiles, nationalities, and biographical metadata. |
| `sprint_results.csv` | Sprint race classifications and points. |
| `constructors.csv` | Team/constructor names and nationalities. |
| `circuits.csv` | Track locations, coordinates, and circuit metadata. |
| `seasons.csv` | Historical F1 championship seasons. |
| `status.csv` | Race completion and retirement (DNF) status lookup codes. |

## 6. Foundational Coursework (`Codes.R`)

Located in the repository root, `Codes.R` contains core R programming exercises, syntax demonstrations, and foundational data manipulation routines developed throughout the semester.

## 7. Reproducibility & Execution Guide

### Prerequisites

* **R** (version 4.0 or higher recommended)

* **RStudio** (recommended for `.Rproj` support)

* Standard R data science packages (e.g., `tidyverse`, `dplyr`, `ggplot2`, `readr` — install any missing packages referenced at the top of `Main.R`).

### Running the Projects

1. **Clone the repository:**

   ```
   git clone https://github.com/<your-username>/Intro-To-Data-Science2526.git
   cd Intro-To-Data-Science2526
   
   ```

2. **Run Bookshop Trends:**

   * Open `Bookshop-Trends/Project2.Rproj` in RStudio.

   * Open `Main.R` and run the script (`Ctrl + Shift + Enter` or click **Source**).

3. **Run Formula 1 Data Analytics:**

   * Open `F1 data analytics/Project.Rproj` in RStudio.

   * Open `Main.R` and run the script to load the 14 datasets from `datasets/` and reproduce the analysis.

## 8. Conclusion & Future Work

This repository demonstrates practical proficiency in R-based data science, progressing from single-table exploratory analysis (`Bookshop-Trends`) to multi-table relational analytics (`F1 data analytics`).
