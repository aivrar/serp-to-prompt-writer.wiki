# How the NLP Works

The NLP pipeline extracts keywords, entities, headings, and intent from the scraped competitor pages. Understanding how it works helps you interpret the results and trust the output.

## The Pipeline

```
Scraped Pages (text + headings)
    |
    v
[1] TF-IDF Corpus Analysis ──> 2000 candidate keywords scored by corpus relevance
    |
    v
[2] N-gram Extraction ──> 2-3 word phrases from the corpus
    |
    v
[3] Three-Signal Rescoring ──> Each keyword rescored by:
    |   - Wikipedia Frequency Ratio (how common is this word in general English?)
    |   - BERT Semantic Similarity (how related is this word to the search query?)
    |   - Normalized TF-IDF (how important is this word in the competitor corpus?)
    |
    v
[4] Junk Filtering ──> Review template words, editorial filler, author names,
    |                   URL fragments, publisher names filtered out
    |
    v
[5] Named Entity Recognition ──> ONNX bert-base-NER extracts PER/ORG/LOC/MISC
    |
    v
[6] Content Classification ──> distilbart-mnli zero-shot: how-to, comparison,
    |                           review, recipe, health guide, listicle, article
    |
    v
[7] Intent Classification ──> Heuristic signals: informational, commercial,
    |                          transactional, navigational
    |
    v
[8] Heading Pattern Analysis ──> Cross-page heading frequency, blacklist filtering,
    |                             BERT similarity pruning
    |
    v
[9] Competitive Statistics ──> Word count avg/min/max, heading density, link density
```

## Step 1: TF-IDF Corpus Analysis

Every scraped page's text is tokenized into words. TF-IDF (Term Frequency - Inverse Document Frequency) scores each word by:

