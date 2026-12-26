# Digital Marketing Campaign Conversion Analysis

An end-to-end exploratory and statistical analysis of 8,000 customer records from digital marketing campaigns. The project examines what is associated with customer conversion across demographics, channels, ad spend and engagement.

## Contents

- [Objectives](#objectives)
- [Dataset](#dataset)
- [Analysis framework](#-analysis-framework-5-phase-approach)
- [Key findings](#-key-findings-and-insights)
- [Technical implementation](#️-technical-implementation)
- [Recommendations](#-strategic-recommendations)
- [Getting started](#-getting-started)
- [Executive summary](#-executive-summary)

## Objectives

- Clean the campaign data and engineer marketing KPIs
- Describe the distribution of each variable and the relationships between them
- Test whether channel, spend, income and engagement are associated with conversion
- Turn the findings into marketing recommendations

## Dataset

| Item | Detail |
|---|---|
| Raw file | `digital_marketing_campaign_dataset.csv` |
| Cleaned file | `cleaned_marketing_data.csv` |
| Records | 8,000 |
| Columns after feature engineering | 24 |
| Target variable | `Conversion` (1 = converted, 0 = not converted) |

### Features

| Group | Columns |
|---|---|
| Identifier | `CustomerID` |
| Demographics | `Age`, `Gender`, `Income` |
| Campaign | `CampaignChannel`, `CampaignType`, `AdSpend`, `AdvertisingPlatform`, `AdvertisingTool` |
| Ad performance | `ClickThroughRate`, `ConversionRate` |
| Website and social | `WebsiteVisits`, `PagesPerVisit`, `TimeOnSite`, `SocialShares` |
| Email | `EmailOpens`, `EmailClicks` |
| Customer history | `PreviousPurchases`, `LoyaltyPoints` |
| Target | `Conversion` |

`AdvertisingPlatform` and `AdvertisingTool` hold confidential category values.

### Engineered features

| Feature | Definition |
|---|---|
| `Total_Engagement_Index` | Mean of min-max scaled `WebsiteVisits`, `SocialShares`, `EmailOpens` and `EmailClicks` |
| `CTOR` | `EmailClicks / EmailOpens` (0 when there are no opens) |
| `Income_Bracket` | Income quartiles: Low, Medium, High, Luxury |
| `Ad_Efficiency_Ratio` | `AdSpend / (PreviousPurchases + 1)` |

> `ConversionRate` is a numeric campaign metric. `Conversion` is the actual yes/no outcome. They measure different things and should not be used interchangeably.

## 🔍 Analysis framework: 5-phase approach

The work is in a single notebook, `Merged_Notebook.ipynb`.

### 📋 Phase 1: Data foundation and quality assessment

**Objective:** Establish a clean, reliable base for marketing analytics.

- Data loading and initial exploration
- Data type, missing value and duplicate checks
- Summary statistics to spot impossible or negative values
- Feature engineering (four new KPIs) and export of the cleaned file

**Deliverable:** `cleaned_marketing_data.csv`

### 📊 Phase 2: Descriptive and univariate analysis

**Objective:** Understand how each variable is distributed.

- Histograms, box plots and violin plots for numerical variables
- Frequency analysis of categorical variables
- 95% confidence interval for the conversion rate
- Skewness, kurtosis and normality testing

**Deliverable:** Descriptive profile of customers, spend and engagement

### 🔗 Phase 3: Bivariate analysis

**Objective:** Find what is associated with conversion.

- Numerical vs numerical: correlation, density and scatter plots
- Numerical vs categorical: box and violin plots, Mann–Whitney U and Kruskal–Wallis tests
- Categorical vs categorical: contingency tables, stacked and clustered bar charts
- Five business questions on channels, spend, income, email and website engagement

**Deliverable:** Statistically tested answers to the business questions

### 🧩 Phase 4: Multivariate analysis

**Objective:** Study how several factors combine.

- Which combinations of income, age, campaign type and channel convert best?
- How do ad spend, channel and campaign type relate to `ConversionRate`?
- How do website visits and social shares relate to loyalty points?
- How do click-through rate and conversion rate interact across campaign types and spend tiers?

**Deliverable:** Customer profiles and campaign combination comparisons

### 🎯 Phase 5: Sequential analysis and final briefing

**Objective:** Compare behaviour segments and turn findings into actions.

- How do previous purchases scale with loyalty points and age?
- How does engagement differ between repeat buyers, newer buyers and non-converters?
- How do time on site and pages per visit differ across campaign objectives?
- Executive summary, limitations and recommendations

**Deliverable:** Strategic recommendations for the marketing team

## 📈 Key findings and insights

### 🎯 Conversion baseline

- **7,012 of 8,000** customers converted (87.65%); **988** did not (12.35%)
- Total ad spend is **$40.01M**, about **$5,705.58** per conversion
- Median income is **$84,926**; about 60% of customers are female

### 📣 Channel and campaign performance

| Channel | Conversion rate | Cost per conversion |
|---|---:|---:|
| Referral | 88.31% | $5,700.61 |
| PPC | 88.28% | $5,612.07 |
| SEO | 87.68% | $5,696.03 |
| Email | 87.03% | $5,809.28 |
| Social Media | 86.83% | $5,718.21 |

- Channel differences are **not statistically significant** (p = 0.594)
- **Conversion** campaigns converted 93.4% of customers, against about 86% for Awareness, Consideration and Retention

### 🔑 What separates converters (medians)

| Measure | Converted | Not converted |
|---|---:|---:|
| Ad spend | $5,250 | $3,555 |
| Click-through rate | 0.16 | 0.10 |
| Conversion rate | 0.11 | 0.08 |
| Website visits | 25 | 20 |
| Email opens | 10 | 6 |
| Previous purchases | 5 | 3 |

All six differences are statistically significant (Mann–Whitney U, p < 0.001).

### 🌐 Engagement and spend

- **Time on site:** conversion rises from 80.15% (lowest quartile) to 91.45% (highest)
- **Pages per visit:** conversion rises from 79.40% to about 90%, then levels off
- **Email:** conversion rises from about 80% to 91% from the lowest to the highest quartile (r ≈ 0.13, weak)
- **Ad spend:** weak positive link with conversion (r = 0.125); no evidence of diminishing returns
- **Income:** no meaningful link with previous purchases or loyalty points

### 👥 Customer profiles

The top observed profile (High income, age 18–29, Referral, Conversion campaign) converted at 100%, but it has only **30 customers**. Test it before relying on it.

## 🛠️ Technical implementation

**Language:** Python 3

| Library | Use |
|---|---|
| pandas, numpy | Data handling and feature engineering |
| matplotlib, seaborn | Visualisation |
| scipy | Correlation and hypothesis tests |
| statsmodels | Logistic regression, LOWESS, confidence intervals |

**Environment:** Google Colab or Jupyter

### Project structure

```text
marketing-conversion-analysis/
├── Merged_Notebook.ipynb                     # Main analysis notebook
├── README.md                                 # Project documentation
├── digital_marketing_campaign_dataset.csv    # Raw data
└── cleaned_marketing_data.csv                # Generated by Phase 1
```

### Methodology

- **Statistical rigour:** key comparisons are backed by hypothesis tests
- **Visualisation first:** charts are used to identify patterns
- **Business focus:** analysis is tied to marketing questions
- **Honest interpretation:** association is not treated as causation

## 🎯 Strategic recommendations

### Priority 1: Immediate actions (0–30 days)

- Follow up with low-engagement visitors through email and retargeting
- Improve email content, targeting and calls to action
- Smooth website navigation and the path to conversion

### Priority 2: Short-term initiatives (1–3 months)

- A/B test ads, emails and landing pages
- Run controlled budget experiments before moving spend between channels
- Segment by engagement, purchase history and loyalty rather than income alone

### Priority 3: Long-term strategy (3–12 months)

- Collect revenue, profit and timestamp data
- Measure ROAS and customer lifetime value
- Build and validate a conversion prediction model that accounts for class imbalance

## 💰 Expected impact

An illustrative scenario, not a forecast: if **30% of the 988 non-converters** were recovered, that would add about **296 conversions** and lift the conversion rate from **87.65% to about 91.35%**. The analysis does not show what recovery rate is achievable.

## 📊 Key performance indicators

- Conversion rate by channel and campaign type
- Cost per conversion
- Email open and click-through rates
- Time on site and pages per visit
- Share of repeat buyers
- ROAS and customer lifetime value (once revenue data is available)

## 🚀 Getting started

### Prerequisites

```bash
python --version
pip install pandas numpy matplotlib seaborn scipy statsmodels jupyter
```

### Execution guide

1. Open `Merged_Notebook.ipynb` in Google Colab (recommended) or Jupyter.
2. Place `digital_marketing_campaign_dataset.csv` where the notebook can read it.
3. Run the Phase 1 cells to create `cleaned_marketing_data.csv`.
4. Run Phases 2 to 5 in order, uploading the cleaned file when prompted.

**Running outside Colab:** remove the `google.colab` imports and the `files.upload()` and `files.download()` calls, then load the CSV with `pd.read_csv`. Some cells expect the name `cleaned_marketing_data(1).csv` or `cleaned_marketing_data_1.csv`.


## ⚠️ Limitations

- No revenue, profit or order-value data, so profitability cannot be assessed
- Observational data, so associations do not show cause and effect
- Imbalanced target (about 7.1 : 1)
- No timestamps, so customers are not tracked over time
- No validated predictive model


## 📄 License

This project is intended for educational and research purposes.


## 🏁 Executive summary

This project analyses 8,000 digital marketing customer records, which show an 87.65% conversion rate. Converters tended to have higher engagement, higher ad spend and more previous purchases. Channel choice made no statistically significant difference, and income was not linked to purchase history or loyalty. The next step is controlled testing, supported by revenue data, before budgets are reallocated.
