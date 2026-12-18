##India Ka Data Viz (India District Explorer)

An interactive geospatial data visualization web application built with **Streamlit**, **Pandas**, **NumPy**, and **Plotly Express** to explore demographic, literacy, and household/economic parameters across Indian districts and states.

##Live Demo & Repository

- **GitHub Repository:** https://github.com/niteshnir444-dev/india-district-explorer
- **Streamlit Community Cloud App:** : https://india-district-explorer-ki5bznnocr8qmxfucf8j2q.streamlit.app/
---

## Project Overview

The app loads a merged district-level dataset (`india.csv`) and provides a sidebar-driven interface where users can:
1. Select **Overall India** or a specific **State** from a dropdown.
2. Choose a **Primary Parameter** (encoded by marker size, `size_max=35`).
3. Choose a **Secondary Parameter** (encoded by marker color).
4. Click **Plot Graph** to render an interactive `px.scatter_map` (`carto-positron` style) with district hover labels (`District`).

---

## Datasets & Merge Pipeline

Based on the data preparation notebook, two source datasets were merged into the working dataset (`india.csv`):

| Source Dataset | Role | Key Columns Used |
| :--- | :--- | :--- |
| `district wise centroids.csv` | Geospatial coordinates for plotting | `State`, `District`, `Latitude`, `Longitude` |
| `india-districts-census-2011.csv` | District-level Census 2011 demographics & parity metrics | `District code`, `State name`, `District name`, `Population`, `Male`, `Female`, `Literate`, `Households_with_Internet`, etc. |

### Merge & Feature Engineering Steps

1. **Inner Merge on District Name:**
   ```python
   final_df = latlong.merge(
       census, left_on='District', right_on='District name'
   ).drop(columns=['District name'])

2. Derived Indicators:   sex_ratio: round((final_df['Female'] / final_df['Male']) * 100)   literacy_rate: round((final_df['Literate'] / final_df['Population']) * 100)[cite: 10]Column Cleanup: Dropped redundant raw count columns (Male, Female, Literate) after computing ratios[cite: 10].Resulting Dataset Shape: 517 rows × 120 columns (exported/used as india.csv in the app).   Data Caveat: Because District names are matched across datasets without state-disambiguated keys, district name collisions or spelling differences across states/UTs can affect match coverage (640 rows in the raw 2011 census table vs. 517 rows in final_df)[cite: 10].Repository Structureindia-district-explorer/
├── app.py              # Streamlit application & Plotly scatter_map logic
├── india.csv           # Merged district-level dataset with coordinates
├── requirements.txt    # Python dependencies for local & Streamlit Cloud builds
└── README.md           # Project documentation
Local Setup & RunClone the repository:Bashgit clone [https://github.com/niteshnir444-dev/india-district-explorer.git](https://github.com/niteshnir444-dev/india-district-explorer.git)
cd india-district-explorer
Install dependencies:Bashpip install -r requirements.txt
Typical requirements.txt:Plaintextstreamlit
numpy
pandas
plotly
Run the Streamlit app:Bashstreamlit run app.py
Open http://localhost:8501 in your browser.Deploying to Streamlit Community CloudPush app.py, india.csv, requirements.txt, and README.md to the main branch of niteshnir444-dev/india-district-explorer.Sign in to https://share.streamlit.io with GitHub.   Click Create app, select:   Repository: niteshnir444-dev/india-district-explorerBranch: mainMain file path: app.pyClick Deploy, then copy the generated *.streamlit.app URL into the Live Demo & Repository section above.
### Quick note on your other CSVs
The notebook references `district wise centroids.csv` and `india-dis
