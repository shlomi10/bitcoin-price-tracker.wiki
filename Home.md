# Bitcoin Price Tracker

A complete solution for tracking Bitcoin price, with full automation, testing, and deployment:

## Features

- ⛓️ API fetch from CoinGecko
- 📈 Graph generation using matplotlib
- ✉️ Email sending with attachment (graph + data)
- 🧪 Test automation using `pytest`, `pytest-mock`, and `allure-pytest`
- 🐳 Dockerized setup for running locally or in CI
- 🌐 FastAPI UI with auto-generated `/docs`
- 🚀 CI pipeline with GitHub Actions
- 📊 Allure test reporting hosted via GitHub Pages

## Links

- [GitHub Repo](https://github.com/shlomi10/bitcoin-price-tracker)
- [Live API](https://bitcoin-tracker.runmydocker-app.com/docs)
- [Allure Report](https://shlomi10.github.io/bitcoin-price-tracker/)
- [Docker Image](https://hub.docker.com/r/shlomi10/bitcoin-tracker)

## Usage

- `docker-compose up` — run API and background service
- `.env` required with credentials (see README)
- Visit `/docs` for FastAPI Swagger UI

## Folder Structure

```text
bitcoin-price-tracker/
├── business_logic/
│   ├── tracker.py
│   └── logger.py
├── ui/
│   └── main.py
├── utils/
│   ├── graph_generator.py
│   └── email_sender.py
├── tests/
│   ├── test_tracker.py
│   ├── test_graph_generator.py
│   └── test_email_sender.py
├── Dockerfile
├── Dockerfile.api
├── docker-compose.yml
├── requirements.txt
├── .env.example
└── main.py
```

