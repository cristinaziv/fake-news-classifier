# 📰 Fake News Classifier (NLP)

A text classifier that predicts whether a news article is **likely reliable
or fake**, trained on about **45,000 English news articles**. The project
covers exploratory analysis of linguistic features, text preprocessing with
**spaCy** and **NLTK**, a **Bag of Words** representation, and the comparison
of two models: **Naive Bayes** and a **Multi-Layer Perceptron**.

The final model is exported with `cloudpickle`, ready to be integrated into a
Google Chrome extension.

📓 **[Open the notebook](Filtro_per_fake_news_Cristina_Zivoli.ipynb)**
*(the notebook is written in Italian)*

---

## 📂 Dataset

- **Source:** [Fake and Real News Dataset – Kaggle](https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset)
- **Size:** 44,898 articles – 23,481 fake and 21,417 true
- **Columns:** title, text, subject, date

## 🔍 Exploratory analysis: how do fake and true news differ?

| Feature (titles) | Fake | True |
|---|---|---|
| Average length | ~94 characters | ~65 characters |
| Titles with at least one `!` | 13.9% | 0.08% |
| Uppercase letters (average) | 36.4% | 6.7% |
| Typical frequent words | *video, watch, breaking, hillary* | *says, senate, court, china* |


⚠️ The **subject** column separates the two classes perfectly (e.g.
`politicsNews` contains only true news), so it was **not used** as a feature
to avoid data leakage.


## 🧹 Text preprocessing

- Lowercasing, removal of punctuation, digits and English stopwords
- Comparison of **stemming** (NLTK Porter) and **lemmatization** (spaCy):
  lemmatization was chosen because it keeps readable word forms
  (stemming produced truncated roots such as *secur* or *intellig*)

## 🤖 Models

Texts were turned into vectors with a **Bag of Words** (`CountVectorizer`,
20,000 terms) and split 80/20 into training and test sets.

| Model | Accuracy | Errors on 8,980 test articles |
|---|---|---|
| Naive Bayes | 95.4% | 410 |
| Multi-Layer Perceptron | 99.2% | 71 |


## 🧐 Are the results too good to be true?

Instead of stopping at the scores, I analysed **what the models had
actually learned**:

- The words most associated with fake news by Naive Bayes include
  *getty*, *https*, *flickr* and *subscribe*: traces of image credits,
  links and editorial formulas of the source websites, not of the language
  of fake news itself (e.g. *getty* appears in 17% of fake articles and in
  only one true article).
- True news are linked to specific events of the collection period
  (*rohingya*, *myanmar*, *puigdemont*).

I then tested both models on **10 new headlines** never seen during training
(5 real ones from BBC, NYT and AP, 5 invented):

- the **MLP classified all of them as fake**, showing that its 99% accuracy
  does not generalise to texts outside the dataset;
- **Naive Bayes** behaved in a more balanced way (6 out of 10 correct) and
  was chosen as the **final model**.

## ⚠️ Limitations

- The dataset comes from a limited set of sources and time periods: the
  models partly learn the sources' style and topics rather than general
  features of fake news.
- The random train/test split may place very similar articles in both sets,
  inflating the scores.
- The models were trained on full article texts but tested on headlines
  only, and on very few examples: these tests are exploratory.
- The classifier is an **experimental prototype**, not a tool able to decide
  by itself whether a piece of news is true.

**Possible improvements:** more varied sources and periods, checking label
quality, evaluation on external datasets.

## 🛠️ Tools

Python · pandas · spaCy · NLTK · scikit-learn · Matplotlib · Seaborn ·
cloudpickle · Google Colab

---

*Project developed by Cristina Zivoli as part of the Master in Data Analytics
(Profession AI).*
