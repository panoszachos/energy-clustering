# Power Consumption Clustering

This project explores household power consumption patterns and groups households into usage-based clusters.

## Created by

- Konstantinos Xenoktistakis
- Dimosthenis Gkitzenas
- Panos Zachos

## Project Structure

```text
.
├── data/
│   ├── raw/                  # Original input data
│   └── processed/            # Generated clustering outputs
├── docs/                     # Notes, reports, and supporting documentation
├── notebooks/                # Jupyter notebooks
├── outputs/                  # Exported plots, models, or reports
├── src/                      # Reusable Python code
├── README.md
├── requirements.txt
└── .gitignore
```

## Data

- `data/raw/household_energy_consumption.csv`: household-level daily consumption records.
- `data/processed/house_cluster.csv`: processed household features with cluster assignments.

The raw dataset includes household IDs, dates, energy consumption, household size, average temperature, AC ownership, and peak-hours usage.

## Notebook

Run the analysis from:

```text
notebooks/power_consumption_clustering.ipynb
```

The notebook loads the raw dataset, aggregates household-level features, scales the data, applies clustering methods, and saves the clustered output to `data/processed/house_cluster.csv`.

## Presentation

The project presentation is available at `docs/Electricity_Consumption_Clustering.pptx`.

## Setup

Create and activate a virtual environment, then install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter notebook
```
