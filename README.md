# 🎥 Movie Recommendation System

## 📌 Overview
This project implements a **Movie Recommendation System** using two different approaches:  
1. **Content-Based Filtering** – recommends movies based on similarities in metadata (e.g., genres).  
2. **Collaborative Filtering** – recommends movies based on user similarity and ratings behavior.  

The goal is to suggest top-rated **unseen movies** for users and evaluate performance using **Precision@K**.  

---

## ⚙️ Requirements
Install dependencies with:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter

🚀 How It Works
1. Data Preprocessing

Load movies and ratings datasets.

Create a user-item matrix for collaborative filtering.

Build a TF-IDF / genre-based similarity matrix for content-based filtering.


2. Recommendation Methods

Content-Based:
Finds movies similar to a given movie by comparing genres.

Collaborative Filtering:
Finds similar users using cosine similarity and recommends movies they enjoyed.


3. Evaluation

Performance is measured with Precision@K:

Precision@K = proportion of recommended movies in the top-K list that are relevant.

Evaluated separately for both Content-Based and Collaborative Filtering.


4. Visualization

User similarity heatmap

Precision@K distribution (histograms)



📈 Example Results

Content-Based Filtering: Performs better for niche genres.

Collaborative Filtering: Performs better with more ratings (leverages user similarity).

Visualization: Shows trade-offs between both methods.


🔮 Future Improvements

Add Hybrid Recommendation System (combine content + collaborative).

Use Matrix Factorization (SVD, NMF) for scalability.

Experiment with Deep Learning approaches (Autoencoders, Neural CF).

Deploy as a web app with a simple user interface.


🤝 Contributing

Pull requests are welcome! For major changes, open an issue to discuss improvements.

📜 License

This project is licensed under the MIT License.
