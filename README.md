# Supermarket Sales Analysis

A comprehensive exploratory data analysis (EDA) of supermarket sales data, uncovering patterns in sales performance, customer behavior, and market trends across multiple dimensions.

## 📊 Project Overview

This project analyzes approximately 9,000 supermarket transaction records to identify key insights about sales performance. The analysis explores sales patterns across cities, product categories, time periods, and customer segments—providing actionable insights for business decision-making.

### Key Dimensions Analyzed
- **Geographic Performance**: Sales trends across different cities
- **Product Categories**: Revenue and popularity by category
- **Temporal Trends**: Daily, weekly, and monthly sales patterns
- **Customer Segments**: Analysis by customer type and payment methods

## 🎯 Key Tasks Performed

The analysis includes the following data processing and analytical steps:

1. **Data Cleaning & Formatting**
   - Handling missing values
   - Data type conversions
   - Duplicate detection and removal

2. **Feature Engineering**
   - Date column conversion and parsing
   - Temporal feature extraction (day, month, day of week)
   - Aggregation by multiple dimensions

3. **Exploratory Analysis**
   - Category-wise sales aggregation
   - Identification of top and bottom performing cities
   - Customer type and payment method distribution
   - Sales volume and revenue metrics

4. **Visual Analysis**
   - Trend visualization across time periods
   - Comparative analysis charts
   - Distribution and performance heatmaps

## 📈 Key Findings

*Note: Replace placeholders below with your actual analysis results*

- **Geographic Insights**: [Top performing city and sales figures]
- **Product Performance**: [Most/least profitable categories]
- **Seasonal Trends**: [Notable sales patterns by time period]
- **Customer Behavior**: [Key insights by customer type and payment method]

## 🗂️ Repository Structure

```
supermarket-sales-analysis/
├── README.md                 # Project documentation
├── superMarket.ipynb        # Complete analysis notebook with visualizations
├── supermarket.csv          # Dataset (9,000+ transaction records)
└── requirements.txt         # Python dependencies
```

### File Descriptions

| File | Description |
|------|-------------|
| `superMarket.ipynb` | Jupyter notebook containing complete EDA with code, visualizations, and insights |
| `supermarket.csv` | Source dataset with ~9,000 supermarket transaction records |
| `README.md` | Project documentation and usage instructions |

## 🚀 Getting Started

### Prerequisites

- Python 3.7+
- Jupyter Notebook or JupyterLab
- pip (Python package manager)

### Installation

1. **Clone the repository** (if applicable)
   ```bash
   git clone <repository-url>
   cd supermarket-sales-analysis
   ```

2. **Install required packages**
   ```bash
   pip install -r requirements.txt
   ```

   Or install packages individually:
   ```bash
   pip install pandas matplotlib jupyter numpy seaborn
   ```

3. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

4. **Open and run the analysis**
   - Navigate to `superMarket.ipynb`
   - Run cells sequentially or use "Run All" to generate the complete analysis

## 📦 Dependencies

- **Pandas**: Data manipulation and analysis
- **Matplotlib**: Static data visualization
- **NumPy**: Numerical computing
- **Seaborn**: Statistical data visualization (optional, for enhanced charts)
- **Jupyter**: Interactive notebook environment

See `requirements.txt` for complete dependency list with versions.

## 📊 Analysis Outputs

The analysis generates:
- **Cleaned dataset**: Processed and validated transaction data
- **Aggregated metrics**: Sales summaries by city, category, and time period
- **Visualizations**: Charts and plots showing trends and comparisons
- **Statistical insights**: Key performance indicators and patterns

## 🔍 Methodology

1. **Data Loading**: Import and initial exploration of the dataset
2. **Data Validation**: Check for missing values, data types, and outliers
3. **Data Transformation**: Clean, format, and create derived features
4. **Exploratory Analysis**: Generate summary statistics and aggregate views
5. **Visualization**: Create visual representations of key findings
6. **Interpretation**: Document insights and patterns

## 💡 Key Insights & Use Cases

This analysis is valuable for:
- Understanding sales performance across geographic regions
- Identifying best and worst performing product categories
- Planning inventory and staffing based on temporal patterns
- Segmenting customers by behavior and payment preferences
- Informing pricing and promotional strategies

## 🛠️ Customization

To adapt this analysis to your specific needs:

1. **Change the dataset**: Replace `supermarket.csv` with your data file
2. **Modify analysis focus**: Edit the notebook to analyze different dimensions
3. **Adjust visualizations**: Customize charts for your specific requirements
4. **Extend features**: Add additional feature engineering for deeper insights

## 📝 Notes

- Ensure the CSV file is in the same directory as the notebook, or update the file path in the notebook
- The analysis assumes the standard supermarket sales data structure; validate column names match your dataset
- All date columns should be in a standard datetime format for proper feature extraction

## 🤝 Contributing

Suggestions for improvements or additional analyses are welcome. Consider adding:
- Predictive modeling for future sales forecasting
- Correlation analysis between variables
- Customer segmentation clustering
- Seasonal decomposition analysis


## 👤 Author

Deepanshu Sharma


---

**Last Updated**: 17-03-2026

**Data Records**: ~9,000 supermarket transactions
