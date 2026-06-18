# YouTube Trending Videos Analysis

CDAC team project for cleaning, analyzing, and visualizing YouTube trending video data from 10 countries, with Jupyter-based EDA and Power BI dashboards.

## Quick Start

1. Install dependencies: `pip install pandas numpy matplotlib seaborn jupyter`
2. Place the 10 country CSV files in `data/`
3. Open and run `notebooks/youtube_analysis.ipynb` (or the extended `notebooks/youtube_analysis3.ipynb`)
4. Import generated files from `output/` into Power BI Desktop

Full step-by-step instructions: [`doc/PROJECT_SETUP_GUIDE.md`](doc/PROJECT_SETUP_GUIDE.md)

## Project Structure

```
DA_Project/
├── data/                          # Raw input CSVs (10 countries)
├── notebooks/
│   ├── youtube_analysis.ipynb     # Main analysis notebook
│   └── youtube_analysis3.ipynb    # Extended notebook (+ correlation heatmap)
├── output/
│   ├── youtube_cleaned.csv        # Primary Power BI dataset
│   ├── country_summary.csv
│   ├── category_summary.csv
│   ├── top_channels.csv
│   ├── visualizations/            # EDA chart exports (PNG)
│   ├── YouTube_PowerBI_Theme.json # Shared Power BI theme
│   └── *.pbix                     # Team member dashboards
└── doc/                           # Setup guide, member docs, presentation assets
```

## Notebooks

| Notebook | Use when |
|----------|----------|
| `youtube_analysis.ipynb` | Standard pipeline — data cleaning, feature engineering, EDA, CSV export |
| `youtube_analysis3.ipynb` | Same pipeline **plus** a feature correlation heatmap (`feature_correlation_heatmap.png`) |

Both notebooks read from `data/`, write the same four CSV files to `output/`, and generate the same core visualizations. Use only one per run to avoid overwriting outputs.

## Generated Outputs

| File | Description |
|------|-------------|
| `youtube_cleaned.csv` | Main cleaned dataset (~306k rows, ~25 columns) |
| `country_summary.csv` | Aggregated metrics by country |
| `category_summary.csv` | Aggregated metrics by category |
| `top_channels.csv` | Top 100 channels by views |
| `visualizations/*.png` | Country, category, temporal, and engagement charts |

## Power BI Deliverables

Five team dashboards are in `output/`. All embed `youtube_cleaned.csv` in the data model.

| File | Size tier | Notes |
|------|-----------|-------|
| `PrajwalYTProj.pbix` | Full (~346 MB) | Custom theme + `doc/BG.png` background |
| `PriyansuYTProj.pbix` | Full (~346 MB) | Custom theme + `doc/BG.png` background |
| `PranaliYTProj.pbix` | Standard (~172 MB) | Custom theme |
| `PratikYTProj.pbix` | Standard (~172 MB) | Member-specific background |
| `ShubhamYTProj.pbix` | Standard (~172 MB) | Member-specific background |

Apply the shared theme from `output/YouTube_PowerBI_Theme.json` via **View → Themes → Browse for themes** in Power BI Desktop.

## Documentation

| Document | Purpose |
|----------|---------|
| `doc/PROJECT_SETUP_GUIDE.md` | Full setup and execution guide |
| `doc/CODE_DOCUMENTATION.md.pdf` | Code reference |
| `doc/PRESENTATION_GUIDE.md.pdf` | Presentation instructions |
| `doc/MEMBER_1_Executive_Overview.md.pdf` … `MEMBER_7_Content_Optimization.md.pdf` | Per-member report sections |

## Requirements

- Python 3.8+
- 8 GB RAM minimum
- ~2 GB free disk space
- Power BI Desktop (for dashboard work)

## Team Presentation Map

| Member | Focus area |
|--------|------------|
| 1 | Executive overview & project setup |
| 2 | Country performance |
| 3 | Category insights |
| 4 | Temporal intelligence |
| 5 | Engagement deep dive |
| 6 | Top performers |
| 7 | Content optimization & Power BI demo |