# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies
pip install -r requirements.txt

# Run the application (with hot reload)
python start.py

# Run without hot reload
python -m app.main

# Docker
docker-compose up -d
```

There are no test or lint commands defined in this project.

## Architecture

This is an async Python API service that scrapes watermark-free video/image data from Douyin (抖音), TikTok, and Bilibili. It exposes two interfaces simultaneously via a single FastAPI app:

- **REST API** (`/api/*`) — documented at `/docs` and `/redoc`
- **Web UI** (mounted at `/`) — a PyWebIO interactive interface for browser-based link parsing

### Request flow

```
URL input → HybridCrawler (detects platform) → platform-specific crawler → signature util (X-Bogus / A-Bogus) → platform API → parsed response
```

### Layer breakdown

- **`app/main.py`** — FastAPI app entry point; mounts the API router and PyWebIO ASGI app; reads `config.yaml` for host/port/docs URLs
- **`start.py`** — launches uvicorn with `reload=True`; import `app.main` for the app object
- **`app/api/router.py`** — FastAPI route definitions, organized under tag groups: `Hybrid-API`, `Douyin-Web-API`, `TikTok-Web-API`, `TikTok-App-API`, `Bilibili-Web-API`, `iOS-Shortcut`, `Download`
- **`app/web/app.py`** — PyWebIO `MainView` class rendering the browser UI
- **`crawlers/base_crawler.py`** — `BaseCrawler`: shared async HTTPX client with semaphore-based concurrency control, retry logic, and HTTP error classification into typed exceptions (`APIConnectionError`, `APIRateLimitError`, etc.)
- **`crawlers/hybrid/hybrid_crawler.py`** — `HybridCrawler`: detects URL platform and delegates to the correct crawler
- **`crawlers/{platform}/web/web_crawler.py`** — platform-specific crawlers (inherit `BaseCrawler`)
- **`crawlers/{platform}/web/endpoints.py`** — hardcoded platform API endpoint URLs
- **`crawlers/{platform}/web/models.py`** — Pydantic response models
- **`crawlers/{platform}/web/utils.py`** — cookie/header management per platform
- **`crawlers/douyin/web/xbogus.py`** and **`abogus.py`** — signature algorithms required to bypass Douyin's request validation
- **`crawlers/utils/api_exceptions.py`** — custom exception hierarchy
- **`crawlers/utils/logger.py`** — shared logger instance

### Key configuration

**`config.yaml`** (root) — controls host IP/port, docs URLs, download path/prefix, PyWebIO theme, and iOS shortcut metadata.

**`crawlers/{platform}/web/config.yaml`** — per-platform cookies and session tokens. **These must be updated with valid browser cookies when Douyin/TikTok risk-control blocks requests.** This is the most common reason crawlers fail.

### Signature algorithms

Douyin requests require generating `X-Bogus` (`xbogus.py`) and `A-Bogus` (`abogus.py`) parameters. TikTok uses similar signing. These are reverse-engineered from the platform JS and must be kept up to date as platforms update their anti-bot measures.
