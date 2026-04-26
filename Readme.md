\# 🛒 Product Recommendation System



\## 📌 Overview



This project focuses on building a \*\*Product Recommendation System\*\* using Machine Learning techniques on an Amazon Product Review dataset.

The system suggests similar products to users based on past ratings using \*\*Item-Based Collaborative Filtering\*\*.



\---



\## 🎯 Objectives



\* Build a scalable recommendation system

\* Understand user-product interaction patterns

\* Implement similarity-based recommendation logic

\* Evaluate model performance using RMSE



\---



\## 🏢 Industry Relevance



Recommendation systems are widely used in:



\* E-commerce platforms (Amazon, Flipkart)

\* Streaming services (Netflix, Spotify)

\* Online marketplaces and personalization engines



\---



\## 📊 Dataset



\* Dataset: Amazon Product Review Dataset

\* Features used:



&#x20; \* `reviews.username` → User ID

&#x20; \* `asins` → Product ID

&#x20; \* `reviews.rating` → Rating



\---



\## 🧹 Data Preprocessing



\* Removed missing values

\* Eliminated duplicate entries

\* Renamed columns to standard format:



&#x20; \* `userId`, `productId`, `rating`

\* Filtered dataset to \*\*908 valid reviews\*\*



\---



\## 📈 Exploratory Data Analysis (EDA)



\* Ratings distribution shows \*\*majority high ratings (4–5 stars)\*\*

\* Identified:



&#x20; \* Most active users

&#x20; \* Most rated products



\---



\## ⚙️ Model Implementation



\### 🔹 Algorithm Used



\* Item-Based Collaborative Filtering

\* Cosine Similarity



\### 🔹 Steps:



1\. Created User-Item Matrix

2\. Filled missing values with 0

3\. Computed similarity between products

4\. Generated recommendations based on similarity scores



\---



\## 🧠 Recommendation Function



```python

def recommend\_products(product\_id, n=5):

&#x20;   # Returns top N similar products

```



\---



\## 📏 Model Evaluation



\* Metric Used: \*\*RMSE (Root Mean Squared Error)\*\*

\* Result:



&#x20; ```

&#x20; RMSE = 1.1321

&#x20; ```



\### 📊 Interpretation:



\* Indicates acceptable baseline performance

\* Can be improved with advanced models and larger datasets



\---



\## 🚀 Project Structure



```

amazon-recommendation-system/

│

├── data/

│   └── Amazon Product Review Dataset.csv

│

├── models/

│   └── amazon\_recommendation\_model.pkl

│

├── notebooks/

│   └── recommendation\_system.ipynb

│

├── src/

│   ├── data\_preprocessing.py

│   ├── model\_training.py

│   ├── recommendation.py

│

├── requirements.txt

└── README.md

```



\---



\## 🛠️ Tech Stack



\* Python

\* Pandas, NumPy

\* Scikit-learn

\* Matplotlib, Seaborn



\---



\## ⚠️ Limitations



\* Small dataset (908 reviews)

\* Sparse user-item matrix

\* No cold-start handling

\* Only baseline evaluation metric (RMSE)



\---



\## 🔧 Future Improvements



\* Use larger dataset (10K+ reviews)

\* Implement Matrix Factorization (SVD)

\* Add Precision@K and Recall@K

\* Build a Streamlit web app

\* Deploy as a real-time recommendation system



\---



\## 💡 Conclusion



This project demonstrates the core working of a recommendation system using collaborative filtering.

It serves as a strong foundation for building \*\*real-world AI-driven personalization systems\*\*.



\---



\## 👤 Author



\*\*Gowtham N\*\*

Biotechnology Student | ML Enthusiast | Entrepreneur



\---



\## ⭐ If you found this useful



Give this repo a star ⭐ and share your feedback!



