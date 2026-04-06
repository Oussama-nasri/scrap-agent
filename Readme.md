# Scraping Agent

An AI-powered scraping agent that takes a URL and a plain-English intent,
then generates, lints, and executes a working Python scraper — automatically.

## Architecture

```
User (URL + intent)
        │
   Orchestrator (LangGraph)
        │
   ┌────▼────┐    MCP tools
   │  fetch  │◄── fetch_page
   └────┬────┘
        │
   ┌────▼────┐
   │  clean  │◄── web_cleaner
   └────┬────┘
        │
   ┌────▼────┐
   │  schema │    (LLM – no tool)
   └────┬────┘
        │
   ┌────▼────┐
   │ codegen │◄── lint_scraper, generate_files, get_project_structure
   └────┬────┘
        │
   ┌────▼────┐
   │ execute │◄── run_scraper
   └────┬────┘
        │
   success? ──No──► back to codegen (max N retries)
        │
       Yes
        │
   output/<project>/
```

## Setup

```bash
# 1. Clone and enter the project
git clone <repo> && cd scraping-agent

# 2. Create and activate a virtual environment
python -m venv .venv && source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Install Playwright browsers (only needed for JS-rendered pages)
playwright install chromium

# 5. Configure your API key
cp .env.example .env
# Edit .env and set ANTHROPIC_API_KEY
```

## Usage

```bash
python main.py <url> "<intent>"
```

### Examples

```bash
# Scrape quotes
python main.py https://quotes.toscrape.com "all quote texts and their authors"

# Scrape a product listing
python main.py https://books.toscrape.com "book titles, prices, and star ratings"

# Scrape a news page
python main.py https://news.ycombinator.com "top 10 story titles and their links"
```

## Project Structure

```
scraping-agent/
├── main.py                        # CLI entry point
├── requirements.txt
├── .env.example
├── config/
│   └── settings.py                # Pydantic-settings config
├── mcp_server/
│   ├── server.py                  # FastMCP server (stdio transport)
│   └── tools/
│       ├── fetcher.py             # fetch_page (httpx + playwright)
│       ├── cleaner.py             # web_cleaner (BeautifulSoup)
│       ├── code_tools.py          # generate_files, lint_scraper, get_project_structure
│       └── executor.py            # run_scraper (isolated venv)
└── agents/
    ├── state.py                   # ScrapingState TypedDict
    ├── nodes.py                   # Node factories for each pipeline step
    └── graph.py                   # LangGraph pipeline + retry logic
```

## Configuration

| Variable          | Default                        | Description                        |
|-------------------|--------------------------------|------------------------------------|
| `ANTHROPIC_API_KEY` | (required)                   | Your Anthropic API key             |
| `MODEL_NAME`      | `claude-sonnet-4-20250514`     | Claude model to use                |
| `MAX_RETRIES`     | `3`                            | Max code-gen → execute retry loops |
| `OUTPUT_DIR`      | `output`                       | Where generated projects land      |

## Generated project layout

After a successful run:

```
output/scraping_project/
├── scraper.py        # The generated scraper
├── requirements.txt  # Its dependencies
├── .env              # Placeholder env vars
└── venv/             # Auto-created isolated environment
```