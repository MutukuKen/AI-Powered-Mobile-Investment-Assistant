# AI-Powered-Mobile-Investment-Assistant
M-Pesa InvestAI is an intelligent assistant that helps retail investors understand NSE market trends, track investment performance, and get financial literacy support using AI. It integrates market data APIs, NLP models, and a lightweight backend service to deliver personalized insights.

# Project Structure
mpesa-invest-ai/
├── backend/
│   ├── main.py
│   ├── models/
│   │   └── nlp_model.py
│   ├── api/
│   │   ├── market_data.py
│   │   └── portfolio.py
│   ├── utils/
│       └── helpers.py
├── frontend/
│   ├── app.py (streamlit) OR
│   └── src/ (react app)
├── data/
│   └── sample_portfolio.json
├── tests/
│   ├── test_api.py
│   └── test_model.py
├── diagrams/
│   └── architecture.png
├── README.md
└── requirements.txt
