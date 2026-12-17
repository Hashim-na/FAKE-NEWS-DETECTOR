# 📰 Fake News Detection System using Machine Learning

## 📌 Project Overview

The **Fake News Detection System** is a Machine Learning project designed to identify whether a news article is **Real or Fake** using the Naive Bayes classification algorithm.

With the rapid growth of digital media, fake news has become a major challenge. This project uses Natural Language Processing (NLP) and Machine Learning techniques to classify news content and help reduce the spread of misinformation.

## 🎯 Project Objectives

- To identify fake and real news articles.
- To apply Machine Learning techniques to text classification.
- To understand and implement the Naive Bayes algorithm.
- To promote reliable information sharing.
- To evaluate the performance of a classification model.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data Processing |
| Scikit-learn | Machine Learning |
| CountVectorizer | Text Feature Extraction |
| Multinomial Naive Bayes | Classification |
| Jupyter Notebook | Development Environment |

## 📂 Dataset Description

This project uses the **WELFake Dataset**.

- Total Records: 72,134
- Columns: ID, Title, Text, Label
- Label 0: Real News
- Label 1: Fake News

The dataset is used to train and test the machine learning model.

## ⚙️ Project Workflow

1. Import required Python libraries.
2. Load the WELFake dataset.
3. Perform data preprocessing.
4. Separate input features and target labels.
5. Split the dataset into training and testing sets.
6. Convert text into numerical features using CountVectorizer.
7. Build the Multinomial Naive Bayes model.
8. Train the model using training data.
9. Evaluate model performance.
10. Predict whether news articles are real or fake.

## 🧠 Machine Learning Algorithm

**Multinomial Naive Bayes**

Multinomial Naive Bayes is a probabilistic machine learning algorithm commonly used for text classification tasks.

In this project, it is used to classify news articles into two categories:

- Real News
- Fake News

## 📊 Model Performance

| Parameter | Value |
|---|---|
| Dataset | WELFake |
| Total Records | 72,134 |
| Algorithm | Multinomial Naive Bayes |
| Feature Extraction | CountVectorizer |
| Training Data | 75% |
| Testing Data | 25% |
| Accuracy | Approximately 88.89% |

*Note: Accuracy is the result reported in the project notebook.*

## 💻 Installation and Usage

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/fake-news-detection.git
```

### 2. Navigate to the Project Folder

```bash
cd fake-news-detection
```

### 3. Install Required Libraries

```bash
pip install pandas scikit-learn jupyter
```

### 4. Download the Dataset

Download the WELFake dataset and place the CSV file in your project directory.

### 5. Open Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and update the dataset file path to match your local location.

### 6. Run the Notebook

Execute the notebook cells sequentially to train the model, evaluate its performance, and test predictions.

## 🔍 Sample Prediction

The trained model can predict the category of a news article.

Example input:

```python
p.predict(["police failed to maintain law and order"])
```

The model returns a predicted class:

- `0` – Real News
- `1` – Fake News

## 📈 Conclusion

The Fake News Detection System demonstrates how Machine Learning can be applied to identify misinformation in digital news articles.

Using the Multinomial Naive Bayes algorithm and the WELFake dataset, the project achieves approximately **88.89% accuracy**.

This project provided practical experience in Python programming, text preprocessing, feature extraction, model training, and evaluation.

## 🚀 Future Enhancements

- Develop a user-friendly web application.
- Integrate real-time news classification.
- Explore advanced NLP techniques.
- Improve classification performance using other machine learning algorithms.

## 👨‍💻 Author

**Your Name**

Machine Learning | Python | Artificial Intelligence

---

⭐ If you find this project useful, consider giving this repository a star!

**#MachineLearning #Python #FakeNewsDetection #ArtificialIntelligence #DataScience**
