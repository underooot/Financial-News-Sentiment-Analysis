LSTM deep learning model (TensorFlow/Keras) that classifies company news headlines and articles into Positive, Neutral or Negative market reaction. 85.4% test accuracy on 12K news items across 20 Indian listed companies.

Raw News Data (12,000 articles)
        ↓
Combine Headline + Article Text
        ↓
Label Encoding (Negative / Neutral / Positive)
        ↓
Train-Test Split (70:30, stratified)
        ↓
Tokenisation + Padding (100 tokens)
        ↓
Embedding (64) → LSTM (64) → Dropout (0.3) → Dense (32) → Softmax (3)
        ↓
Training (Adam, EarlyStopping)
        ↓
Evaluation (85.42% accuracy, F1 = 0.85)
        ↓
Predicted Market Reaction
