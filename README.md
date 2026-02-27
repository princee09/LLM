# 🧠 Hinglish LLM — Fine-Tuning on a Custom Regional Dataset

> **LPU Project | Python & Full Stack Development**  
> Fine-tuning `distilgpt2` on a custom Hinglish (Hindi + English) corpus using HuggingFace Transformers & PyTorch.

---

## 📁 Project Structure

```
LLM_Fine_Tune/
├── data/
│   ├── raw/                    # hinglish_corpus.txt (your dataset)
│   ├── cleaned/                # Deduplicated, normalized text
│   └── splits/                 # train.txt + val.txt
│
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_model_selection.ipynb
│   ├── 04_fine_tuning.ipynb
│   └── 05_evaluation.ipynb
│
├── src/
│   ├── dataset.py              # Load · clean · split
│   ├── train.py                # Fine-tuning with HuggingFace Trainer
│   ├── evaluate.py             # Perplexity + before/after comparison
│   └── inference.py            # CLI text generation
│
├── models/
│   ├── fine_tuned/             # Saved model checkpoints
│   ├── loss_plot.png           # Training curve
│   └── evaluation_results.json
│
├── app/
│   └── app.py                  # Streamlit web demo
│
├── requirements.txt
└── README.md
```

---

## ⚙️ Setup

```bash
# 1. Create a virtual environment (recommended)
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # Linux/Mac

# 2. Install dependencies
pip install -r requirements.txt
```

---

## 🚀 Full Pipeline — Step by Step

### Step 1 — Preprocess Data
```bash
python src/dataset.py
```
Reads `data/raw/hinglish_corpus.txt`, cleans it, and writes `data/splits/train.txt` + `val.txt`.

### Step 2 — Fine-Tune the Model
```bash
python src/train.py
```
Downloads `distilgpt2`, trains on your Hinglish corpus (3 epochs), and saves the model to `models/fine_tuned/`.

> ⏱️ Estimated time: **5–20 min on CPU**, ~2 min on GPU.

### Step 3 — Evaluate (Before vs After)
```bash
python src/evaluate.py
```
Computes perplexity for both base and fine-tuned models, generates qualitative comparisons, and saves a loss plot.

### Step 4 — CLI Inference
```bash
python src/inference.py
```
Interactive terminal: type a Hinglish prompt and get generated text.

### Step 5 — Launch Web Demo
```bash
streamlit run app/app.py
```
Opens a browser UI with text generation controls, evaluation dashboard, and project overview.

---

## 📊 Before vs After (Example)

| Prompt | Base Model Output | Fine-Tuned Output |
|---|---|---|
| `Aaj ka din bahut` | `Today is a wonderful day to...` | `Aaj ka din bahut accha tha, yaar...` |
| `Yaar, tu kahan` | `You are here to help...` | `Yaar, tu kahan tha, main dhundh raha tha...` |

---

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Language | Python 3.9+ |
| Deep Learning | PyTorch |
| NLP Framework | HuggingFace Transformers |
| Model | distilgpt2 (82M params) |
| Web UI | Streamlit |
| Dataset | Custom Hinglish Corpus |
| Version Control | Git & GitHub |

---

## 🔄 Bring Your Own Dataset

Drop any file into `data/raw/` and update the path in `src/dataset.py`:
- **`.txt`** — one sentence per line
- **`.csv`** — must have a `text` column
- **`.json`** — list of strings or objects with `"text"` key

---

## 📓 Run Notebooks

```bash
jupyter notebook
```
Open notebooks in order: `01` → `02` → `03` → `04` → `05`.

---

## 👤 Author

**Lovely Professional University**  
Course: Python & Full Stack Development  
Model: `distilgpt2` | Dataset: Hinglish Corpus
