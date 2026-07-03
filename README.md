# 🎬 Movie Recommendation System using Collaborative Filtering


## 📌 Features

- Uses a sample movie ratings dataset
- Creates a User-Movie Rating Matrix
- Calculates user similarity using Cosine Similarity
- Finds the most similar user
- Recommends unseen movies with high ratings
- Beginner-friendly project for Machine Learning

---

## 🛠️ Technologies Used

- Python 3
- Pandas
- Scikit-learn

---

## 📂 Project Structure

```
Movie-Recommendation-System/
│
├── movie_recommendation.py
├── README.md
```



## 📊 Sample Dataset

| User | Movie | Rating |
|------|--------|--------|
| Amit | Inception | 5 |
| Amit | Matrix | 4 |
| Amit | Avatar | 1 |
| Rahul | Inception | 4 |
| Rahul | Matrix | 5 |
| Rahul | Titanic | 2 |
| Pooja | Matrix | 1 |
| Pooja | Avatar | 4 |
| Pooja | Titanic | 5 |

---

## ⚙️ Working

The project performs the following steps:

1. Loads the movie ratings dataset.
2. Converts the data into a User-Movie Matrix.
3. Calculates user similarity using Cosine Similarity.
4. Finds the user with the highest similarity score.
5. Recommends movies that:
   - the target user has not watched/rated.
   - the similar user rated highly (rating ≥ 4).

---

## 📈 Example Output

```
--- User Similarity Matrix ---

           Amit    Rahul    Pooja
Amit      1.000    0.86     0.17
Rahul     0.86     1.00     0.34
Pooja     0.17     0.34     1.00

💡 Most Similar User to Amit: Rahul

🚀 Top Recommendations for Amit:
[]
```

---

## 📚 Concepts Used

- Collaborative Filtering
- Recommendation Systems
- Cosine Similarity
- Pivot Tables
- Data Analysis
- Machine Learning Basics

---

## 🚀 Future Improvements

- Use a larger movie dataset (MovieLens)
- Add movie posters
- Build a GUI using Tkinter
- Develop a Flask or Django web application
- Integrate Streamlit for an interactive dashboard
- Implement Item-Based Collaborative Filtering
- Improve recommendation accuracy

---

## 🎯 Learning Outcomes

This project helps understand:

- Recommendation Systems
- User-Based Collaborative Filtering
- Cosine Similarity
- Data Preprocessing
- Matrix Representation
- Basic Machine Learning Workflow


## ⭐ Support

If you found this project helpful, please consider giving it a ⭐ on GitHub.
