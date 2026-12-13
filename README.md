# Market Basket Analysis with Apriori

This project applies market basket analysis to grocery transaction data. It prepares a customer-item basket matrix, mines frequent itemsets, generates association rules, and compares Apriori, FP-Growth, and brute-force/FP-Growth-based transaction mining approaches.

**Notebook:** `ITS61504_202505_Assignment2_DM_0369827_Suson_Maharjan.ipynb`

**Student:** Suson Maharjan (0369827)

## Dataset

The notebook uses `Groceries_dataset.csv`, containing 38,765 purchases across three columns:

| Column | Description |
|---|---|
| `Member_number` | Customer/member identifier |
| `Date` | Purchase date |
| `itemDescription` | Purchased product |

Dataset summary:

- 38,765 transaction records
- 3,898 unique members
- 167 unique items
- 728 unique dates
- No missing values in the dataset

The ten most frequently purchased items in the saved notebook output are:

| Item | Purchases |
|---|---:|
| Whole milk | 2,502 |
| Other vegetables | 1,898 |
| Rolls/buns | 1,716 |
| Soda | 1,514 |
| Yogurt | 1,334 |
| Root vegetables | 1,071 |
| Tropical fruit | 1,032 |
| Bottled water | 933 |
| Sausage | 924 |
| Citrus fruit | 812 |

## Analysis Performed

1. Loaded and inspected the grocery dataset.
2. Checked dataset shape, unique values, and missing values.
3. Identified the most frequently purchased items.
4. Built a customer-by-item basket matrix.
5. Converted item quantities to binary purchased/not-purchased values.
6. Applied the Apriori algorithm to find frequent itemsets.
7. Generated association rules with support, confidence, lift, and conviction.
8. Implemented a manual Apriori trace on a small example.
9. Applied FP-Growth and compared it with Apriori.
10. Performed brute-force-style frequent-itemset comparison using grouped member/date transactions.
11. Measured and compared algorithm execution times.
12. Visualized association rules using network graphs, bar charts, heatmaps, and scatter plots.

## Basket Transformation

The initial basket groups transactions by customer and item:

```python
basket = (
    df.groupby(["Member_number", "itemDescription"])["Date"]
    .count()
    .unstack()
    .reset_index()
    .fillna(0)
    .set_index("Member_number")
)
```

The quantity for every item is then converted to 1 when purchased and 0 otherwise. The resulting matrix contains 3,898 customers and 167 product columns.

The notebook also builds a transaction-level matrix by grouping `Member_number` and `Date`, producing 14,963 transactions and 167 items.

## Association Rule Metrics

Each generated rule is evaluated using:

- **Support:** Frequency of transactions containing both the antecedent and consequent.
- **Confidence:** Probability of purchasing the consequent when the antecedent is purchased.
- **Lift:** Strength of the association relative to independent purchases.
- **Conviction:** Degree to which the rule would be incorrect if the antecedent and consequent were independent.

The FP-Growth analysis used:

- Minimum support: `0.05`
- Minimum confidence: `0.30`

The strongest reported FP-Growth rule was:

```text
{bottled water, other vegetables} -> {whole milk}
Support: 0.056183
Confidence: 0.598361
Lift: 1.305941
```

Another strong example was:

```text
{yogurt, other vegetables} -> {whole milk}
Support: 0.071832
Confidence: 0.597015
Lift: 1.303003
```

## Business Interpretation

The notebook provides example interpretations for product relationships:

- Whole milk with bread indicates a strong shopping-combination opportunity.
- Butter and yogurt can be used for bundle promotions.
- Chocolate and soda can support snack combo deals or shelf placement.
- Whole milk is a recurring consequent in several high-confidence combinations.

## Frequent-Itemset Algorithm Comparison

The notebook uses:

- **Apriori** for iterative candidate-generation and frequent-itemset mining.
- **FP-Growth** for tree-based mining without candidate-generation steps.
- A grouped transaction matrix for an additional frequent-itemset comparison.

Saved execution-time output with the notebook's environment:

| Method | Time |
|---|---:|
| Apriori | 0.0250 seconds |
| FP-Growth | 0.9693 seconds |
| Brute-force/FP-Growth comparison | 0.0953 seconds |

At the tested support and confidence thresholds, the transaction-level brute-force example produced 27 frequent itemsets but no qualifying rules.

## Visualizations

The notebook includes:

- Top 10 purchased-items bar chart
- Association-rule network graphs
- Directed graphs for selected products
- Lift bar charts
- Antecedent/consequent heatmaps
- Support versus lift scatter plots
- Support versus confidence scatter plots
- Support versus itemset-size plots
- Conviction versus lift plots
- Apriori, FP-Growth, and brute-force execution-time comparison

## Requirements

- Python 3
- pandas
- NumPy
- matplotlib
- seaborn
- networkx
- mlxtend
- Jupyter Notebook or JupyterLab

Install the dependencies with:

```bash
pip install pandas numpy matplotlib seaborn networkx mlxtend jupyter
```

## How to Run

1. Open a terminal in this directory.
2. Start Jupyter:

   ```bash
   jupyter notebook
   ```

3. Open `ITS61504_202505_Assignment2_DM_0369827_Suson_Maharjan.ipynb`.
4. Run all cells in order.

Keep `Groceries_dataset.csv` in the same directory as the notebook because it loads the file with:

```python
df = pd.read_csv("Groceries_dataset.csv")
```
