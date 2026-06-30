# Flask DevOps Lab

## Usage

```bash
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

- `/api/health` returns a basic health check showing that the Flask app is running.
- `/api/config` returns the application configuration from `config.json`.
- `/api/report` returns diagnostic information such as hostname, Python version, and uptime.
