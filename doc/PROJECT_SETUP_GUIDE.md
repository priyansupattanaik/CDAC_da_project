# YouTube Trending Videos Analysis - Complete Project Setup Guide
## Step-by-Step Instructions from Scratch

> For a quick overview, see [`README.md`](../README.md) in the project root.

---

## 📁 PROJECT STRUCTURE

```
youtube-trending-analysis/
│
├── data/                          # Folder for raw CSV files
│   ├── CAvideos.csv
│   ├── DEvideos.csv
│   ├── FRvideos.csv
│   ├── GBvideos.csv
│   ├── INvideos.csv
│   ├── JPvideos.csv
│   ├── KRvideos.csv
│   ├── MXvideos.csv
│   ├── RUvideos.csv
│   └── USvideos.csv
│
├── notebooks/                     # Jupyter notebooks
│   ├── youtube_analysis.ipynb    # Main analysis notebook
│   └── youtube_analysis3.ipynb   # Extended notebook (+ correlation heatmap)
│
├── output/                        # Generated files
│   ├── youtube_cleaned.csv       # Main cleaned dataset for Power BI
│   ├── country_summary.csv       # Country aggregations
│   ├── category_summary.csv      # Category aggregations
│   ├── top_channels.csv          # Top 100 channels
│   ├── YouTube_PowerBI_Theme.json # Shared Power BI theme
│   ├── *.pbix                    # Team member dashboards
│   └── visualizations/           # EDA charts (PNG files)
│
├── doc/                           # Setup guide, member docs, presentation assets
└── README.md                      # Project documentation
```

---

## 🚀 STEP-BY-STEP EXECUTION GUIDE

### **STEP 1: Setup Your Environment**

#### Option A: Using Anaconda (Recommended)

1. **Download & Install Anaconda**
   - Go to: https://www.anaconda.com/download
   - Download for your OS (Windows/Mac/Linux)
   - Install with default settings

2. **Open Anaconda Navigator**
   - Launch Anaconda Navigator from Start Menu (Windows) or Applications (Mac)
   - Or open Anaconda Prompt/Terminal

3. **Create Project Environment**
   ```bash
   # Open Anaconda Prompt and run:
   conda create -n youtube-analysis python=3.10 pandas numpy matplotlib seaborn jupyter
   conda activate youtube-analysis
   ```

#### Option B: Using Python + pip

1. **Check Python Installation**
   ```bash
   python --version
   # Should be Python 3.8 or higher
   ```

2. **Install Required Libraries**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter notebook
   ```

---

### **STEP 2: Create Project Folder Structure**

#### On Windows:
```cmd
# Open Command Prompt and run:
cd Desktop
mkdir youtube-trending-analysis
cd youtube-trending-analysis
mkdir data
mkdir notebooks
mkdir output
mkdir output\visualizations
```

#### On Mac/Linux:
```bash
# Open Terminal and run:
cd ~/Desktop
mkdir youtube-trending-analysis
cd youtube-trending-analysis
mkdir data notebooks output output/visualizations
```

#### Using File Explorer (Windows) or Finder (Mac):
1. Go to Desktop
2. Right-click → New Folder → Name it "youtube-trending-analysis"
3. Inside, create folders: `data`, `notebooks`, `output`
4. Inside `output`, create folder: `visualizations`

---

### **STEP 3: Download Dataset Files**

**You have 10 CSV files from the uploaded data. Copy them to the `data` folder:**

1. Locate your uploaded files:
   - CAvideos.csv
   - DEvideos.csv
   - FRvideos.csv
   - GBvideos.csv
   - INvideos.csv
   - JPvideos.csv
   - KRvideos.csv
   - MXvideos.csv
   - RUvideos.csv
   - USvideos.csv

2. **Copy all files** to: `youtube-trending-analysis/data/`

3. **Verify files are present:**
   ```bash
   # In your project folder
   cd youtube-trending-analysis/data
   dir        # Windows
   ls         # Mac/Linux
   # You should see all 10 CSV files
   ```

---

### **STEP 4: Choose and Open a Jupyter Notebook**

Two notebooks are available in `notebooks/`:

| Notebook | Description |
|----------|-------------|
| `youtube_analysis.ipynb` | **Recommended for first run.** Standard pipeline: cleaning, feature engineering, EDA, CSV export. |
| `youtube_analysis3.ipynb` | Same pipeline **plus** a feature correlation heatmap (`feature_correlation_heatmap.png`). |

Both notebooks produce the same four CSV files and core visualizations. Run **only one** per session to avoid overwriting `output/`.

1. **Verify notebooks are in place:**
   ```bash
   cd youtube-trending-analysis/notebooks
   dir        # Windows
   ls         # Mac/Linux
   # You should see: youtube_analysis.ipynb and youtube_analysis3.ipynb
   ```

2. **Open your chosen notebook** (see Step 5 below).

---

### **STEP 5: Launch Jupyter Notebook**

#### Method 1: Using Anaconda Navigator
1. Open Anaconda Navigator
2. Click on "Jupyter Notebook" → Launch
3. Browser will open automatically
4. Navigate to: `Desktop/youtube-trending-analysis/notebooks/`
5. Click on `youtube_analysis.ipynb` to open

#### Method 2: Using Command Line
```bash
# Navigate to project folder
cd Desktop/youtube-trending-analysis/notebooks

