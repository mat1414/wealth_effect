# Stock Market-Macroeconomy Classification Tool

Human validation tool for Claude's classifications of FOMC speaker beliefs about how stock markets relate to economic output and unemployment.

## Quick Links

- **GitHub Repo:** https://github.com/mat1414/wealth_effect
- **Live Tool:** *(URL will be available after Streamlit deployment)*

---

## Purpose

We used Claude to classify ~76,000 FOMC transcript quotes for beliefs about the stock market-macroeconomy relationship. This tool allows human coders to independently classify a stratified sample of 200 quotes, enabling us to measure Claude's accuracy.

**What we're measuring:**
- Does the speaker believe stock markets significantly **affect** economic output? (causal)
- Does the speaker believe stock markets **predict** economic output? (leading indicator)
- Classification categories: STRONG, WEAK, MODERATE, NONE

---

## Folder Structure

```
wealtheffects/
├── README.md                              # This file
├── coding_interface.py                    # Streamlit app (deployed)
├── requirements.txt                       # Python dependencies
├── Wealth_Effect_Classification_Manual.md # Full coder manual
├── Wealth_Effect_QuickStart.md            # Quick reference for coders
├── validation_samples/
│   └── production/
│       ├── coding_wealth_effect.csv       # 200 sampled arguments
│       └── stats_wealth_effect.json       # Sample statistics
└── sampler/                               # LOCAL ONLY (not deployed)
    ├── wealth_effect_sampler.py           # Script to generate samples
    └── data/
        └── wealth_arguments_with_classification.pkl  # Source data (44MB)
```

**Note:** The `sampler/` folder is in `.gitignore` and not pushed to GitHub. It contains the large source data file and is only needed if you want to regenerate samples.

---

## For Coders

### Getting Started

1. Open the tool URL (provided separately)
2. Enter your name
3. Select "Use default sample"
4. Start classifying quotes

### Classification Categories

| Category | Meaning |
|----------|---------|
| **STRONG** | Stock markets SIGNIFICANTLY affect or predict economic activity |
| **WEAK** | Stock markets have LITTLE/NO effect or predictive power |
| **MODERATE** | Qualified or partial relationship |
| **NONE** | No belief expressed (default) |

### Important

- **Save often!** Download your CSV every 20-30 arguments
- To resume: upload your saved CSV via "Resume Session"
- When in doubt, select NONE

See `Wealth_Effect_Classification_Manual.md` for detailed guidelines and examples.

---

## For Project Leads

### Deploying to Streamlit Cloud

1. Go to https://share.streamlit.io/
2. Sign in with GitHub
3. Click "New app"
4. Configure:
   - Repository: `mat1414/wealth_effect`
   - Branch: `main`
   - Main file: `coding_interface.py`
5. Click "Deploy"

The app will rebuild automatically when you push changes to the GitHub repo.

### Updating the Sample Data

If you need to regenerate the 200-argument sample:

```bash
cd wealtheffects/sampler
python wealth_effect_sampler.py
```

This will:
1. Load `data/wealth_arguments_with_classification.pkl`
2. Create a stratified sample (50 per category)
3. Output to `../validation_samples/production/coding_wealth_effect.csv`

Then commit and push:
```bash
cd ..
git add validation_samples/
git commit -m "Regenerate sample data"
git push origin main
```

### Analyzing Results

When coders complete their work, they'll download a CSV with these columns:

| Column | Description |
|--------|-------------|
| `coding_id` | Unique ID (e.g., WE_0042) |
| `original_index` | Index in source data for joining |
| `coder_name` | Who coded this |
| `classification` | Human's classification |
| `claude_wealth_effect` | Claude's numeric value (1.0, 0.0, -1.0, NaN) |
| `claude_wealth_category` | Claude's category (strong, moderate, weak, none) |
| `quotation` | The quote text |
| `notes` | Coder's notes (if any) |

**To calculate agreement:**
```python
import pandas as pd

df = pd.read_csv('coded_results.csv')
df['agree'] = df['classification'] == df['claude_wealth_category']
print(f"Agreement rate: {df['agree'].mean():.1%}")
```

**To join back to full source data:**
```python
source = pd.read_pickle('sampler/data/wealth_arguments_with_classification.pkl')
results = pd.read_csv('coded_results.csv')
merged = source.loc[results['original_index']]
```

---

## Data Pipeline

```
wealth_arguments_with_classification.pkl (76K rows, new data)
    │
    ▼ [sampler/wealth_effect_sampler.py]
    │
coding_wealth_effect.csv (200 rows, stratified sample)
    │
    ▼ [Human coders use Streamlit app]
    │
coded_[name]_wealth_effect_[timestamp].csv (human classifications + Claude values)
    │
    ▼ [Analysis]
    │
Agreement metrics, confusion matrix, etc.
```

---

## Classification Mapping

| Claude Value | Category | Meaning |
|--------------|----------|---------|
| 1.0 | strong | Significant relationship |
| 0.0 | moderate | Qualified/partial relationship |
| -1.0 | weak | Little/no relationship |
| NaN | none | No belief expressed |

---

## Contact

For technical issues with the tool, check the GitHub issues or contact the project lead.
