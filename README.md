# Language-Detection
This project implements a Machine Learning model for automatic language detection from text using the Naive Bayes classifier.
The model takes a sentence or paragraph as input and predicts the language it is written in.

🚀 Project Overview

The goal of this project is to:

Detect the language of a given text

Use Bag-of-Words (CountVectorizer) for text feature extraction

Train a Multinomial Naive Bayes classifier

Evaluate and test model performance

This is a simple yet powerful NLP project suitable for beginners and intermediate learners.

🧰 Tech Stack

Python

Scikit-learn

Pandas

NumPy

Matplotlib / Seaborn (optional for visualization)

📂 Dataset

The dataset consists of text samples labeled by language.
Examples include:

English

Hindi

French

Spanish

German

…and more depending on your dataset

You may use your own dataset or any public multilingual text dataset.

🧠 Methodology

Data preprocessing

Remove null values

Convert to lowercase

Handle punctuation and special characters

Feature Extraction

CountVectorizer (Bag-of-Words)

Convert text to numerical vectors

Model Training

Multinomial Naive Bayes

Train–test split

Evaluation

Accuracy score

Confusion matrix

Classification report

▶️ How to Run
1️⃣ Install dependencies
pip install -r requirements.txt


or manually:

pip install numpy pandas scikit-learn matplotlib

2️⃣ Run the notebook / script

If using Jupyter Notebook:

jupyter notebook


If using Python script:

python main.py

📝 Example Output

Input:

Bonjour, comment ça va ?


Output:

Predicted Language: French

📊 Model Performance

The Multinomial Naive Bayes model achieved:

High accuracy for distinct language sentences

Lower accuracy for mixed-language or very short text

Performance depends on dataset size and language similarity.

🔮 Future Improvements

Add TF-IDF Vectorizer

Deploy model using Flask / Streamlit

Add deep learning (LSTM / Transformers)

Support for emoji and slang text

Handle transliterated languages (e.g., Hinglish)

🙌 Contribution

Pull requests are welcome!
Feel free to:

Suggest features

Report bugs

Improve documentation

🧑‍💻 Author

Shreya Bhattacharjee
Machine Learning & Data Science Enthusiast