# Activate environment (if using conda)
conda activate youtube-analysis

# Launch Jupyter
jupyter notebook

# Browser will open automatically
# Click on youtube_analysis.ipynb
```

---

### **STEP 6: Execute the Notebook**

**Once the notebook is open in your browser:**

#### Option A: Run All Cells at Once
1. Click **"Cell"** menu → **"Run All"**
2. Wait for all cells to execute (5-10 minutes depending on your system)
3. Watch the progress as each cell completes

#### Option B: Run Cell by Cell (Recommended for Learning)
1. Click on the first cell
2. Press **Shift + Enter** to run and move to next cell
3. Observe the output after each cell
4. Continue until all cells are executed

**What Each Section Does:**

| Section | Purpose | Time |
|---------|---------|------|
| 1-2 | Import libraries & load data | 1 min |
| 3 | Initial exploration | 30 sec |
| 4 | Data cleaning | 1 min |
| 5 | Feature engineering | 1 min |
| 6-10 | EDA with visualizations | 3-5 min |
| 11-12 | Top performers & summary | 1 min |
| 13 | **Export cleaned CSV files** | 30 sec |
| 14 | Key insights summary | 10 sec |

---

### **STEP 7: Verify Output Files**

**After notebook execution completes, check the `output` folder:**

```bash
cd youtube-trending-analysis/output
dir        # Windows
ls -lh     # Mac/Linux
```

**You should see 4 files:**
1. ✅ `youtube_cleaned.csv` (Main dataset for Power BI - ~50-80 MB)
2. ✅ `country_summary.csv` (Country aggregations - small)
3. ✅ `category_summary.csv` (Category aggregations - small)
4. ✅ `top_channels.csv` (Top 100 channels - small)

**Plus visualizations in the subfolder:**
```bash
cd visualizations
dir        # Windows
ls         # Mac/Linux
```

You should see PNG files generated during EDA:

| File | Generated by |
|------|--------------|
| `country_analysis.png` | Both notebooks |
| `category_analysis.png` | Both notebooks |
| `temporal_analysis.png` | Both notebooks |
| `engagement_analysis.png` | Both notebooks |
| `feature_correlation_heatmap.png` | `youtube_analysis3.ipynb` only |

---

### **STEP 8: Import Data into Power BI**

#### Install Power BI Desktop (if not already installed)
1. Download from: https://powerbi.microsoft.com/desktop/
2. Install with default settings
3. Launch Power BI Desktop

#### Import the Cleaned Data

**Method 1: Import Main Dataset**
1. Open Power BI Desktop
2. Click **"Get Data"** → **"Text/CSV"**
3. Navigate to: `youtube-trending-analysis/output/`
4. Select **`youtube_cleaned.csv`**
5. Click **"Load"**
6. Wait for import to complete

**Method 2: Import All Summary Tables**
1. Click **"Get Data"** → **"Text/CSV"**
2. Import each file:
   - `country_summary.csv`
   - `category_summary.csv`
   - `top_channels.csv`
3. Click **"Load"** for each

#### Verify Data Loaded
1. Check **"Fields"** pane on the right
2. You should see tables:
   - youtube_cleaned (main table)
   - country_summary
   - category_summary
   - top_channels

---

### **STEP 9: Team Power BI Dashboards**

Pre-built team dashboards are in `output/`. All five embed `youtube_cleaned.csv` in the data model.

| File | Size | Classification | Notes |
|------|------|----------------|-------|
| `PrajwalYTProj.pbix` | ~346 MB | **Full build** | Custom theme + `doc/BG.png` background |
| `PriyansuYTProj.pbix` | ~346 MB | **Full build** | Custom theme + `doc/BG.png` background |
| `PranaliYTProj.pbix` | ~172 MB | **Standard build** | Custom YouTube theme |
| `PratikYTProj.pbix` | ~172 MB | **Standard build** | Member-specific background |
| `ShubhamYTProj.pbix` | ~172 MB | **Standard build** | Member-specific background |

**Full builds** (~346 MB) contain the complete embedded data model. **Standard builds** (~172 MB) use a lighter embedded model with the same source data.

To apply the shared project theme:
1. Open any `.pbix` file in Power BI Desktop
2. Go to **View → Themes → Browse for themes**
3. Select `output/YouTube_PowerBI_Theme.json`

---

### **STEP 10: Create Power BI Dashboards** (from scratch)

**Now you can create visualizations using the cleaned data:**

#### Recommended Dashboard 1: Overview
- **Card:** Total Videos
- **Card:** Average Views
- **Card:** Average Engagement Rate
- **Map:** Views by Country
- **Bar Chart:** Top 10 Categories
- **Line Chart:** Monthly Trend

#### Recommended Dashboard 2: Country Analysis
- **Clustered Bar:** Average Views by Country
- **Line Chart:** Engagement Rate by Country
- **Table:** Country Summary (use country_summary.csv)
- **Scatter Plot:** Views vs Engagement by Country

#### Recommended Dashboard 3: Category Analysis
- **Tree Map:** Video Count by Category
- **Bar Chart:** Average Views by Category
- **Donut Chart:** Category Distribution
- **Table:** Category Stats (use category_summary.csv)

#### Recommended Dashboard 4: Temporal Insights
- **Line Chart:** Views by Day of Week (publish_day)
- **Line Chart:** Views by Hour (publish_hour)
- **Histogram:** Days to Trend Distribution
- **Calendar:** Publishing Patterns

#### Recommended Dashboard 5: Engagement Deep Dive
- **Scatter Plot:** Views vs Likes
- **Scatter Plot:** Views vs Comments
- **Histogram:** Engagement Rate Distribution
- **Comparison:** Comments Enabled vs Disabled

---

### **STEP 11: Add Filters & Interactivity**

**Add Slicers for Filtering:**
1. Click **"Visualizations"** → **"Slicer"**
2. Add these fields:
   - Country (multi-select)
   - Category (multi-select)
   - Publish Year
   - Date Range (trending_date)

**Enable Drill-Down:**
1. Select a visual
2. Click **"Format"** → Enable **"Drill mode"**
3. Set hierarchy: Country → Category → Channel

**Add Tooltips:**
1. Select any visual
2. Drag relevant fields to **"Tooltips"** section
3. Customize tooltip page for detailed info

---

## 🎯 TROUBLESHOOTING COMMON ISSUES

### Issue 1: "Module not found" error
**Solution:**
```bash
# Reinstall the package
pip install pandas numpy matplotlib seaborn
# Or using conda:
conda install pandas numpy matplotlib seaborn
```

### Issue 2: "File not found" when loading CSV
**Solution:**
- Check file path in the notebook
- Update line in Cell 2:
  ```python
  # Change from:
  df = pd.read_csv('CAvideos.csv')
  
  # To:
  df = pd.read_csv('../data/CAvideos.csv')
  ```

### Issue 3: Encoding errors when loading data
**Solution:**
- Already handled in the notebook with try-except
- Uses UTF-8 first, then fallback to Latin-1

### Issue 4: Jupyter Notebook won't start
**Solution:**
```bash
# Upgrade Jupyter
pip install --upgrade jupyter notebook

