# 🔐 Environment Variables

All secrets are passed via `.env` file or GitHub Actions secrets.

## Required Variables

```env
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SENDER_EMAIL=your@email.com
SENDER_PASSWORD=secret
RECIPIENT_EMAIL=target@email.com
API_URL=https://api.coindesk.com/v1/bpi/currentprice/BTC.json
```

These are injected into Docker containers and read by the app during execution.
