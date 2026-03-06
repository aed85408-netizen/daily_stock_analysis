# AGENTS.md

## Cursor Cloud specific instructions

This is a single-process Python application (A-Share Intelligent Stock Analysis System). There are no microservices or separate backends to run.

### Project overview

- **Runtime**: Python 3.10+ (the VM has Python 3.12)
- **Dependencies**: `pip install -r requirements.txt`
- **Database**: SQLite (embedded, auto-created at `./data/stock_analysis.db`)
- **Config**: loaded from `.env` file (copy `.env.example` to `.env`); falls back to defaults if keys are missing

### Running the application

See `README.md` for full CLI usage. Key commands:

```
python3 main.py --dry-run --no-notify    # Fetch data only (no AI, no push)
python3 main.py --no-notify              # Full analysis without push notifications
python3 main.py --stocks 600519          # Analyze specific stock(s)
python3 main.py --market-review          # Market-wide daily review only
```

### Gotchas

- Use `python3` not `python` (the VM does not alias `python` to `python3`).
- The `.env.example` ships with placeholder values like `your_tushare_token_here` for optional keys; these are harmless (the app degrades gracefully), but Tavily/SerpAPI search will log "Unauthorized" warnings if placeholders remain.
- AkShare (primary data source) works without API keys but requires network access to Chinese financial sites; fetches may be slow (~3-5 seconds per stock).
- AI analysis requires at least one of `GEMINI_API_KEY` or `OPENAI_API_KEY` in `.env`. Without either, the app still runs but skips AI analysis.
- Market review (`--market-review`) makes additional AkShare API calls for index data, sector data, and northbound capital flow. Some of these may fail with `RemoteDisconnected` errors in restricted network environments; the app handles this gracefully.
- The `test_env.py` script hardcodes a local proxy (`http://127.0.0.1:10809`); do not run it directly without commenting those lines out or providing a real proxy.

### Linting

No linter is configured in the project. For PEP 8 checks:

```
flake8 --max-line-length=120 *.py data_provider/
```
