# Customer Analytics for a Retail / FMCG Company

End-to-end customer analytics project for a retail (FMCG) chocolate-candy-bar category: segment the customer base, describe historical purchase behaviour by segment, and model price elasticity of **purchase probability**, **brand choice**, and **purchase quantity** to inform pricing and promotion strategy.

## Business Problem

A retailer selling five competing candy-bar brands wants to set prices and promotions that maximise revenue. To do that it needs to answer three questions for each customer segment:

1. **Will a customer buy at all?** — purchase incidence and how it reacts to price (purchase-probability elasticity).
2. **Which brand will they choose?** — brand-choice probabilities, own-price and cross-price elasticities between competing brands.
3. **How much will they buy?** — purchase quantity and whether promotions change it (price elasticity of demand).

Because customers with different demographics respond to price very differently, the analysis is performed both for the average customer and for each customer segment, enabling segment-targeted pricing and marketing strategies.

## Dataset

Both datasets come from the public Kaggle dataset [FMCG data: customers and purchases](https://www.kaggle.com/shawnysun/fmcg-data-customers-and-purchases):

| File | Description |
|------|-------------|
| `segmentation data.csv` | 2,000 customers with 7 demographic features: sex, marital status, age, education, income, occupation, settlement size. Used to build the segmentation model. |
| `purchase data.csv` | ~58,700 store-visit records for 500 customers: purchase incidence, brand chosen, quantity, shelf prices and promotion flags for all 5 brands, plus demographics. Used for descriptive and predictive analysis. |
| `segmentation data legend.xlsx`, `purchase data legend.xlsx` | Variable definitions and encodings for each dataset. |

## Project Workflow

The analysis is organised as a three-notebook pipeline. Run the notebooks in order — notebook 1 exports fitted preprocessing/clustering models that notebooks 2 and 3 reuse.

### [1. Customer Segmentation](./1.%20Customer%20Segmentation.ipynb)
- Exploratory analysis and correlation study of the 7 demographic features.
- Standardisation → K-means clustering (elbow method → 4 clusters).
- PCA for dimensionality reduction (3 components, >80% variance explained), then K-means on the PCA scores for cleaner, well-separated segments.
- Exports `scaler.pickle`, `pca.pickle`, and `kmeans_pca.pickle` for reuse downstream.

The four resulting segments: **Well-off** (senior, highly educated, high income), **Fewer-opportunities** (single, middle-aged, lower income), **Career-focused** (young, employed, ambitious), and **Standard** (average across features).

### [2. Purchase Descriptive Analysis](./2.%20Purchase%20Descriptive%20Analysis.ipynb)
- Applies the saved segmentation models to label every purchase record with a segment.
- Compares segments on store-visit frequency, purchase incidence, brand preference, and revenue contribution per brand.

### [3. Purchase Predictive Analytics](./3.%20Purchase%20Predictive%20Analytics.ipynb)
- **Purchase probability** — logistic regression on mean price; price elasticity curves overall, by segment, and with/without promotions.
- **Brand choice** — multinomial logistic regression on the five brand prices; own-price and cross-price elasticities (deep dive on brand 5 vs. brand 4), by segment.
- **Purchase quantity** — linear regression on price and promotion at purchase occasions; price elasticity of demand with and without promotion.

## Key Insights

- **Four distinct customer segments** emerge from PCA + K-means, each with a clear demographic profile and distinct brand preferences: premium brands (4, 5) attract the well-off and career-focused segments, while price-conscious segments favour cheaper brands (1, 2).
- **Career-focused customers generate the most revenue** despite not being the largest segment; the smallest segment (well-off) ranks second — volume alone does not drive revenue.
- **Customers are price-elastic above ≈ $1.25** for the average product, but elasticity varies sharply by segment: the well-off segment is least price-sensitive, the fewer-opportunities segment most.
- **Promotions reduce price sensitivity of purchase probability**, so a modest price increase paired with a promotion need not depress purchase likelihood — but promotions show **no meaningful effect on purchase quantity**.
- **Brand-level strategy**: brand 5 can raise prices for the loyal, inelastic career-focused segment, but should cut price to win well-off customers from its close substitute, brand 4.

## Technologies Used

- **Python 3.8+**, Jupyter Notebook
- **pandas / NumPy** — data manipulation
- **scikit-learn** — StandardScaler, PCA, K-means, logistic and linear regression
- **SciPy** — statistical utilities
- **matplotlib / seaborn** — visualisation
- **pickle** — model persistence between notebooks

## How to Run

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/Customer_Analytics_Retail.git
cd Customer_Analytics_Retail

# 2. (Optional) create a virtual environment
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # macOS/Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Jupyter and run the notebooks in order
jupyter notebook
```

Run `1. Customer Segmentation.ipynb` first (it saves the scaler/PCA/K-means models), then notebooks 2 and 3. All file paths are relative, so no configuration is needed.

## Repository Structure

```
├── 1. Customer Segmentation.ipynb          # Segmentation: EDA, K-means, PCA
├── 2. Purchase Descriptive Analysis.ipynb  # Behaviour of each segment
├── 3. Purchase Predictive Analytics.ipynb  # Elasticity modelling
├── segmentation data.csv                   # Customer demographics (input)
├── purchase data.csv                       # Transaction records (input)
├── segmentation data legend.xlsx           # Data dictionary
├── purchase data legend.xlsx               # Data dictionary
├── scaler.pickle / pca.pickle / kmeans_pca.pickle   # Models exported by notebook 1
└── requirements.txt
```

## Acknowledgements

- Dataset and original analysis by **Shawn Sun** — [original repository](https://github.com/shawn-y-sun/Customer_Analytics_Retail), [Kaggle dataset](https://www.kaggle.com/shawnysun/fmcg-data-customers-and-purchases). The notebooks retain the original author attribution.
- The methodology follows the *Customer Analytics in Python* framework (segmentation → descriptive → predictive analytics with price elasticities).
