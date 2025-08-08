# 🧠 Shakespear-text-generation-NLP using LSTM

This project implements a character-level text generation model using **LSTM (Long Short-Term Memory)** networks in **TensorFlow/Keras**. The model learns to predict the next character in a sequence and can generate realistic-looking text in the style of the training data.

---

## 🔧 How It Works

1. **Preprocessing:**
   - Raw text is converted to lowercase.
   - A character-to-index mapping (`char_to_indx`) is created.
   - Input sequences of fixed length (`seq_len`) are generated.

2. **Model Architecture:**
   - Embedding layer
   - LSTM layers
   - Dense output with softmax activation

3. **Training:**
   - The model learns to predict the next character given a sequence.
   - Trained using categorical cross-entropy and Adam optimizer.

4. **Generation:**
   - Given a seed (e.g., "once upon"), it predicts one character at a time.
   - Sampling with temperature is used for more creative output.
