<div align="center">

# 📊 DataScope

### Clear insights from every dataset.

Upload a CSV or Excel file. Preview it, check its quality, explore the numbers, and build charts—all in one place.

![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/App-Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![CSV · XLSX · XLS](https://img.shields.io/badge/Files-CSV%20%7C%20XLSX%20%7C%20XLS-6C4AB6)

</div>

---

## 🧭 Contents

- [What DataScope does](#-what-datascope-does)
- [Get started on Windows](#-get-started-on-windows)
- [Try the sample data](#-try-the-sample-data)
- [Project files](#-project-files)
- [Analysis and downloads](#-analysis-and-downloads)
- [Notes](#-notes)

## ✨ What DataScope does

| Section | What you can explore |
| --- | --- |
| **Dataset overview** | Rows, columns, missing values, blank cells, duplicates, and file details |
| **Data preview** | Search your data and inspect rows and columns |
| **Data quality** | Review missing values, blank cells, duplicates, and column-level checks |
| **Quick analysis** | Summaries for numeric and category columns, plus changes over time |
| **Visualizations** | Interactive charts for comparing values and spotting patterns |
| **Correlation** | See how numeric columns move in relation to one another |
| **Download reports** | Export your dataset, a quality report, or an Excel workbook |

## 🚀 Get started on Windows

### You’ll need

- Windows
- [Python 3.10 or newer](https://www.python.org/downloads/)
- An internet connection for the first launch, so Python packages can install

### Start the app

1. If you downloaded a ZIP, extract it into a regular folder first.
2. During Python setup, select **Add python.exe to PATH**.
3. Open the project folder and double-click **`START_DATASCOPE.bat`**.
4. DataScope opens at [http://localhost:8501](http://localhost:8501).

Or start it from a terminal in the project folder:

```bash
python -m pip install -r requirements.txt
streamlit run app.py --server.port 8501
```

If the app does not start, double-click **`DIAGNOSE.bat`** to check the Python and Streamlit setup.

## 🧪 Try the sample data

Upload **`sample_data/sample_sales.csv`** to explore a dataset with numeric and text columns. Use it to try the preview, quality checks, charts, correlation view, and downloads.

## 📁 Project files

| File | Purpose |
| --- | --- |
| `app.py` | DataScope interface and analysis logic |
| `requirements.txt` | Python packages used by the app |
| `START_DATASCOPE.bat` | Installs dependencies and starts DataScope on Windows |
| `DIAGNOSE.bat` | Checks the local Python/Streamlit setup |
| `.streamlit/config.toml` | Theme and upload-size settings |
| `sample_data/sample_sales.csv` | Sample dataset for trying the app |

## 📥 Analysis and downloads

DataScope calculates summaries for numeric columns, shows common category values, and can group a recognized date column into monthly totals. Its charts are interactive, and the correlation view compares numeric columns.

Download options include:

- **Dataset CSV** — the dataset you uploaded
- **Quality report CSV** — quality details by column
- **Excel workbook** — Data, Quality Report, and Overview sheets

## 📝 Notes

- Supported uploads: **CSV**, **XLSX**, and **XLS**. Maximum file size: **200 MB**.
- Excel support uses `openpyxl` for `.xlsx` and `xlrd` for `.xls`; these packages are listed in `requirements.txt`.
- Empty input cells count as **missing**. Text containing only spaces counts as **blank**.
- Ambiguous text dates in monthly trends are interpreted day-first (`DD/MM`).
- Excel worksheet limits can prevent exporting very large datasets. CSV downloads remain available.
- Formula-like text is prefixed with an apostrophe in exports for spreadsheet safety.
