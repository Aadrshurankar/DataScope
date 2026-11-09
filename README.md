# 📊 DataScope

### Clear insights from every dataset.

DataScope is a simple dataset explorer. Upload a CSV or Excel file to preview its contents, check data quality, explore basic statistics, create charts, and download reports.

---

## ✨ What you can do

| Explore | Includes |
| --- | --- |
| **Dataset overview** | Row and column counts, missing values, blank cells, duplicate rows, and file details |
| **Data preview** | Search the dataset, choose how many rows to show, and inspect columns |
| **Data quality** | Find missing values, whitespace-only cells, duplicates, and column types |
| **Quick analysis** | View totals, averages, smallest and largest values, and common categories |
| **Visualizations** | Build charts to compare values and spot patterns |
| **Correlation** | Compare relationships between numeric columns |
| **Downloads** | Export the dataset, a quality report, or an Excel workbook |

## 🚀 Run the Streamlit app on Windows

### Quick start

1. Install [Python 3.10 or newer](https://www.python.org/downloads/). During setup, enable **Add Python to PATH**.
2. Open the project folder.
3. Double-click **`START_DATASCOPE.bat`**. The first launch installs the required packages and needs an internet connection.
4. Open [http://localhost:8501](http://localhost:8501) if the browser does not open automatically.

### Run it manually

From the project folder, run:

```bash
python -m pip install -r requirements.txt
streamlit run app.py --server.port 8501
```

To check the local Python and Streamlit setup, run **`DIAGNOSE.bat`**.

## 🧪 Try a sample dataset

Upload either sample file from the project folder:

- **`sample_data/sample_sales.csv`** — a small example for a quick walkthrough.
- **`sample_dataset_for_testing.csv`** — a larger test file with multiple data types and quality cases.

## 🌐 Netlify version

The static web version is in **`netlify/`**. The included **`netlify.toml`** sets that folder as the publish directory. In Netlify, deploy the project with the repository’s base directory left at the project root; Netlify will publish the `netlify/` folder.

The Streamlit app and static web version are separate ways to run DataScope. The Python/Streamlit version runs locally; the Netlify version is the browser-based static site.

## 📁 Project files

| File or folder | Purpose |
| --- | --- |
| `app.py` | Streamlit interface and dataset analysis |
| `requirements.txt` | Python dependencies |
| `.streamlit/config.toml` | App theme and upload-size configuration |
| `START_DATASCOPE.bat` | Installs dependencies and starts the app on Windows |
| `DIAGNOSE.bat` | Checks the local Python/Streamlit setup |
| `sample_data/` | Small example dataset |
| `sample_dataset_for_testing.csv` | Larger test dataset |
| `netlify/` | Static HTML, CSS, and JavaScript site |
| `netlify.toml` | Netlify publish configuration |

## 📝 Notes

- CSV, XLSX, and XLS files are supported. The configured upload limit is **200 MB**.
- Excel support uses `openpyxl` for XLSX files and `xlrd` for XLS files; both are listed in `requirements.txt`.
- Empty cells count as missing. Text cells containing only spaces count as blank.
- Ambiguous text dates in monthly trend analysis are read day-first (`DD/MM`).
- Excel exports contain **Data**, **Quality Report**, and **Overview** sheets. Excel worksheet size limits can prevent exporting very large datasets; CSV export remains available.
- Formula-like text is escaped in exports for spreadsheet safety.
