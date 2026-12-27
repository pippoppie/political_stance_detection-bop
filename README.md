# Political Stance Detection Toward the Participation of Indonesia in the Board of Peace on Social Media

Stance classification (positive, neutral, negative) of social media data from X, Instagram, TikTok, YouTube, and Reddit, following CRISP-DM.

## Folder Structure
- `notebooks/EDAPREP/`: exploratory analysis and preprocessing
- `notebooks/ML/`: Linear SVM, Logistic Regression, Multinomial Naive Bayes
- `notebooks/DL/`: IndoBERT, IndoBERTweet, XLM-RoBERTa
- `notebooks/Pred/`: analysis of model predictions

## How to Run
1. Open the notebooks in Google Colab (a GPU is recommended for DL).
2. Install dependencies: `pip install -r requirements.txt`
3. Run in order: EDAPREP, ML, DL, Pred.

## Test Results (Macro-F1)
| Model | Macro-F1 |
|---|---|
| IndoBERTweet | 0.847 |
| XLM-RoBERTa | 0.830 |
| IndoBERT | 0.824 |
| Linear SVM | 0.786 |
| Logistic Regression | 0.773 |
| Multinomial Naive Bayes | 0.732 |

Scores measure agreement with silver-standard labels that were not fully validated by humans.

## Data
The dataset is not included in this repository.
