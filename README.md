# 🎮 Video Game Sales -- Business Intelligence Project

An end-to-end Business Intelligence project focused on analyzing the
global video game market through **Python-based ETL and data quality
analysis** and an **interactive Power BI dashboard**.

The project explores video game releases and sales across time,
platforms, genres, publishers, and geographic regions. It transforms the
raw dataset into a cleaned dataset that can be used for business
analysis and decision-making.

## 📊 Dashboard Preview

The Power BI report is organized into three analytical pages.

### 1. Global Sales Overview

![Global Sales Overview](powerbi/images/overview.png)

Provides a high-level view of the video game market, including: - Total
games, game releases, global sales, and average sales per release. -
Global sales trends by release year. - Top-selling games and publishers
by number of releases. - Sales distribution by region. - Sales
performance by platform and game genre.

### 2. Platform & Genre Analysis

![Platform and Genre Analysis](powerbi/images/platform-genre.png)

Explores market performance across gaming platforms and genres: - Global
sales by platform. - Number of game releases by platform. - Global sales
distribution by genre. - Average sales per genre.

### 3. Regional Market Analysis

![Regional Market Analysis](powerbi/images/regional-analysis.png)

Compares video game sales across the main geographic markets: - Global
sales by region. - Regional sales by genre. - Regional contribution to
total sales. - Platform performance across regions.

## 🎯 Project Objectives

-   Build a reproducible ETL workflow using Python.
-   Audit the raw dataset and assess its data quality before
    transformation.
-   Clean and prepare the data for analytical use.
-   Explore sales performance over time and across market segments.
-   Design a Power BI report that translates the analysis into clear
    business insights.

## 🧰 Tools & Technologies

  -----------------------------------------------------------------------
  Tool                                Purpose
  ----------------------------------- -----------------------------------
  Python                              Data preparation and ETL

  Pandas                              Data manipulation and cleaning

  NumPy                               Numerical operations

  Jupyter Notebook / Google Colab     Data exploration, quality audit,
                                      and ETL documentation

  Power BI Desktop                    Interactive data visualization and
                                      reporting

  CSV                                 Raw and processed data storage
  -----------------------------------------------------------------------

## 📁 Project Structure

``` text
Video-Game-Sales-BI/
│
├── data/
│   ├── raw/
│   │   └── vgsales.csv
│   └── processed/
│       └── vgsales_cleaned.csv
│
├── notebooks/
│   └── Video_Game_Sales.ipynb
│
├── powerbi/
│   ├── Data_viz.pbix
│   ├── Data_viz.pdf
│   └── images/
│       ├── overview.png
│       ├── platform-genre.png
│       └── regional-analysis.png
│
├── .gitignore
├── requirements.txt
└── README.md
```

## ⚙️ ETL Workflow

The notebook documents the data preparation process:

1.  **Data ingestion** -- load the raw video game sales dataset.
2.  **Data quality assessment** -- inspect the dataset and identify
    quality issues.
3.  **Data cleaning** -- prepare the data for reliable analysis.
4.  **Data transformation** -- create the processed dataset.
5.  **Data export** -- save the cleaned data to
    `data/processed/vgsales_cleaned.csv`.
6.  **Power BI reporting** -- use the processed dataset as the source
    for the dashboard.

For the detailed implementation and outputs, see
[`notebooks/Video_Game_Sales.ipynb`](notebooks/Video_Game_Sales.ipynb).

## 📈 Dashboard KPIs

The overview page displays the following KPI cards (as shown in the
current report):

  KPI                           Displayed value
  --------------------------- -----------------
  Total Games                           11.492K
  Total Game Releases                   16.597K
  Total Global Sales                     8.920K
  Average Sales per Release               0.537

*Values are reproduced from the current dashboard export. Sales figures
are displayed in millions (M) where indicated in the report.*

## 🚀 Getting Started

### 1. Clone the repository

``` bash
git clone https://github.com/benameur21/Video-Game-Sales-BI.git
cd Video-Game-Sales-BI
```

### 2. Set up the Python environment

``` bash
python -m venv .venv
```

Activate the environment:

**Windows (PowerShell):**

``` powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

``` bash
source .venv/bin/activate
```

### 3. Install dependencies

``` bash
pip install -r requirements.txt
```

### 4. Run the notebook

Open `notebooks/Video_Game_Sales.ipynb` in Jupyter Notebook, JupyterLab,
or Google Colab and execute the cells in order.

### 5. Explore the Power BI report

Open `powerbi/Data_viz.pbix` with **Power BI Desktop**. The exported
report is also available as `powerbi/Data_viz.pdf` for preview.

## 💡 Business Questions Explored

-   How have global video game sales evolved over release years?
-   Which games and publishers stand out in the market?
-   Which platforms account for the highest global sales?
-   Which platforms have the largest number of releases?
-   Which genres contribute most to global sales?
-   How does average sales performance vary by genre?
-   How do North America, Europe, Japan, and other regions compare?
-   Do genre and platform performance differ across regions?

## 📌 Key Deliverables

-   Python ETL and data quality analysis notebook.
-   Raw and cleaned CSV datasets.
-   Power BI Desktop report (`.pbix`).
-   PDF export of the Power BI dashboard.

## 👩‍💻 Author

**Islem Ben Ameur**\
AI & Data Science Engineering Student



