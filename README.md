# Log Classification System

A hybrid NLP-based system that classifies unstructured system log messages into predefined categories using multiple classification approaches.

## Technologies Used
- Python
- NLP
- Regex
- Sentence Transformers
- Scikit-learn
- Logistic Regression
- Groq API (LLM)
- FastAPI

## Classification Approaches
1. **Regex-based Classification** – Rule-based pattern matching.
2. **BERT-based Classification** – Sentence embeddings with Logistic Regression.
3. **LLM-based Classification** – Context-aware classification using Groq API.

## Project Structure
- `classify.py` – Main classification logic.
- `processor_regex.py` – Regex-based classifier.
- `processor_bert.py` – BERT-based classifier.
- `processor_llm.py` – LLM-based classifier.
- `server.py` – FastAPI application.
- `training/` – Model training scripts.
- `models/` – Trained model artifacts.
- `resources/` – Project resources.

## Setup
Install dependencies:

```bash
pip install -r requirements.txt
```

Configure your Groq API key using an environment variable before running the LLM-based classifier.

