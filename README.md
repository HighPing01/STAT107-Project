# STAT107 Project: Factors Associated With High Scoring in the NBA

## Part 1: Files and Their Roles

### Data files (CSV)

Each season has two files, one with per-game statistics and one with player
measurements. They are cleaned separately and combined by player name.

| File | Role |
|---|---|
| `23_24.csv` | 2023-24 per-game stats: games played, minutes, field goal attempts, field goal %, points, and more |
| `23_24_Height.csv` | 2023-24 player age, height, weight, and team, plus advanced stats |
| `24_25.csv`, `24_25_Height.csv` | Same two files for the 2024-25 season |
| `25_26.csv`, `25_26_Height.csv` | Same two files for the 2025-26 season |

### Code files (R scripts)

| File | Role |
|---|---|
| `00_Requirements.R` | Installs and loads all required packages. Sourced by the main Rmd. |
| `01_funct_DataCleaning.R` | Defines `height_to_cm()`, which converts heights written as "6-11" into centimeters |
| `02_funct_DataCleaning_filterelitescorers.R` | Defines `filter_elite()`, which keeps players averaging at or above a points-per-game cutoff (default 25) and sorts them from highest to lowest |
| `11_DataCleaning.R` | Reads the CSV files, keeps the columns used in the analysis, converts height to centimeters, flags elite scorers, and saves the cleaned data |

### Saved data files (RData)

| File | Role |
|---|---|
| `12_DataSaving.RData` | Cleaned height-file data (`nba`, `elite`), loaded by the Rmd so cleaning does not need to be repeated |
| `13_DataSaving_stats.RData` | Cleaned stats-file data (`stats`, `elite_stats`) |

### R Markdown files (Rmd)

| File | Role |
|---|---|
| `STAT107_Project.Rmd` | Main analysis: loads the saved data, makes the plots, runs the correlation tests and the multiple linear regression |
| `FinalReport.Rmd` | Source for the final report, containing the title, abstract, results, and discussion |

### Report and figures

| File | Role |
|---|---|
| `FinalReport.pdf` | The knitted final report |
| `Figures/` | PNG copies of every visualization. Plots 1-9 are used in the final report. |

## Part 2: How to Reproduce the Results

### Step 1: Install the packages

`00_Requirements.R` contains the installation commands and loads the
libraries.

### Step 2: Load the functions

Run these two files:

1. `01_funct_DataCleaning.R`
2. `02_funct_DataCleaning_filterelitescorers.R`

### Step 4: Clean the data

Run `11_DataCleaning.R`. This reads the CSV files, cleans them, and creates
`12_DataSaving.RData` and `13_DataSaving_stats.RData`.

### Step 5: Run the analysis

Open `STAT107_Project.Rmd` and either click **Run Current Chunk** for each
chunk in order, or click **Knit** to run everything at once. This produces the
visualizations, correlation tests, and regression results.

### Step 6: Build the final report

Open `FinalReport.Rmd` and click **Knit** to generate `FinalReport.pdf`.