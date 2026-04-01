# Search Tab

The Search tab is where you start every analysis. Enter keywords, configure options, and monitor progress.

![Search Tab with Keywords](02-pending-queue.png)

## Single Keyword Search

1. Type a keyword in the text box (e.g., `best air fryers under 50`)
2. Set your options (see below)
3. Click **Go**

## Batch Keyword Search

Enter multiple keywords, one per line:

```
best air fryers under 50
how to meal prep for the week
symptoms of vitamin d deficiency
```

Click **Go** and all keywords are processed as a concurrent batch. The app:
- Queries Serper API for each keyword in sequence
- Submits scrape jobs immediately as URLs arrive (scraping runs in parallel with API calls)
- Runs NLP analysis on each keyword's pages as they complete

The status bar shows progress for the entire batch.

## Search Options

| Option | Description |
|--------|-------------|
| **Pages** | Number of Serper result pages to fetch (1-5). Each page = ~10 results. More pages = more URLs to scrape but more API credits used. |
| **Auto Scrape** | When checked, pages are scraped automatically after the Serper query. When unchecked, URLs go to the **Pending Queue** for manual processing. |
| **Auto NLP** | When checked, NLP analysis runs automatically after scraping completes. When unchecked, you can trigger analysis manually from the Results tab. |
| **Use Proxies** | Routes scrape requests through your configured proxy pool (see [Settings](Settings)). |

## The Pending Queue

When **Auto Scrape** is unchecked, Serper results go to the pending queue at the bottom of the Search tab. This lets you:

- Review which URLs will be scraped before committing
- Delete unwanted URLs (right-click > Delete Selected)
- Scrape selected URLs only (right-click > Scrape Selected)
- Scrape all pending URLs at once (right-click > Scrape All)

After scraping, right-click and choose **Build Prompt** to run NLP analysis and generate the prompt.

## Session History

The middle section shows your saved sessions with key statistics:

| Column | Meaning |
|--------|---------|
| **KEYWORD** | The search keyword |
| **PG** | Number of pages scraped |
| **KW** | Number of keywords extracted |
| **ENT** | Number of entities found |
| **HD** | Number of heading patterns |
| **AVG W** | Average word count across scraped pages |
| **TYPE** | Content type (article, review, comparison, recipe, etc.) |
| **INTNT** | Search intent (informational, commercial, transactional, navigational) |
| **TONE** | Detected tone (conversational, formal, etc.) |
| **PAA** | People Also Ask questions found |
| **REL** | Related searches found |
| **DATE** | When the analysis was run |

Click a session to restore it. Double-click to restore and jump to the Analysis tab.

Right-click sessions to delete individual entries or clear all history.

## Tips

- **Start with 1 page** for quick testing, use **3 pages** for production analyses (gives ~30 URLs for a solid corpus)
- **Batch processing** is the fastest workflow — enter 10-50 keywords and let it run
- Every completed analysis **auto-saves** to `output/<keyword>/` as JSON, Markdown, and TXT
- Sessions persist in the database — you can close the app and restore them later
