# Installation

### 1. Install Dependencies

```bash
pip install pandas numpy scikit-learn matplotlib seaborn nltk emoji
```

### 2. Download NRC Emotion Lexicon

Download the **NRC Emotion Lexicon (Version 0.92)** from the official authors' website:

[Download NRC Emotion Lexicon](https://saifmohammad.com/WebPages/NRC-Emotion-Lexicon.htm)

Extract the downloaded ZIP file and place `NRC-Emotion-Lexicon-Wordlevel-v0.92.txt` in the `data/` folder.

*Note: Available for non-commercial research and educational use. Please cite the original authors when using this resource.*

### 3. Run Notebooks in Order

1. `01_eda.ipynb`
2. `02_preprocessing.ipynb`
3. `03_approach1_lexicon_rules.ipynb`
4. `04_approach2_bow_logreg.ipynb`
5. `05_approach3_tfidf_cosine.ipynb`
6. `06_approach4_tfidf_logreg.ipynb`
7. `07_comparison.ipynb`