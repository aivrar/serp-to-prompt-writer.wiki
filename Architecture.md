# Architecture

SERP to Prompt Writer is ~18,000 lines of C11 targeting Windows 10+ via the Win32 API. It uses no frameworks — the GUI, threading, HTTP, and NLP are all built from the ground up on top of system APIs and focused libraries.

## Module Map

```
┌─────────────────────────────────────────────────────────────┐
│                        tui.c (~5100)                        │
│         Win32 GUI: 5 tabs, owner-draw, dark theme           │
├─────────────────────┬───────────────────────────────────────┤
│    engine.c (1650)  │          prompt.c (800)               │
│  Pipeline + batch   │    4 templates, export, gap report    │
├─────────┬───────────┴───────────────────────────────────────┤
│         │                  NLP Layer                        │
│         ├── nlp.c (2350)   TF-IDF, n-grams, intent, junk   │
│         ├── onnx_nlp.c (1100)  NER + embeddings (ONNX)     │
│         └── nli.c (620)    BPE tokenizer + zero-shot NLI   │
├─────────┴───────────────────────────────────────────────────┤
│                     Scraping Layer                          │
│  ├── serper.c (200)     Serper API client, pagination      │
│  ├── scraper.c (570)    Gumbo HTML parser, extraction      │
│  └── js_render.c (640)  Chrome DevTools Protocol / WS      │
├─────────────────────────────────────────────────────────────┤
│                   Infrastructure                            │
│  ├── database.c (1050)    SQLite WAL, sessions, URLs       │
│  ├── threadpool.c (200)   Win32 condition-var pool          │
│  ├── resmon.c (230)       CPU/RAM/GPU monitor, NVML        │
│  ├── proxy.c (180)        Round-robin proxy rotation       │
│  ├── filter.c (150)       Domain blocklist                 │
│  ├── config.c (210)       .env parser, key rotation        │
│  ├── utils.c (500)        HTTP, strings, user-agents       │
│  ├── sysinfo.c (145)      Hardware detection               │
│  └── app_log.c (135)      Ring buffer log sink             │
└─────────────────────────────────────────────────────────────┘
```

## Pipeline Phases

### Phase 1: Serper API Search

`serper.c` queries the Serper.dev API for paginated Google results. Each page returns ~10 organic results plus People Also Ask and Related Searches. Results are deduplicated via DJB2 hashing and filtered against the domain blocklist.

### Phase 2: Concurrent Scraping

`engine.c` submits scrape jobs to a Win32 thread pool. Each worker:

1. Fetches the page via libcurl (`utils.c`) with retry and exponential backoff
2. Parses HTML with Gumbo (`scraper.c`) using iterative tree traversal (no recursion limits)
3. Detects JavaScript-heavy pages (< threshold words) and falls back to Chrome DevTools Protocol (`js_render.c`)
4. Extracts: page text, headings (H1-H6), outbound links, internal links, meta tags
5. Saves results to SQLite (`database.c`)

The CDP fallback uses WinHTTP WebSocket to connect to a headless Chrome/Edge browser, navigates to the page, waits for rendering, and extracts the DOM.

### Phase 3: NLP Analysis

Runs on the scraped corpus (SERP pages only — crawled outbound pages are excluded):

1. **TF-IDF** (`nlp.c`) — builds a vocabulary from all pages, scores by tf*df*idf
2. **N-grams** (`nlp.c`) — extracts 2-3 word phrases, filters boilerplate
3. **Three-signal rescoring** (`nlp.c`) — combines WikiFreq + BERT similarity + TF-IDF
4. **Junk filtering** (`nlp.c`) — multi-layer filter removes editorial chrome, author names, URL fragments
5. **NER** (`onnx_nlp.c`) — bert-base-NER with cased WordPiece tokenization
6. **Embeddings** (`onnx_nlp.c`) — all-MiniLM-L6-v2 batch embedding for semantic similarity
7. **NLI** (`nli.c`) — distilbart-mnli zero-shot content type classification
8. **Intent** (`nlp.c`) — heuristic signal detection
9. **Headings** (`nlp.c`) — cross-page pattern analysis with blacklist + BERT pruning

### Phase 4: Prompt Generation

`prompt.c` builds four prompt templates from the NLP results. Template selection is based on content type (the NLI classification determines output format instructions, audience description, and writing style guidance).

### Phase 5: Persistence

- Session JSON saved to SQLite via `database.c`
- Files exported to `output/<keyword>/` (JSON, MD, TXT)
- UI notified via `PostMessage` → `WM_APP+13/14/15`

## Threading Model

- **Main thread** — Win32 message loop, all UI updates
- **Pipeline thread** — one per search/batch, orchestrates the pipeline
- **Scrape pool** — N worker threads (configurable, default = CPU cores), condition-variable synchronization
- **CDP receive threads** — one per browser slot, handles WebSocket timeouts
- **Resource monitor** — background sampling thread at 1Hz
- **Credit check** — async thread for Serper balance queries

All UI updates happen via `PostMessage` from background threads to the main thread. No direct cross-thread UI access.

## Database Schema

Two SQLite databases:

**serp_analyzer.db** (main data, cleared on purge):
- `sessions` — keyword + full JSON analysis data
- `serp_urls` — URL queue with scrape status, word counts, timing
- `serp_headings` — per-page headings (tag, text, level)
- `serp_page_keywords` — per-page extracted keywords
- `serp_paa` — People Also Ask data
- `serp_related` — Related searches
- `serp_history` — SERP position change tracking
- `positions` — keyword position tracking for decay detection

**settings.db** (survives purge):
- `settings` — key-value pairs for all UI state

Both use WAL mode with 32MB cache and 256MB mmap for performance.

## Key Design Patterns

- **Callback-driven UI** — engine progress and per-page callbacks update the UI in real time
- **Hash-based dedup** — DJB2 hash for O(1) URL dedup, stop word lookup, wiki frequency lookup
- **Graceful degradation** — ONNX/NLI optional; app works without models (just less accurate)
- **SEH exception safety** — `__try/__except` around ONNX inference (model crashes don't crash the app)
- **Ring buffers** — log entries (2000) and resource monitor snapshots (120)
- **Job object process trees** — browser lifecycle management (headless Chrome auto-killed on app exit)
- **Embedded resources** — data files compiled into the exe via Win32 RC, extracted on first run
