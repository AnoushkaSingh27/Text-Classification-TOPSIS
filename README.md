# 📊 Text Classification Using Hugging Face Models with TOPSIS Ranking

##  Project Overview
This project compares multiple transformer-based text classification models using the **TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)** method to determine the best-performing model.

The models are evaluated based on:
- Accuracy
- Precision
- Recall
- F1-score
- Inference Time
- Model Size

The IMDb movie review dataset is used for sentiment classification.

---

##  Models Used
- BERT (`bert-base-uncased`)
- DistilBERT (`distilbert-base-uncased`)
- RoBERTa (`roberta-base`)
- ALBERT (`albert-base-v2`)
- ELECTRA (`google/electra-base-discriminator`)

---

##  Dataset
- Dataset: IMDb Movie Reviews
- Source: Hugging Face (`stanfordnlp/imdb`)
- Task: Binary Text Classification
- Training Samples: 800
- Testing Samples: 300

---

##  Methodology

1. Load and preprocess dataset
2. Tokenize text using Hugging Face tokenizer
3. Fine-tune transformer models (with frozen encoders)
4. Evaluate models using:
   - Accuracy
   - Precision
   - Recall
   - F1-score
   - Inference Time
   - Model Size
5. Apply TOPSIS to rank models
6. Visualize and compare results

---

##  TOPSIS Criteria

| Criterion | Type |
|----------|------|
| Accuracy | Benefit |
| Precision | Benefit |
| Recall | Benefit |
| F1-score | Benefit |
| Inference Time | Cost |
| Model Size | Cost |

---

##  Results

The TOPSIS ranking identifies the best-performing model based on multiple evaluation criteria.

 **Top Model:** ALBERT
 **Reason:** Best trade-off between accuracy and efficiency
