# Sentira — Emotion Detection from Text

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/TensorFlow-2.17-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/FastAPI-0.115-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Model-BiGRU-8A2BE2?style=for-the-badge" alt="BiGRU">
</p>

<p align="center">
  <b>Sentira</b> is a text-based emotion detection application that uses a Bidirectional GRU (BiGRU) neural network to predict the emotion expressed in a sentence.
  <br>
  Enter a sentence, get the predicted emotion, and inspect the model's confidence scores across all six classes.
</p>

<p align="center">
  <a href="#-features">Features</a> ·
  <a href="#-how-it-works">How It Works</a> ·
  <a href="#-run-locally">Run Locally</a> ·
  <a href="#-api-reference">API</a> ·
  <a href="#-project-structure">Project Structure</a>
</p>

---

## 🔎 Live Demo

> Add your current deployed application URL here if it differs from the repository's deployment address.

## ✨ Features

- **Six emotion classes:** sadness, joy, love, anger, fear, and surprise.
- **BiGRU model:** uses a bidirectional recurrent neural network for text classification.
- **Text preprocessing:** lowercasing, character filtering, and whitespace normalization.
- **Sequence processing:** tokenizes input and pads/truncates sequences to 50 tokens.
- **Confidence breakdown:** returns the predicted class and a probability score for every emotion.
- **Web interface:** provides a text-entry experience and visualizes the prediction.
- **REST API:** exposes prediction and health-check endpoints through FastAPI.

## 🧠 Emotion Classes

| Emotion | Label |
|---|---|
| 😢 | Sadness |
| 😄 | Joy |
| ❤️ | Love |
| 😠 | Anger |
| 😨 | Fear |
| 😲 | Surprise |

## 🖥️ Application Preview

The web interface includes a text input area, an emotion reveal panel, a confidence indicator, and a probability breakdown for all classes.

<!-- Add a screenshot committed to your repository, for example: assets/sentira-preview.png -->
<!--
<p align="center">
  <img src="assets/sentira-preview.png" alt="Sentira application preview" width="850">
</p>
-->

## ⚙️ How It Works

1. **Input:** The user submits a sentence through the web interface.
2. **Preprocessing:** The API lowercases the text, removes apostrophes and unsupported characters, and normalizes whitespace.
3. **Tokenization:** The saved Keras tokenizer converts the cleaned text into integer sequences.
4. **Padding:** The sequence is padded or truncated to a maximum length of 50 tokens.
5. **Inference:** The loaded BiGRU model predicts class probabilities.
6. **Result:** The API returns the most likely emotion, its confidence, and scores for all six emotion classes.

## 🧰 Tech Stack

| Area | Technology |
|---|---|
| Language | Python |
| Deep Learning | TensorFlow / Keras |
| Model Architecture | Bidirectional GRU (BiGRU) |
| API | FastAPI, Pydantic |
| Numerical Processing | NumPy |
| Frontend | HTML, CSS, JavaScript |
| Model Artifacts | Keras model, Pickle tokenizer |

## 🚀 Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/chiragsamaiya05-design/Sentira.git
cd Sentira
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Start the API server

```bash
uvicorn main:app --reload
```

### 5. Open Sentira

- Web application: [http://127.0.0.1:8000](http://127.0.0.1:8000)
- Interactive API documentation: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
- Health check: [http://127.0.0.1:8000/health](http://127.0.0.1:8000/health)

> The application loads the trained model and tokenizer from the `Artifacts/` directory when the FastAPI application starts. Keep both artifact files in that location.

## 🔌 API Reference

### `GET /`

Serves the Sentira web interface.

### `GET /health`

Checks whether the API is running and whether the model and tokenizer have loaded.

**Example response**

```json
{
  "status": "Server is running",
  "model_loaded": true
}
```

### `POST /predict`

Predicts the emotion expressed in the supplied text.

**Request body**

```json
{
  "text": "I feel so happy and excited"
}
```

**Example response shape**

```json
{
  "text": "I feel so happy and excited",
  "predicted_emotion": "joy",
  "confidence": 0.92,
  "all_probabilites": {
    "sadness": 0.01,
    "joy": 0.92,
    "love": 0.03,
    "anger": 0.01,
    "fear": 0.01,
    "surprise": 0.02
  }
}
```

The probability values above are illustrative; actual predictions depend on the input and trained model. The response field is named `all_probabilites` in the current API implementation.

## 📁 Project Structure

```text
Sentira/
├── Artifacts/
│   ├── BiGRU_model.keras
│   └── tokenizer.pkl
├── static/
│   ├── index.html
│   ├── style.css
│   └── script.js
├── final_clean (1).ipynb
├── main.py
├── requirements.txt
├── runtime.txt
└── .gitignore
```

## 📊 Model Notes

- **Architecture:** Bidirectional GRU (BiGRU).
- **Output classes:** 6 emotions.
- **Maximum sequence length:** 50 tokens.
- **Preprocessing:** lowercase conversion, apostrophe removal, non-alphanumeric character filtering, and whitespace normalization.

The project reports **96% accuracy** for the BiGRU model in its project results. The exact evaluation split, dataset details, and additional metrics should be documented alongside the training notebook if you want readers to reproduce and independently assess this result.

## 🔮 Possible Improvements

- Add a confusion matrix and per-class precision, recall, and F1-score to the model evaluation.
- Document the dataset source, class distribution, and train/validation/test methodology.
- Add automated API tests and input validation tests.
- Improve model monitoring and add structured logging.
- Add deployment instructions and a reproducible environment specification.

## ⚠️ Disclaimer

Sentira provides machine-learning predictions based on text patterns. It does not understand a person's full emotional state and should not be used for psychological diagnosis, clinical assessment, or high-stakes decisions.

## 👨‍💻 Author

**Chirag Samaiya**

- GitHub: [@chiragsamaiya05-design](https://github.com/chiragsamaiya05-design)

---

<p align="center">
  Built with Python, TensorFlow, and FastAPI.
  <br>
  <a href="https://github.com/chiragsamaiya05-design/Sentira">Back to repository ↑</a>
</p>
