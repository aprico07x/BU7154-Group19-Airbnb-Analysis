# BU7154 Group 19 | Airbnb in Barcelona and San Diego

We compare review counts across two markets and examine Superhost status, amenities, relative prices and guest ratings. Reviews are a proxy for stays.

## Reproduce the analysis

Download and extract the repository. Open a terminal in the folder containing all three notebooks. In a Python environment, run `python -m pip install -r requirements.txt` and then `python -m jupyterlab`. Select the same environment for each notebook.

Run all cells in each notebook in the order below, using a fresh kernel for each. Keep the default settings, including `USE_RAW = False` in both city notebooks.

1. `BU7154_Group19_Barcelona.ipynb`
2. `BU7154_Group19_San_Diego.ipynb`
3. `BU7154_Group19_Extended_Analysis.ipynb`

The first two notebooks use embedded records and create city folders under `outputs/`. The third reads the model data and review records from both folders and writes tables and a figure under `extended_results/`. The consolidated workbook is `Group19_Extended_Tables.xlsx`. Rerunning the notebooks can overwrite generated outputs.

The optional raw-data and translation workflows require additional inputs and packages described in the city notebooks. The dependency list covers the default analysis only.
