# x-agent

An autonomous, algorithm-aware X (Twitter) account manager built with Python, Playwright, SQLite, Gemini, and the X API v2. It separates read-only browser observation (using a persistent Chromium profile) from API-based publishing, with shadow mode, safety caps, and an SQLite audit trail.

> **Project status:** Core configuration, SQLite persistence, X API v2 publisher (with shadow mode and safety gates), Gemini client adapter, and P1 browser perception collectors are implemented. The autonomous decision, scoring, feedback, and scheduler layers (`src/brain/`, `src/feedback/`, `src/oracle_weights/`, and `main.py run`) are currently stubs outlined in [PLAN.md](PLAN.md).

## Key Features

- **Validated Configuration & Brand Bible**: Loads runtime settings (`config/settings.yaml`), brand guidelines (`config/brand_bible.yaml`), and environment variables (`.env`) via Pydantic models in `src/config.py`.
- **SQLite Audit Trail**: Persists `drafts`, `posts`, `metrics`, `observations`, `trends`, `learnings`, and `sessions` in `data/xagent.db` (`src/db.py`).
- **Read-Only Browser Perception**: Uses Playwright with a persistent Chromium profile (`chrome_profile/`) and configurable action jitter (`src/perception/`) to collect:
  - **Self metrics** (`observe-self`): recent posts and engagement counts (views, likes, reposts, replies, quotes, bookmarks) for the configured handle.
  - **Niche context** (`observe-niche`): live search tweets and engagement snapshots for a target query.
  - **Trend radar** (`observe-trends`): X Explore trending topics scored for overlap against `brand_bible.yaml` niche and themes.
  - **Bilingual metric parsing**: Parses compact English and Turkish counts (`1.2K`, `4 B`, `3,1 Mn`, etc.) via `src/perception/parse.py`.
- **Guarded Publishing (`src/action/publisher.py`)**:
  - **Shadow mode (`shadow_mode: true` by default)**: Writes drafts and shadow post records to SQLite without calling the X API.
  - **Non-bypassable safety gates**: Enforces a file-based kill switch (`data/KILL_SWITCH`), daily live post cap (`daily_post_cap`), minimum interval between live posts (`min_post_interval_minutes`), and single-post 280-character validation.
  - **Live posting**: Publishes single posts via `tweepy.Client.create_tweet` (X API v2) when `shadow_mode` is `false`.
- **Gemini Client Adapter (`src/llm/gemini.py`)**: Wraps `google-genai` for `flash`, `pro`, and multimodal `vision` requests with RPM/RPD throttling and retry backoff.

## Tech Stack

- **Language & Runtime**: Python 3 (`asyncio`, `sqlite3`, `argparse`)
- **Browser Automation**: Playwright (Chromium persistent context)
- **Publishing**: Tweepy (X API v2)
- **LLM**: Google GenAI SDK (`google-genai`)
- **Config & Validation**: Pydantic, PyYAML, `python-dotenv`
- **Planned / Dependencies**: `APScheduler`, `scikit-learn` (for upcoming scheduling and feedback calibration phases)

## Project Structure

```text
x-agent/
├── config/
│   ├── brand_bible.yaml        # Niche, voice, themes, no-go topics, goals
│   └── settings.yaml           # Runtime settings, model names, safety caps, shadow_mode
├── src/
│   ├── main.py                 # CLI entrypoint
│   ├── config.py               # Pydantic config & Brand Bible loader
│   ├── db.py                   # SQLite repository & schema management
│   ├── action/
│   │   └── publisher.py        # Shadow & live X API v2 publisher with safety gates
│   ├── llm/
│   │   ├── gemini.py           # Throttled Gemini Flash/Pro/Vision client
│   │   └── prompts.py          # Prompt templates
│   ├── perception/
│   │   ├── browser.py          # Persistent Playwright Chromium session manager
│   │   ├── observe_self.py     # Own profile tweet & metric collector
│   │   ├── observe_niche.py    # Niche search tweet collector
│   │   ├── trends.py           # Explore trend collector & cold-start niche scoring
│   │   ├── parse.py            # Compact number & engagement metric parser
│   │   └── selectors.py        # Centralized X DOM selectors
│   ├── brain/                  # Planned decision & content modules (stub)
│   ├── feedback/               # Planned feedback & calibration modules (stub)
│   └── oracle_weights/         # Planned algorithm weight mappings (stub)
├── x-algorithm-main/           # Reference copy of X's open-source For You algorithm
├── PLAN.md                     # Detailed architecture & phase roadmap (Turkish)
├── IMPLEMENTATION_PROMPT.md    # Implementation specification
├── requirements.txt            # Python dependencies
└── .env.example                # Required environment variable template
```

## Getting Started

### 1. Installation

```bash
git clone https://github.com/caglarkc/x-agent.git
cd x-agent
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/playwright install chromium
cp .env.example .env
```

### 2. Configuration

Populate `.env` with your local credentials (never commit `.env`):

| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | Google Gemini API key for `google-genai` |
| `X_API_KEY` | X API consumer key (required when `shadow_mode: false`) |
| `X_API_SECRET` | X API consumer secret (required when `shadow_mode: false`) |
| `X_ACCESS_TOKEN` | X API access token (required when `shadow_mode: false`) |
| `X_ACCESS_SECRET` | X API access token secret (required when `shadow_mode: false`) |
| `X_USERNAME` | Optional X handle fallback if `account.x_username` is unset |

Review `config/settings.yaml` and `config/brand_bible.yaml` before running:
- Keep `shadow_mode: true` in `config/settings.yaml` until you intend to publish live posts.
- Set `account.x_username` in `config/settings.yaml` (or `X_USERNAME` in `.env`) for self-observation.
- Create the file `data/KILL_SWITCH` at any time to immediately block all publishing attempts.

### 3. Usage

Initialize the database and store your X login session in the persistent Chromium profile:

```bash
.venv/bin/python -m src.main db-init
.venv/bin/python -m src.main login
```

Run a smoke test post (records a `shadow_post_planned` draft and `shadow` post row in SQLite when `shadow_mode: true`):

```bash
.venv/bin/python -m src.main test-post --text "hello world"
```

Run browser observation commands (uses the persistent profile in `chrome_profile/`):

```bash
.venv/bin/python -m src.main observe-self --username your_handle --limit 10
.venv/bin/python -m src.main observe-trends --limit 20
.venv/bin/python -m src.main observe-niche "AI agents" --limit 20
.venv/bin/python -m src.main observe
```

> Note: `.venv/bin/python -m src.main run` is reserved for the future autonomous scheduler and currently exits with a placeholder notice.
