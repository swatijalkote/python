# Exploratory Data Analysis on Superstore Sales Data

This project performs an end-to-end EDA on a Superstore sales dataset using Python and popular data science libraries.

## Project Structure

- `main.py` – entry point for the application
- `src/eda_pipeline.py` – data loading, cleaning, analysis, and visualization logic
- `data/raw/` – place your dataset here
- `outputs/charts/` – generated charts are saved here

## Features

- Load the dataset and display the first 10 rows
- Show dataset shape, column names, and basic info
- Check and handle missing data
- Detect and remove duplicate rows
- Convert date columns to datetime format where needed
- Create bar charts, scatter plots, histograms, heatmaps, and boxplots
- Save summary statistics and charts to the output folder

## Quick Start

1. Install dependencies:

```bash
pip install -r requirements.txt
```

2. Put your dataset in `data/raw/`.

3. Run the project:

```bash
python main.py
```

You can also specify a custom file path:

```bash
python main.py --data "data/raw/your_dataset.csv"
```

## Default Sample Dataset

A sample dataset file is already included at:

```text
data/raw/SampleSuperstore.csv
```

This allows the project to run immediately without downloading external data.

## Output

Charts and summary statistics are saved to:

```text
outputs/charts/
```
