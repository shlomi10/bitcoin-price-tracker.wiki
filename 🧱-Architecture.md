# 🧱 Project Architecture

This project is structured into modular components for separation of concerns and clarity.

## Overview

The Bitcoin Price Tracker is composed of:

- **main.py** – Entrypoint script for scheduled tracking and sending.
- **business_logic/** – Core components for tracking BTC price and logging it.
- **utils/** – Utility layer for:
  - Email sending
  - Graph generation
- **ui/** – FastAPI web server for serving a UI and API endpoints
- **tests/** – Contains automated unit tests and integration tests using pytest and Allure

## FastAPI (UI)

- Located in `ui/main.py`
- Accessible at `/docs`
- Exposes:
  - `/orders`: Returns current BTC data (JSON)
  - `/price`: Raw latest price
  - `/log`: BTC price log
  - `/graph`: Graph PNG

## CI Pipeline

- GitHub Actions:
  - Runs on every push to `main`
  - Executes full pytest suite
  - Collects Allure results
  - Generates and publishes Allure report to GitHub Pages

## Docker Setup

- Two Dockerfiles:
  - `Dockerfile` – CLI for automation
  - `Dockerfile.api` – FastAPI web server
- `docker-compose.yml` runs both in parallel

## Data Flow

1. Tracker pulls BTC price from CoinGecko
2. Saves log to `price.json`
3. Generates PNG graph with `matplotlib`
4. Sends email (SMTP) with graph + JSON
5. UI exposes endpoints to access data
