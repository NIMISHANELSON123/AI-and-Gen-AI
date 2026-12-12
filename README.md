
# AI Paraphrasing Tool

This project is a simple paraphrasing tool built in Python using PyTorch and Hugging Face Transformers (`Vamsi/T5_Paraphrase_Paws`). It takes a paragraph, splits it into sentences, paraphrases them, checks basic grammar and fluency, and calculates evaluation scores.

## What This Project Does
- Loads a pre-trained T5 paraphrasing model and runs it in a Jupyter Notebook.
- Splits input paragraphs into sentences and paraphrases them.
- Checks grammar/fluency and computes BLEU, ROUGE, Semantic Similarity, and Originality scores on 3 sample paragraphs (AI & Technology, Education & Learning, and Productivity & Daily Routine).
- Prints a final evaluation report at the end.

## Files in This Repository
- `AI and Gen AI Module End Assessment.ipynb` — Main notebook with code, explanations, and step-by-step observations.
- `README.md` — Project overview.

## How to Run
1. Install the required libraries:
   `pip install transformers torch sentencepiece nltk spacy language-tool-python scikit-learn rouge-score pandas`
2. Open `AI and Gen AI Module End Assessment.ipynb` in Jupyter and run the cells in order from top to bottom.

## Results Summary (3 Paragraphs)
- Average BLEU: `0.9685`[span_0](start_span)[span_0](end_span)
- Average ROUGE-1 (F1): `0.9949`[span_1](start_span)[span_1](end_span)
- Average ROUGE-L (F1): `0.9949`[span_2](start_span)[span_2](end_span)
- Average Semantic Similarity: `0.9736`[span_3](start_span)[span_3](end_span)
- Average Originality: `0.0104`[span_4](start_span)[span_4](end_span)
- Total Grammar/QC Issues: `3`[span_5](start_span)[span_5](end_span)
