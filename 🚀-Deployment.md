# 🚀 Deployment

## Live URLs

- 📊 [Allure Report](https://shlomi10.github.io/bitcoin-price-tracker/)
- 🐳 [Docker Hub](https://hub.docker.com/r/shlomi10/bitcoin-tracker)
- ⚡ [Live API](https://bitcoin-tracker.runmydocker-app.com/docs)

## Hosting

- UI hosted via Docker container (FastAPI)
- Allure hosted via GitHub Pages

## Dockerized Hosting (RunMyDocker)

Deployed with external volume mounts and port 8000 exposure:

```Dockerfile
EXPOSE 8000
CMD ["uvicorn", "ui.main:app", "--host", "0.0.0.0", "--port", "8000"]