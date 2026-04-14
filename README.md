# Intelligent Automated Data Analysis System (AI-EDA)

## Project Overview
This is an **Automated Machine Learning (AutoML)** and **Exploratory Data Analysis (EDA)** tool. It allows users to upload tabular data and receive a complete statistical and analytical report powered by AI, without writing a single line of code.



## Key Features
* **Smart Data Ingestion:** Supports CSV and Excel with automatic variable type detection.
* **AI-Driven Clustering:** Implements Unsupervised Learning to find natural patterns and groupings in your data.
* **Outlier Detection:** Uses advanced algorithms like **Isolation Forest** and **Z-Score** to identify anomalies.
* **Automated Visualizations:** Generates heatmaps, scatter plots, and distribution charts automatically based on the data structure.
* **Insights Generation:** Provides textual and visual summaries of correlations and statistical dependencies.

## Technical Architecture
The system is built with a modular Python architecture for high scalability:
- `data_loader.py`: Handles dynamic file ingestion.
- `preprocessing.py`: Data cleaning and feature engineering.
- `ia.py`: Core AI logic for clustering and anomaly detection.
- `analysis.py`: Statistical computations and correlation mapping.

## Tech Stack
- **Language:** Python
- **AI/ML:** Scikit-learn, NumPy
- **Data:** Pandas
- **Visualization:** Matplotlib, Seaborn
