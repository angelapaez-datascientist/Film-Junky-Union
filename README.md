# Film Junky Union - Movie Review Sentiment Classifier

*📌 Project Overview*  
Film Junky Union is an innovative community for classic movie enthusiasts, developing a system to automatically filter and categorize movie reviews.  
The main goal of this project is to train a model capable of detecting negative reviews automatically using a labeled IMDB movie reviews dataset. The model should classify reviews as positive or negative, targeting a minimum F1 score of 0.85.

---

## *🧠 Machine Learning Problem Type*

This project is framed as a *binary classification problem*, where:

- *Positive class (1):* positive review  
- *Negative class (0):* negative review  

Supervised learning approaches will be used, with models including *Logistic Regression, **Gradient Boosting*, and other classification techniques to explore performance differences.

---

## *📊 Data Overview*

The dataset consists of:

- IMDB movie reviews (textual data)  
- Sentiment labels (positive/negative)  

The data requires preprocessing steps such as text cleaning, tokenization, and vectorization before modeling.

---

## *🔍 Exploratory Data Analysis (EDA) Strategy*

The EDA will aim to:

- Identify the distribution of positive and negative reviews  
- Detect class imbalance and quantify it  
- Explore text length, common words, and patterns in positive vs negative reviews  

These insights guide preprocessing decisions and model design.

---

## *⚙️ Data Preprocessing*

Steps include:

- Text cleaning (removal of punctuation, lowercase conversion, stopwords removal)  
- Tokenization and vectorization (TF-IDF, CountVectorizer, or embeddings)  
- Dataset splitting into training and test sets  
- Handling class imbalance if detected  

---

## *🤖 Modeling and Evaluation*

At least three classification models are trained:

- *Logistic Regression*  
- *Gradient Boosting*  
- *[Optional additional models, e.g., Random Forest, SVM]*  

Models are evaluated using:

- *F1 Score* (primary metric, target ≥0.85)  
- Accuracy, Precision, Recall  
- Comparison of model outputs on sample reviews  

---

## *📝 Predictions and Analysis*

- Selected reviews are classified using all trained models  
- Differences in predictions are analyzed and explained  
- Insights are drawn on model performance, strengths, and weaknesses  

---

## *🎯 Expected Outcome*

The project aims to deliver:

- A reliable model that automatically classifies IMDB movie reviews  
- Detection of negative reviews to support community moderation and user engagement  
- A clear comparison of multiple models’ performance for informed model selection  

---

## *🛠️ Tools & Technologies | Herramientas y Tecnologías*

- Python  
- Pandas, NumPy  
- Scikit-learn  
- NLTK / SpaCy  
- Matplotlib / Seaborn  

---

## *👩‍💻 Author | Autora*

Ángela Páez  
Junior Data Analyst
