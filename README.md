<div align="center">

<img src="assets/datascope-banner.svg" alt="DataScope — make sense of your data" width="100%" />

### Turn a spreadsheet into clear, useful insights.

Upload a CSV or Excel file to explore its structure, find data-quality issues, analyze patterns, and export a clean report.

<br />

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![File formats](https://img.shields.io/badge/CSV-XLSX%20%7C%20XLS-6C4AB6?style=for-the-badge)
![Upload limit](https://img.shields.io/badge/Upload%20limit-200%20MB-168C79?style=for-the-badge)

<br />

[Features](#-what-you-can-do) · [Get started](#-get-started) · [Sample data](#-try-it-with-sample-data) · [Deployment](#-deploy-on-render)

</div>

---

## ✨ What you can do

| Explore | Get useful answers |
| --- | --- |
| **Dataset overview** | Row and column counts, missing values, blank cells, duplicate rows, and file details. |
| **Data preview** | Search the dataset, browse rows, and inspect column information. |
| **Data quality** | See missing and blank values, duplicates, detected types, and unique-value counts. |
| **Quick analysis** | Review descriptive statistics, common categories, and monthly trends. |
| **Visualizations** | Compare values with interactive charts and inspect numeric relationships. |
| **Correlation** | Explore how numeric columns move together in a heatmap and table. |
| **Downloads** | Export the dataset, a quality report, or a multi-sheet Excel workbook. |

### From upload to report

```mermaid
flowchart LR
    A[CSV / XLSX / XLS] --> B[Preview]
    B --> C[Quality checks]
    C --> D[Statistics and charts]
    D --> E[CSV or Excel reports]
```

## 🚀 Get started

### Requirements

- Windows
- [Python 3.10 or newer](https://www.python.org/downloads/)
- Internet access for the first install

### Start with one click

1. Download or clone this repository.
2. If it came as a ZIP, extract it into a normal folder.
3. Double-click **`START_DATASCOPE.bat`**.
4. When it opens, go to [http://localhost:8501](http://localhost:8501).

The first launch installs the required Python packages. If startup fails, run **`DIAGNOSE.bat`** to check the setup.

### Or run it from a terminal

```bash
python -m venv .venv
```

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
streamlit run app.py
```

## 🧪 Try it with sample data

Start by uploading **`sample_data/sample_sales.csv`**. For a larger test, use **`sample_dataset_for_testing.csv`**. Both include numeric and category fields for trying the preview, quality checks, analysis, charts, and downloads.

## ☁️ Deploy on Render

Create a **Python Web Service** connected to this GitHub repository and use:

| Render setting | Value |
| --- | --- |
| Root directory | Leave blank |
| Build command | `pip install -r requirements.txt` |
| Start command | `streamlit run app.py --server.address 0.0.0.0 --server.port $PORT` |

Render shows the deploy status and build logs in the service’s **Deploys** page.

## 🧰 Project contents

```text
DataScope/
├── app.py                          # Streamlit UI and dataset analysis
├── requirements.txt                # Python dependencies
├── START_DATASCOPE.bat             # Install dependencies and launch on Windows
├── DIAGNOSE.bat                    # Check Python and Streamlit setup
├── .streamlit/config.toml          # Theme and 200 MB upload setting
├── sample_data/sample_sales.csv    # Small sample dataset
├── sample_dataset_for_testing.csv  # Larger test dataset
└── assets/datascope-banner.svg     # README banner
```

## 📦 Supported files and exports

- **Upload:** CSV, XLSX, and XLS; maximum file size **200 MB**.
- **CSV export:** full dataset and data-quality report.
- **Excel export:** Data, Quality Report, and Overview sheets.
- **Safety:** formula-like text is prefixed with an apostrophe in downloads.

## 📝 Data notes

- Empty input cells count as missing; text containing only spaces counts as blank.
- Recognizable date columns can be grouped into monthly totals. Ambiguous dates are read day-first (`DD/MM`).
- Excel’s worksheet size limit can prevent a workbook export for very large datasets; CSV downloads remain available.

---

<div align="center">

Made with Python and Streamlit · **DataScope**

</div>
