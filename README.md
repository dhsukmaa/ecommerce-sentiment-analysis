# Sentiment Analysis & Topic Mining on Multi-Platform E-commerce Reviews

This project performs a comprehensive comparative analysis of user sentiments across three major Indonesian e-commerce platforms: **Tokopedia, Bukalapak, and Blibli**. By leveraging Machine Learning and Natural Language Processing (NLP), we identify operational bottlenecks and provide data-driven strategic recommendations.

---

## 📂 Project Structure & Datasets

The following files support the workflow in this directory:

* **`blibli2.csv`**: Raw dataset containing user reviews and ratings from the Blibli platform.
* **`bukalapak.csv`**: Raw dataset containing user reviews and ratings from the Bukalapak platform.
* **`tokopedia.csv`**: Raw dataset containing user reviews and ratings from the Tokopedia platform.
* **`project_ecommerce.ipynb`**: Main Jupyter Notebook containing the full pipeline from data cleaning to predictive modeling.

---

## 🚀 Key Insights & Methodology

### 1. Platform Comparison (Step 1 & 2)
We identified that **Tokopedia** requires urgent attention due to a combination of the lowest average rating ($\approx 3.15$) and the highest review length ($\approx 186$ characters), which indicates high user frustration effort.

### 2. Root Cause Analysis (N-Gram)
Using N-Grams, we identified the top 3 friction points across platforms:
* **Free Shipping (Gratis Ongkir):** Significant issues with policy execution and voucher failure.
* **Competitor Comparison:** High frequency of mentions regarding other platforms (e.g., Bukalapak) in negative contexts.
* **New User Experience:** Critical friction during the onboarding process.

### 3. Sentiment Prediction & Risk Assessment
Our Machine Learning model (validated at **99.4% accuracy**) revealed the following negative sentiment ratios:
* **Tokopedia:** 53.99% (Critical Risk)
* **Bukalapak:** 35.41% (High Risk)
* **Blibli:** 22.91% (Medium Risk)

---

## 🛠️ Strategic Recommendations

| Platform | Key Focus Area | Action Plan |
| :--- | :--- | :--- |
| **Tokopedia** | Logistics & Promo | Audit T&Cs for promos and improve courier service level agreements (SLA). |
| **Bukalapak** | Systems & Security | Audit refund/dispute systems and strengthen account verification. |
| **Blibli** | Basic Costs | Optimize shipping costs and introduce more attractive subsidy programs. |

---

## 📈 Future Scope
The sentiment model is ready for deployment as a **Real-Time API Endpoint** (using Flask or FastAPI) to allow customer service teams to prioritize and respond to negative feedback instantaneously.

---

## ⚙️ Requirements
* Python 3.x
* Pandas & NumPy
* Scikit-Learn
* NLTK / Sastrawi (for Indonesian NLP)
* Matplotlib & Seaborn