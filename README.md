# Supply Chain Data Analysis Project

This project analyzes a supply chain dataset to uncover insights, correlations, and recommendations for optimization. It includes data loading, exploratory analysis, correlations, visualizations, feature engineering, and key performance indicators (KPIs).

## Files
- `supply_chain_data.csv`: The dataset (100 rows, 24 columns) with product details, costs, revenues, etc.
- `explain.ipynb`: Jupyter notebook with full analysis, from loading to recommendations.
- `loading_data.py`: Simple script to load and display the data.
- `README.md`: This file.

## Requirements
- Python 3.x
- Libraries: pandas, seaborn, matplotlib

Install with: `pip install pandas seaborn matplotlib`

## How to Run
1. Clone or download the repository.
2. Open `explain.ipynb` in Jupyter Notebook or VS Code.
3. Run cells sequentially for analysis.
4. Alternatively, run `python loading_data.py` for basic data loading.

## Key Insights
- Skincare dominates revenue but has higher defect rates.
- Supplier 1 has the lowest defects; prioritize sourcing from them.
- High manufacturing costs in Bangalore/Kolkata; consider relocation.
- Correlations show defects increase with lead times, hurting revenue.

## Recommendations
- Focus on reducing defect rates by improving supplier quality.
- Optimize costs and lead times for better efficiency.
- Use KPIs like Supplier Defect Rate and Revenue by Product Type for monitoring.

## Data Source
Synthetic dataset for demonstration. Not for production use without validation.

## License
MIT License.