- **TF (Term Frequency)** — how often the word appears in the corpus (log-dampened so "the" appearing 1000x doesn't dominate)
- **DF (Document Frequency)** — how many pages contain this word (rewards words that appear across multiple competitors)
- **IDF (Inverse Document Frequency)** — penalizes words that are too common across all documents

This produces ~2000 candidate keywords sorted by corpus relevance.

## Step 2: N-gram Extraction

In addition to single words, the pipeline extracts 2-word and 3-word phrases (bigrams and trigrams) that appear across multiple pages. These often capture important compound terms like "fitness tracker", "blood pressure", or "customer service" that single-word TF-IDF misses.

N-grams are filtered against a blacklist of known boilerplate patterns ("read more", "sign up", "add to cart", etc.) and fragment detection (rejects n-grams that are just a content word paired with a filler word).

## Step 3: Three-Signal Rescoring

The raw TF-IDF score is replaced by a weighted combination of three independent signals:

### Signal 1: Corpus Frequency Ratio (CFR) — Weight: 35%

Each word is looked up in a 50,000-word Wikipedia frequency table. Common English words like "the", "have", "make" get low scores because they're frequent in general English. Niche terms like "garmin", "amoled", "hrv" that aren't in Wikipedia get a default score of 0.85 (the "likely a brand/niche term" assumption).

**Purpose:** Mathematically penalizes generic English words without maintaining a stop word list.

### Signal 2: BERT Semantic Similarity — Weight: 45%

Each keyword is embedded into a 384-dimensional vector using all-MiniLM-L6-v2 (a sentence transformer model). The cosine similarity between the keyword's vector and the search query's vector measures semantic relevance.

**Purpose:** Ensures keywords are actually related to the search topic, not just statistically prominent in the corpus. A word like "mattress" appearing on a fitness tracker review site (from sidebar cross-sells) gets a low similarity score and sinks in the rankings.

### Signal 3: Normalized TF-IDF — Weight: 20%

The original TF-IDF score, normalized to 0-1 range.

**Purpose:** Preserves the statistical signal from the competitor corpus.

### Google Boost

Keywords that appear in Google's "People Also Ask" or "Related Searches" get a +0.15 bonus, since Google is explicitly telling you these terms are relevant.

### Combined Score

```
score = (0.35 * CFR) + (0.45 * BERT_sim) + (0.20 * TF-IDF) + google_boost
```

Without BERT (if models aren't downloaded):
```
score = (0.55 * CFR) + (0.30 * TF-IDF) + google_boost
```

## Step 4: Junk Filtering

After rescoring, keywords pass through a multi-layer junk filter:

- **Stop words** — ~150 function words (articles, pronouns, prepositions, auxiliaries)
- **Chrome words** — review template terms (specs, pros, cons, testers), editorial filler (seamlessly, impressively, pricier), web UI terms (inbox, tabs, chatbot), academic citation fragments (doi, ncbi, pmc)
- **Publisher names** — Forbes, Amazon, Cloudflare, etc. (caught as both single words and n-gram components)
- **URL fragments** — .com, .htm, https, www patterns
- **Author names** — multi-word capitalized patterns (Firstname Lastname) cross-checked against Wikipedia frequency table
- **Proper name detection** — 2-3 capitalized words where none appear in Wikipedia = likely a person name, not a content keyword
- **Low BERT threshold** — single words with BERT similarity < 0.05 are filtered as off-topic
- **Boilerplate detection** — n-grams appearing on 80%+ of pages with low BERT similarity are site boilerplate

## Step 5: Named Entity Recognition

If ONNX models are downloaded, bert-base-NER runs on each scraped page and extracts:

| Label | Meaning | Examples |
|-------|---------|----------|
| **PER** | Person names | Elon Musk, Tim Cook |
| **ORG** | Organizations | Samsung, Mayo Clinic, Tesla |
| **LOC** | Locations | Berlin, New York, Japan |
| **MISC** | Products, events, other | Galaxy S26, iPhone, Android |

Entities are deduplicated across pages and sorted by frequency. They appear in the prompt's "Key Entities" section to help AI writers demonstrate topical authority (E-E-A-T).

The NER model uses **cased tokenization** — capitalization is the primary signal for entity recognition. "Samsung" (capitalized) triggers B-ORG; "samsung" (lowercase) would not.

## Step 6: Content Type Classification

The distilbart-mnli model performs zero-shot classification, comparing the search query against candidate labels:

- how-to, comparison, review, guide, listicle, article, recipe, health guide

The highest-scoring label becomes the content type, which determines:
- The prompt's output format instructions (numbered steps for how-to, comparison table for reviews, etc.)
- The target audience description
- The reader goal statement

## Step 7: Intent Classification

Search intent is classified using heuristic signal detection in the query and scraped content:

| Intent | Signals |
|--------|---------|
| **Informational** | "how to", "what is", "guide", "learn", "steps" |
| **Commercial** | "best", "top", "review", "comparison", "cheap", "rated" |
| **Transactional** | "buy", "price", "sale", "shop", "order", "discount" |
| **Navigational** | brand names, "login", "app", specific product names |

Each intent gets a confidence percentage. The highest-scoring intent becomes the primary classification.

## Step 8: Heading Pattern Analysis

All headings (H1-H6) from scraped pages are collected and cross-referenced:

1. **Blacklist filtering** — removes navigation chrome ("Subscribe", "Follow Us", "Privacy Policy", "Shopping Cart", etc.)
2. **Frequency counting** — headings that appear across multiple competitor pages are prioritized
3. **BERT similarity pruning** — headings with very low semantic similarity to the search query are removed (e.g., sidebar news tickers, unrelated article recommendations)

The surviving headings form the "Recommended Article Outline" in the prompt.

## Step 9: Competitive Statistics

Calculated across all successfully scraped pages:

- **Word count** — average, median, min, max
- **Heading counts** — average H2 and H3 counts
- **Outbound link density** — average outbound links per page
- **Internal link density** — average internal links per page

These inform the prompt's "target word count" and "use X+ H2 sections" instructions.
