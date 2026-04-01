# SERP to Prompt Writer — Wiki

Welcome to the documentation for **SERP to Prompt Writer**, a Windows desktop application that turns Google search results into optimized AI writing prompts.

---

## Quick Navigation

| Page | Description |
|------|-------------|
| **[Getting Started](Getting-Started)** | Installation, first launch, and your first analysis |
| **[Search Tab](Search-Tab)** | Running searches, batch processing, and the pending queue |
| **[Results Tab](Results-Tab)** | Reviewing scraped pages, right-click actions, and manual scraping |
| **[Analysis Tab](Analysis-Tab)** | Understanding prompts, templates, keyword caps, and content gap analysis |
| **[Settings](Settings)** | API keys, proxies, threads, HTTP tuning, blocklist, and model downloads |
| **[How the NLP Works](How-the-NLP-Works)** | TF-IDF, BERT embeddings, NER, intent classification, and junk filtering |
| **[Output Formats](Output-Formats)** | JSON, Markdown, and TXT export structure |
| **[Troubleshooting](Troubleshooting)** | Common issues and how to fix them |
| **[Architecture](Architecture)** | Module breakdown, pipeline phases, and data flow |
| **[Credits](Credits)** | Open-source libraries, models, and services used |

---

## What This Tool Does

Most AI writing tools produce generic content because they don't know what's actually ranking on Google. This tool bridges that gap:

1. You enter a keyword (or a batch of keywords)
2. The app searches Google, scrapes the top-ranking pages, and analyzes their content
3. It extracts what those pages have in common — keywords, headings, entities, structure, word counts
4. It generates a system prompt you can paste into ChatGPT, Claude, or any AI writer

The prompt tells the AI exactly what to write about, what keywords to use, what headings to include, and what word count to target — all based on real SERP data, not guesswork.

![Search Tab](01-search-tab.png)
