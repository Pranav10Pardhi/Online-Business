# Pravav AI Portfolio

## Run locally
```bash
pip install -r requirements.txt
python app.py
```

## Add OpenAI key
Copy `.env.example` to `.env` and add your API key.

## Deploy on Render
Build command:
```bash
pip install -r requirements.txt
```

Start command:
```bash
gunicorn app:app
```
