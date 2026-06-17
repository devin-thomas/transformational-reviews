# Transformational Reviews: Amazon Electronics Analysis

A completed data analysis notebook for the Amazon Reviews project from Udacity's Beginner Python PCEP Certification Prep course, part of the AI Programming with Python Nanodegree.

Completed by Devin Thomas on February 12, 2026.

## Project Overview

This project uses Python, pandas, seaborn, and matplotlib to explore sampled Amazon Reviews 2023 Electronics data. The notebook streams small review and product metadata samples from Hugging Face, transforms them into pandas DataFrames, filters for highly rated products with available prices, and exports the prepared results for downstream analysis.

The final workflow demonstrates:

- Loading streamed datasets with the Hugging Face `datasets` library
- Inspecting and transforming DataFrames with pandas
- Handling missing or non-numeric price values
- Filtering products by title, price availability, and average rating
- Exporting cleaned results to CSV and parquet
- Visualizing price distributions and rating-versus-price patterns
- Capturing written reflection responses from the course project

## Repository Structure

```text
.
|-- data/
|   |-- top_products.csv
|   `-- top_products.parquet
|-- notebooks/
|   `-- amazon_reviews_analysis.ipynb
|-- reports/
|   `-- reflection_answers.txt
|-- LICENSE.txt
|-- README.md
|-- requirements.txt
`-- .gitignore
```

## Data Source

The notebook samples from the `McAuley-Lab/Amazon-Reviews-2023` dataset on Hugging Face, using the Electronics review and metadata configurations:

- `raw_review_Electronics`
- `raw_meta_Electronics`

The checked-in files in `data/` are derived outputs from the completed notebook, not full copies of the original dataset.

## Getting Started

Create a virtual environment and install the project dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Launch Jupyter and open the notebook:

```powershell
jupyter notebook notebooks/amazon_reviews_analysis.ipynb
```

To reproduce the exported files, run the notebook from top to bottom. The notebook includes a few interactive reflection prompts; answer those prompts when they appear.

## Outputs

- `data/top_products.csv`: cleaned product list for easy review and spreadsheet use
- `data/top_products.parquet`: the same cleaned output in parquet format
- `reports/reflection_answers.txt`: completed project reflection responses

## Notes

This repository is a portfolio presentation of completed coursework. Udacity-provided educational content remains subject to the terms in `LICENSE.txt`; dataset ownership and usage terms remain with the original dataset providers. This project is not affiliated with or endorsed by Udacity, Amazon, or Hugging Face.
