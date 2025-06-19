# 📦 Project Structure

```text
.
├── business_logic/
│   ├── logger.py
│   └── tracker.py
├── utils/
│   ├── email_sender.py
│   └── graph_generator.py
├── ui/
│   └── main.py          # FastAPI UI
├── tests/
│   └── test_*.py        # pytest tests
├── output/
│   └── price.json       # Saved BTC data
├── .env                 # Environment variables (excluded)
├── requirements.txt
├── Dockerfile
├── Dockerfile.api
├── docker-compose.yml
└── main.py              # Entrypoint to logic
```



## Key Components

- **business_logic/** – Core logic (fetch, log)
- **utils/** – Helpers (email, graph)
- **ui/** – FastAPI UI
- **tests/** – Automated test suite
