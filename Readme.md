 Customer Segmentation using RFM & Machine Learning

Overview
This project performs customer segmentation using RFM (Recency, Frequency, Monetary) analysis combined with machine learning techniques to identify valuable customers and improve business strategies.


 Problem Statement
Businesses need to understand customer behavior to:
- Retain high-value customers
- Re-engage lost customers
- Improve marketing strategies

📂 Dataset
The dataset includes:
- Customer ID
- Transaction Date
- Sales
- Invoice ID

 Methodology

RFM Analysis
- **Recency** → Days since last purchase  
- **Frequency** → Number of purchases  
- **Monetary** → Total spending  

 RFM Scoring
Customers are scored into segments like:
- Best Customers
- Loyal Customers
- At Risk
- Lost Customers

 Machine Learning
- Applied **KMeans Clustering** for segmentation
- Identified customer groups based on behavior

 Customer Lifetime Value (CLV)
- Estimated customer value using:
  - Monetary × Frequency

 Visualization
- Customer segment distribution
- Cluster analysis
- RFM score plots

 Key Insights
- Identified high-value and loyal customers
- Detected inactive and lost customers
- Provided targeted marketing strategies

 Business Recommendations
- Reward best customers
- Re-engage inactive users
- Personalize offers based on segments

 Tech Stack
- Python (Pandas, NumPy)
- Scikit-learn (KMeans)
- Matplotlib / Seaborn

 How to Run
1. Clone the repository
2. Run the notebook
3. Analyze customer segments

 Conclusion
This project demonstrates how customer segmentation can drive better business decisions and improve customer retention.