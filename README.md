# 🎬 Real-Time Movie Recommendation Engine

A scalable, low-latency movie recommendation system built using **Apache Spark**, **PyTorch/FAISS**, and an **AWS microservice architecture**, capable of serving **personalized recommendations in <200ms**.

---

##  Features

-  Real-time recommendations via a REST API (<200ms latency)  
-  Trained on **25M+ ratings** from the MovieLens dataset  
-  Embedding-based similarity search using **FAISS**  
-  Hybrid approach: collaborative filtering + learned embeddings  
-  Distributed training using **Apache Spark on AWS EMR**  
-  Containerized deployment on **AWS ECS**  
-  **DynamoDB** for fast user-profile retrieval  

---


---

##  Tech Stack

**Machine Learning:**  
PyTorch • FAISS • Scikit-learn • ALS Collaborative Filtering  

**Data Processing:**  
Apache Spark (PySpark) • Pandas • NumPy  

**Backend & Deployment:**  
Python (FastAPI/Flask) • Docker • AWS ECS • AWS EMR • AWS S3 • AWS DynamoDB  

---

##  Dataset

**MovieLens 25M Dataset**  
- 25,000,095 ratings  
- 162,000 users  
- 62,000 movies  

Source: https://grouplens.org/datasets/movielens/

---

##  Model Approach

### **1. Distributed Data Preprocessing (Spark on EMR)**
- Filtered sparse users/items, normalized ratings  
- Computed user–movie interaction matrices  
- Generated preliminary embeddings  

### **2. Collaborative Filtering (ALS)**
- Trained matrix factorization model on full 25M dataset  
- Extracted latent user/movie vectors  

### **3. Embedding Indexing with FAISS**
- Built a FAISS index for fast nearest-neighbor search  
- Tuned for **1–2ms** vector similarity lookups  

### **4. Real-Time Recommendation API**
- API loads user’s embedding → FAISS search → returns top-N movies  
- Fetches user profiles & metadata from DynamoDB  

---




### Results
![Screen Shot 2020-06-06 at 9 36 16 PM](https://user-images.githubusercontent.com/15246084/83949017-fdefa080-a83e-11ea-9b21-9c278a8dea45.png)
![Screen Shot 2020-06-06 at 9 36 41 PM](https://user-images.githubusercontent.com/15246084/83949019-ffb96400-a83e-11ea-9607-3d1dbf5c3769.png)
