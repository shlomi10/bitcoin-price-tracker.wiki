# 🧪 Testing

## Frameworks Used

- **pytest** – Test runner
- **allure-pytest** – Reporting and test tagging
- **pytest-mock** – Mocks for isolating dependencies

## Structure

```text
tests/
├── test_tracker.py         # Tests for the BTC tracker logic
├── test_email_sender.py    # Mocks SMTP and verifies email logic
├── test_graph_generator.py # Validates the graph PNG is created
```



## Example

```python
@allure.suite("Email Sender")
@allure.feature("EmailSender.send")
def test_send_email_mocked(tmp_path):
    ...
    sender.send(...)  # using patch for smtplib
    ...

## Running Tests Locally
pytest --alluredir=allure-results
allure serve allure-results


## In CI
All tests run via Docker in GitHub Actions.
Allure report is generated and deployed to GitHub Pages.

---

### ⚙️ Page: `CI-Pipeline`

```markdown
# ⚙️ CI/CD Pipeline

## GitHub Actions Workflow

Location: `.github/workflows/ci.yml`

## Flow:

1. Code pushed to `main`
2. Pulls Docker image or builds locally
3. Mounts volumes for results and output
4. Runs pytest + collects Allure results
5. Generates Allure report
6. Deploys to GitHub Pages

## Secrets Used

- `SMTP_HOST`
- `SMTP_PORT`
- `SENDER_EMAIL`
- `SENDER_PASSWORD`
- `RECIPIENT_EMAIL`
- `API_URL`

## Manual Trigger

You can also trigger via `workflow_dispatch` in the Actions tab.

