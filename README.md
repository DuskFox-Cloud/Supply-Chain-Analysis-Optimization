# Supply Chain Analysis & Optimization

## 📌 Project Overview
This project provides a comprehensive, end-to-end analysis of supply chain operations to identify inefficiencies, optimize inventory management, and improve overall logistical performance. By combining exploratory data analysis, predictive modeling, and interactive business intelligence, this project translates complex supply chain data—spanning inventory, supplier performance, transportation, and quality control—into actionable strategic recommendations.

## 🛠️ Tools & Technologies Used
* **Data Processing & Analysis:** Python (Pandas, NumPy, SciPy)
* **Exploratory Data Analysis (EDA):** Matplotlib, Seaborn
* **Machine Learning:** Scikit-learn (Random Forest, Gradient Boosting)
* **Data Visualization:** Power BI
* **Reporting:** PowerPoint

## 🔄 Project Workflow

### 1. Data Cleaning & Preprocessing
* Standardized categorical and numerical data types for consistency.
* Handled missing values utilizing median imputation for numerical features.
* Implemented robust anomaly detection using Z-scores (threshold > 3) to identify and replace outliers, ensuring data integrity.

### 2. Exploratory Data Analysis (EDA)
* **Univariate Analysis:** Generated histograms and count plots to understand the distribution of pricing, lead times, stock levels, and defect rates.
* **Bivariate & Multivariate Analysis:** Utilized boxplots, pairplots, and correlation heatmaps to uncover relationships between variables, such as how transportation modes and supplier lead times impact total revenue.

### 3. Feature Engineering & Predictive Modeling
* Applied One-Hot Encoding to categorical variables (e.g., product type, shipping carriers, routes).
* Scaled numerical features using `StandardScaler` to prepare the dataset for machine learning.
* Developed baseline predictive models (Random Forest and Gradient Boosting Regressors) to forecast revenue generation based on supply chain metrics.

### 4. Dashboard Creation (Power BI)
* Designed an interactive dashboard to monitor supply chain health.
* Tracked top-line KPIs: **$577.6K Total Revenue**, **46,099 Products Sold**, and an **86.07% Average Profit Margin**.

## 💡 Key Insights
* **Revenue Drivers:** Skincare and haircare products are the primary revenue drivers, accounting for the vast majority of the $577.6K generated. 
* **Supplier Variability:** Supplier 1 is the top performer in terms of revenue and volume, but lead times and manufacturing costs vary heavily across the supplier network, causing bottlenecks.
* **Inventory Imbalances:** The data revealed significant stock misallocations—certain high-demand products faced stockouts, while others incurred excess holding costs due to overstocking.
* **Transportation Costs:** Road transportation is the most utilized method (accounting for ~30.5% of costs), but air and rail offer varying cost-to-speed tradeoffs depending on the specific routing (Route A vs. B vs. C).
* **Quality Control:** High defect rates correlate strongly with specific product batches and failed inspection results, leading to increased returns and lower customer satisfaction.

## 🚀 Strategic Recommendations
* **Implement JIT Inventory:** Transition to Just-In-Time (JIT) inventory practices and use predictive demand forecasting to reduce holding costs and minimize stockouts.
* **Supplier Scorecards:** Develop strict performance scorecards for suppliers based on lead times, defect rates, and costs. Phase out underperforming partners and negotiate better SLAs with top performers like Supplier 1.
* **Route & Mode Optimization:** Diversify transportation modes and consolidate shipments on high-cost routes to maximize load efficiency and reduce shipping times.
* **Rigorous Quality Audits:** Enforce stricter quality control measures and mandatory supplier audits for the specific product lines exhibiting defect rates above the acceptable threshold.

## 📂 Repository Structure
* `data/` : Contains the raw and cleaned supply chain datasets.
* `notebooks/` : Jupyter notebooks detailing the Python code for EDA, outlier handling, and modeling.
* `dashboard/` : Contains the Power BI dashboard file (`.pbix`).
* `presentations/` : Executive summary presentation outlining challenges and strategic solutions.

## ⚙️ How to Run
1. Clone the repository and install the required Python libraries (`pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `scipy`).
2. Run the Jupyter notebook to view the data cleaning, EDA, and model training steps.
3. Open the Power BI dashboard file to interact with the visual metrics and cross-filter by supplier, route, or product type.