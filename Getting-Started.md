# Getting Started

## System Requirements

- **OS:** Windows 10 or later (64-bit)
- **RAM:** 4 GB minimum, 8 GB+ recommended (NLP models use ~2 GB)
- **Disk:** ~20 MB for the app, ~1.5 GB for optional NLP models
- **Internet:** Required for Serper API searches and web scraping
- **GPU:** Optional — NVIDIA GPU with CUDA support accelerates NLP processing

## Installation

There is no installer. Extract the release archive to any folder and run the exe.

### Minimum Files Needed

```
serp_to_prompt_writer.exe    (the app — data files embedded inside)
onnxruntime.dll              (required — ML runtime)
libcurl.dll                  (required — HTTP client)
sqlite3.dll                  (required — database)
zlib1.dll                    (required — compression)
```

### Optional GPU Acceleration

If you have an NVIDIA GPU and want faster NLP processing, also include:

```
onnxruntime_providers_cuda.dll       (CUDA support)
onnxruntime_providers_shared.dll     (shared provider)
onnxruntime_providers_tensorrt.dll   (TensorRT support)
```

Without these DLLs, the app automatically falls back to CPU processing. Everything still works — NLP just takes a few extra seconds per analysis.

## First Launch

When you run the app for the first time, it automatically:

1. Creates `data/`, `output/`, and `models/` directories
2. Extracts built-in data files (user agents, domain blocklist, Wikipedia frequency table)
3. Creates a template `.env` configuration file
4. Shows a welcome dialog prompting you to add your API key

![Search Tab](01-search-tab.png)

## Adding Your API Key

You need a [Serper.dev](https://serper.dev) API key to search Google. New accounts get **2,500 free queries** (one-time starter credits, no card required).

### Option A: Via the App

1. Click the **Settings** tab
2. On the **Connection** sub-tab, paste your API key in the input field
3. Click **Add**

### Option B: Edit .env Directly

Open the `.env` file in the app directory and add:

```
SERPER_API="your-api-key-here"
```

For multiple keys with automatic rotation:

```
SERPER_API="first-key"
SERPER_API_2="second-key"
SERPER_API_3="third-key"
```

The app rotates through keys automatically, distributing API calls across them.

## Downloading NLP Models (Optional but Recommended)

The app can run basic TF-IDF keyword analysis without models, but for full functionality you want the NLP models:

1. Go to **Settings > Data & Tools**
2. Click **Download NLP Models**
3. Wait for the download (~1.5 GB from Hugging Face)

This gives you:
- **Named Entity Recognition** — extracts brand names, people, locations, products from scraped pages
- **Semantic similarity** — BERT-based keyword scoring that understands meaning, not just word frequency
- **Content type classification** — automatically detects if content is a review, how-to, recipe, comparison, etc.

## Running Your First Analysis

1. Go to the **Search** tab
2. Type a keyword (e.g., `best wireless headphones 2026`)
3. Check **Auto Scrape** and **Auto NLP**
4. Click **Go**

The app will:
- Search Google for your keyword (3 pages of results by default)
- Scrape the top-ranking pages
- Run NLP analysis on the scraped content
- Generate an optimized writing prompt

When complete, the prompt appears on the **Analysis** tab. Click **Copy** to paste it into your AI writer.

## Next Steps

- **[Search Tab](Search-Tab)** — Learn about batch processing, pending queues, and search options
- **[Analysis Tab](Analysis-Tab)** — Understanding prompt templates and content gap analysis
- **[Settings](Settings)** — Fine-tune scraping threads, proxies, and HTTP settings
