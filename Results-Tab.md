# Results Tab

The Results tab shows all scraped pages with their extraction statistics.

## The Results List

Each row shows a scraped page with:

| Column | Meaning |
|--------|---------|
| **#** | SERP position (rank in Google results) |
| **Domain** | The website domain |
| **Words** | Word count extracted from the page |
| **Hdg** | Number of headings (H1-H6) found |
| **Time** | How long the scrape took |
| **JS** | Shows "JS" if the headless browser fallback was used |
| **FAIL** | Shows "FAIL" if the scrape failed (timeout, blocked, etc.) |
| **Keyword** | Which search keyword this page belongs to |

Pages are grouped by keyword, with outbound crawled pages indented under their parent.

## Understanding the Data

- **High word count** (2000+) = substantial article with detailed content
- **Low word count** (< 100) = likely a failed scrape or JS-heavy page that didn't render
- **Many headings** with few words = product grid or navigation page, not an article
- **JS flag** = the page required headless browser rendering (heavier, slower, but captures dynamic content)

## Right-Click Actions

Select one or more pages and right-click for:

| Action | Description |
|--------|-------------|
| **View Detail** | Shows the page's title, URL, snippet, word count, and extracted headings |
| **Build Prompt** | Runs NLP analysis on the selected pages' keyword group and generates a prompt |
| **Scrape Selected** | Re-scrapes the selected pages (useful if a page failed) |
| **Select All** | Selects all pages in the list |

### Build Prompt Workflow

The most common workflow on this tab:

1. Review the scraped pages — check word counts to ensure they're real articles
2. Optionally deselect low-quality pages (failed scrapes, product grids)
3. Right-click > **Build Prompt**
4. Switch to the **Analysis** tab to see the generated prompt

## Outbound Link Crawling

If outbound link crawling is enabled (the depth setting on the Search tab), crawled pages appear indented under the SERP page they were found on. These contribute to the NLP corpus for richer keyword extraction.
