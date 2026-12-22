# Bank Marketing Customer Analysis and Term Deposit Subscription Prediction

**Group:** 24  
**Project type:** Group data science / machine learning capstone  
**Dataset source:** Kaggle — Bank Marketing (Term Deposit Subscription) dataset  
**Notebook:** [`notebooks/GROUP_24_CAPSTONE_sanitized.ipynb`](notebooks/GROUP_24_CAPSTONE_sanitized.ipynb)

## Project overview

This project explores customer data from a bank marketing campaign and investigates whether a customer subscribed to a term deposit. The work combines exploratory data analysis, customer segmentation and supervised classification.

The dataset used in the group notebook contains **11,162 rows and 17 columns**. The target variable is `deposit` (subscription: yes/no). The notebook reports no conventional null/NaN values, while some categorical fields contain the literal value `unknown`; these values were examined rather than automatically treated as nulls.

## Objectives

- Inspect and prepare the customer data.
- Explore customer characteristics and their relationship with term-deposit subscription.
- Engineer features to represent customer age groups, borrowing exposure and other interactions.
- Segment customers using K-Means clustering and visualize the segments with PCA.
- Train and compare Logistic Regression, Decision Tree and Random Forest classifiers.
- Explore class weighting, threshold tuning and SMOTE as approaches to improving positive-class detection.
- Translate model and cluster findings into marketing recommendations.

## Methods and tools

- **Data preparation and EDA:** Python, Pandas, NumPy, Matplotlib, Seaborn
- **Feature engineering and encoding:** categorical encoding and derived customer features
- **Clustering:** K-Means; selection considered elbow and silhouette results alongside business interpretability
- **Visualization:** PCA for a two-dimensional view of the cluster assignments
- **Classification:** Logistic Regression, Decision Tree and Random Forest
- **Evaluation / imbalance experiments:** accuracy, precision, recall, F1-score, ROC-AUC, confusion matrices, precision-recall analysis, class weighting, threshold adjustment and SMOTE
- **Notebook environment:** Jupyter Notebook

## Key findings reported in the notebook

- K-Means with **K=4** was selected as a practical segmentation choice. K=2 had the strongest silhouette result, but the team considered four clusters more useful for describing distinct customer behaviours.
- The notebook describes four customer segments: previously engaged mid-balance customers; newly contacted low-engagement customers; high-value older customers; and actively targeted campaign customers.
- Random Forest was identified as the strongest overall baseline classifier in the team's comparison.
- Lowering the Random Forest decision threshold to **0.35** increased recall for customers who subscribed, with a corresponding precision trade-off. The notebook reports approximately **0.95 recall and 0.77 precision** at this threshold, compared with approximately **0.88 recall and 0.82 precision** at the default 0.50 threshold.
- SMOTE and class weighting were also explored and compared with the baseline and threshold-tuned model.

> Metrics and interpretations above summarize the group notebook. Review the notebook's evaluation cells and figures when quoting exact results in a presentation or CV. Threshold selection should ideally be performed on validation data, with the final test set reserved for one-time evaluation.

## Repository contents

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── CONTRIBUTION.md
├── notebooks/
│   └── GROUP_24_CAPSTONE_sanitized.ipynb
├── portfolio_figures/
│   └── README.md
└── data/
    └── README.md
```

## How to run

1. Clone or download this repository.
2. Install the dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Download the dataset from its original Kaggle page (see `data/README.md`).
4. Place the downloaded data file in the `data/` folder, following the filename/path expected by the notebook, or update the notebook's data-loading cell.
5. Open the notebook:

   ```bash
   jupyter notebook
   ```

6. Run the notebook cells in order.

## Limitations and responsible use

- This is an educational group project, not a production banking decision system.
- Customer segmentation is exploratory; cluster labels are interpretations of group profiles, not verified customer identities.
- A lower classification threshold can identify more likely subscribers but may also generate more false-positive leads and additional marketing costs.
- Call duration is only known after a call has taken place. If the intended use is to prioritize customers before contacting them, evaluate a version of the model that excludes post-contact information such as call duration.
- Validate preprocessing and feature selection within the training workflow to avoid data leakage. Select thresholds using validation data rather than tuning on the final test set.
- Do not upload private customer data, API keys, Kaggle credentials, access tokens or other secrets.

## Team

Group 24. The group notebook lists the project team members. See the notebook's opening section for the complete team list.

## Author's contribution

See [`CONTRIBUTION.md`](CONTRIBUTION.md) for my individual contribution statement.
