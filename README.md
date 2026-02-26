zengbe-backend/
│
├── main.py
├── firebase_config.py
├── requirements.txt
└── serviceAccountKey.json
requirements.txt
fastapi
uvicorn
openai
firebase-admin
python-dotenv
profile
web: uvicorn main:app --host 0.0.0.0 --port 10000
