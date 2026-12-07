# Natural Language Processing (ITAI 2373)

## About the course

This course teaches how computers read, understand and generate human language. It starts with cleaning raw text and ends with large language models and conversational AI. The running example is a news-analysis system, so every technique is tied to a real use case.

## What I learned

- **Text preprocessing:** cleaning, tokenization, stop words, stemming and lemmatization.
- **Audio basics:** how speech is represented and prepared before it becomes text.
- **Text representation:** bag of words, TF-IDF and word embeddings, and when to use each.
- **Part-of-speech tagging, syntax parsing and semantic analysis:** using spaCy and NLTK to extract structure from sentences.
- **Sentiment and emotion analysis:** measuring the tone of a text.
- **Text classification and named entity recognition (NER):** training an SVM classifier on news categories and extracting people, places and organizations.
- **Topic modeling, large language models, machine translation and conversational AI:** the modern end of the pipeline.
- **Software structure:** building each function in its own notebook, exporting it to a Python module, and combining the modules into one system.

## Assignments

### Labs

All labs are in [Labs/](Labs/).

| Lab | Topic | File |
|---|---|---|
| L02 | Text preprocessing | [L02_Text_Preprocessing_JorgePeguero_ITAI2373.ipynb](Labs/L02_Text_Preprocessing_JorgePeguero_ITAI2373.ipynb) |
| L04 | Text representation | [L04_Text_Representation_JorgePeguero_ITAI2373.ipynb](Labs/L04_Text_Representation_JorgePeguero_ITAI2373.ipynb) |
| L05 | Part-of-speech tagging | [L05_POS_Tagging_JorgePeguero_ITAI2373.ipynb](Labs/L05_POS_Tagging_JorgePeguero_ITAI2373.ipynb) |
| L07 | Sentiment and emotion analysis | [L07_Sentiment_Emotion_Analysis_JorgePeguero_ITAI2373.ipynb](Labs/L07_Sentiment_Emotion_Analysis_JorgePeguero_ITAI2373.ipynb) |

### Midterm: NewsBot Intelligence System

Folder: [Midterm_NewsBot/](Midterm_NewsBot/)

A system that reads news articles, cleans them, classifies them into six categories (politics, sport, technology, business, entertainment, health), analyzes sentiment, and finds patterns with TF-IDF, POS tagging and syntax parsing. It uses the public BBC News dataset (2,225 articles).

- `Notebooks/`: one notebook per function, and `NewsBotAgent.ipynb` that combines them.
- `newsbot/`: the same functions exported as Python modules, plus the trained SVM model and vectorizer.
- `data/`: the BBC News train and test files.
- [Reflection and approach (PDF)](Midterm_NewsBot/NewsBot_ReflectionAndApproach_JorgePeguero.pdf)
- [Project description](Midterm_NewsBot/MIDTERM_PROJECT_DESCRIPTION.md)

### Final project: NewsBot Intelligence System (extended)

Folder: [Final_Project_NewsBot/](Final_Project_NewsBot/)

The midterm system extended with named entity recognition, language detection, summarization, translation and intent detection.

- `Notebooks/` and `newsbot/`: notebooks and the exported modules.
- `data/`: BBC News train and test files.
- `deliverables/`: [executive summary](Final_Project_NewsBot/deliverables/FP_ExecutiveSummary_JorgePeguero_ITAI23732.pdf), [reflective journal](Final_Project_NewsBot/deliverables/FP_ReflectiveJournal_JorgePeguero_ITAI2373.pdf), [technical document](Final_Project_NewsBot/deliverables/FP_TechinchalDoc_JorgePeguero_ITAI2373.pdf), and a text file with the [video presentation link](Final_Project_NewsBot/deliverables/FP_VideoPresentation_JorgePeguero_ITAI2373.txt).
- [Assignment brief](Final_Project_NewsBot/FinalProject_Assignment_Brief_ITAI2373.pdf)

## How to run

```bash
cd Final_Project_NewsBot        # or Midterm_NewsBot
pip install -r requirements.txt
python -m spacy download en_core_web_sm
jupyter notebook Notebooks/NewsBotAgent.ipynb
```

The notebooks were developed in Google Colab and load the data from the `data/` folder.

## Data notes

The BBC News train and test CSV files are included, so the notebooks run without any download. The dataset is public ([BBC News Classification](https://www.kaggle.com/c/learn-ai-bbc)). The larger combined `bbc_news.csv` file and the video presentation are not included because of their size.

The L03 audio lab is not included because its notebook with embedded audio is over 50 MB.
