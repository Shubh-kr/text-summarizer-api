# 🚀 Text Summarizer API

This is a text summarization service using HuggingFace's BART model. It exposes both a REST API and a Streamlit UI.

## 🧪 How to Run
```bash
git clone https://github.com/Shubh-kr/text-summarizer-api.git
cd text-summarizer-api
pip install -r requirements.txt

# API
uvicorn src.main:app --reload

# Streamlit UI
streamlit run streamlit_app.py
```

## 🐳 Docker
```bash
docker build -t text-summarizer .
docker run -p 8000:8000 text-summarizer
```

## 🧪 Test
```bash
pytest
```

## 🔗 Endpoints
- `POST /summarize` → Accepts `{"text": "..."}` and returns `{"summary": "..."}`

The summary comes from `facebook/bart-large-cnn` with `max_length=130` and `min_length=30` tokens, so very short inputs are padded out rather than shortened.

### Example

```bash
curl -X POST http://localhost:8000/summarize \
  -H "Content-Type: application/json" \
  -d '{"text": "The city council met on Tuesday to discuss the new public transport plan. Members agreed to add three bus routes connecting the northern suburbs to the central station, extend weekday service hours until midnight, and introduce a single ticket valid across buses and trams. The changes will be phased in over the next six months, starting with the new routes in March. Council members said the plan responds to resident surveys showing long waits and poor late-night coverage."}'
```

Response (illustrative, not from a real run; the exact wording depends on the model):

```json
{
  "summary": "The city council agreed to add three bus routes connecting the northern suburbs to the central station. Weekday service will run until midnight and a single ticket will cover buses and trams. The changes will be phased in over six months."
}
```

An empty or whitespace-only `text` returns HTTP 400:

```json
{"detail": "Input text is empty"}
```

Interactive docs are at `http://localhost:8000/docs` while the API is running.

## 📦 Tech Stack
Python, FastAPI, Streamlit, Transformers (BART), GitHub Actions

## 📄 License
MIT