# Or reinstall
pip uninstall jupyter notebook
pip install jupyter notebook
```

### Issue 5: Power BI import fails
**Solution:**
- Check file size (shouldn't exceed 1GB)
- Verify CSV is not corrupted:
  ```python
  # In Python/Jupyter:
  import pandas as pd
  df = pd.read_csv('output/youtube_cleaned.csv')
  print(len(df))  # Should show ~300k records
  ```

### Issue 6: Visualizations not displaying in notebook
**Solution:**
```python
# Add this at the top of notebook:
%matplotlib inline
import matplotlib.pyplot as plt
plt.rcParams['figure.dpi'] = 100
```

---

## 📋 VERIFICATION CHECKLIST

Before proceeding to Power BI, verify:

- [ ] All 10 CSV files in `data/` folder
- [ ] Jupyter notebook runs without errors
- [ ] All 14 sections execute successfully
- [ ] 4 CSV files generated in `output/` folder
- [ ] `youtube_cleaned.csv` has ~300k rows
- [ ] Visualizations displayed during EDA
- [ ] No error messages in notebook
- [ ] Power BI can import the cleaned CSV
- [ ] Data types are correct in Power BI

---

## 💡 EXPECTED RESULTS

After completing all steps:

**Cleaned Dataset:**
- Records: ~306,737 rows
- Columns: ~35 columns
- Size: ~50-80 MB
- Features: engagement_rate, like_dislike_ratio, days_to_trend, category

**Key Insights:**
- Top country by views: Great Britain (5.9M avg)
- Best category: Music (6M avg views)
- Best publish day: Friday (1.86M avg)
- Best publish hour: 4-6 AM UTC
- Average engagement: 4.25%
- Average days to trend: 7.78 days

**Power BI Ready:**
- Clean data with no missing values
- Proper data types
- Aggregated summary tables
- Ready for drag-and-drop visualizations

---

## 🎓 TEAM PRESENTATION TIPS

**For Your 7-Member Team:**

1. **Member 1:** Explain project setup and data loading
2. **Member 2:** Present data cleaning process
3. **Member 3:** Showcase feature engineering (4 new features)
4. **Member 4:** Present country & category insights
5. **Member 5:** Present temporal & engagement insights
6. **Member 6:** Present content characteristics
7. **Member 7:** Demo Power BI dashboard live

**Each member:** 2-3 minutes = 14-21 minutes total + 5 min Q&A

---

## 📞 QUICK REFERENCE COMMANDS

```bash
# Navigate to project
cd Desktop/youtube-trending-analysis

# Activate environment
conda activate youtube-analysis

# Start Jupyter
jupyter notebook

# Check Python version
python --version

# Install packages
pip install pandas numpy matplotlib seaborn jupyter

# List files
dir          # Windows
ls -lh       # Mac/Linux
```

---

## ✅ SUCCESS CRITERIA

Your project is complete when:

1. ✅ All 10 datasets loaded successfully
2. ✅ Data cleaned (duplicates removed, dates converted)
3. ✅ 4 features engineered (engagement_rate, like_dislike_ratio, days_to_trend, category)
4. ✅ EDA completed with visualizations
5. ✅ `youtube_cleaned.csv` exported (~300k rows)
6. ✅ Summary tables exported (3 files)
7. ✅ Power BI imports data successfully
8. ✅ Team can create dashboards from cleaned data

---

**Total Time Required:** 30-45 minutes (first time)

**System Requirements:**
- Python 3.8+
- 8GB RAM (minimum)
- 2GB free disk space
- Internet connection (for package installation)

**Good luck with your project! 🚀**
