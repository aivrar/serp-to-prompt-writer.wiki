# Output Formats

Every analysis automatically saves three files to `output/<keyword>/`. The keyword is sanitized for filesystem use (spaces become underscores, special characters removed).

## JSON (.json)

The most complete format. Contains all analysis data in a structured format suitable for programmatic consumption.

### Top-Level Fields

```json
{
  "keyword": "best fitness trackers",
  "intent": "commercial",
  "content_type": "comparison",
  "tone": "conversational",
  "recommended_words": 4294,
  "recommended_headings": 14,
  "analysis_time": 2.2,
  "keyword_count": 2000,
  "entity_count": 82,
  "heading_count": 98,
  "keywords": [...],
  "entities": [...],
  "heading_patterns": [...],
  "stats": {...},
  "intent_breakdown": {...},
  "people_also_ask": [...],
  "related_searches": [...],
  "pages": [...],
  "serp_results": [...],
  "prompts": {
    "full_system_prompt": "...",
    "keywords_only": "...",
    "outline_only": "...",
    "competitive_brief": "..."
  }
}
```

### Keyword Object

```json
{
  "text": "fitness tracker",
  "score": 0.729,
  "frequency": 13,
  "source": "tfidf",
  "cfr": 0.70,
  "sem": 0.63,
  "tfidf": 0.26,
  "google_boost": 0.15
}
```

- **score** — final combined score (0-1)
- **cfr** — Wikipedia corpus frequency ratio
- **sem** — BERT semantic similarity to query
- **tfidf** — normalized TF-IDF from competitor corpus
- **google_boost** — bonus from PAA/Related matches

### Entity Object

```json
{
  "text": "Samsung",
  "label": "ORG",
  "frequency": 9
}
```

### Prompts Object

All four prompt templates are included as escaped strings, ready for programmatic extraction.

## Markdown (.md)

A human-readable report formatted for viewing in any Markdown renderer. Includes:

- Search intent table with confidence percentages and detected signals
- Competitor benchmarks table
- Keyword table with scores, frequencies, and sources
- Heading patterns with cross-page frequency counts
- Related searches list
- The full generated system prompt in a code block

## TXT (.txt)

A pipe-delimited format designed for parsing by scripts and other tools.

### Section Format

```
========================================
KEYWORD: best fitness trackers
========================================

[INTENT]
primary=commercial
content_type=comparison
tone=conversational
recommended_words=4294
recommended_headings=14

[KEYWORDS]
fitness tracker|0.729|13|tfidf
garmin|0.789|12|tfidf
...

[ENTITIES]
Samsung|ORG|9
Garmin|ORG|7
...

[HEADINGS]
h2|Fitbit Charge 6|3
h3|Apple Watch Series 11|3
...

[PAA]
What is the best budget fitness tracker?
...

[RELATED]
Best fitness trackers reddit
...

[PROMPT:FULL]
You are writing an SEO-optimized article about...

[PROMPT:KEYWORDS]
...

[PROMPT:OUTLINE]
...

[PROMPT:COMPETITIVE]
...
```

Each section is delimited by `[SECTION_NAME]` headers. Keywords use pipe (`|`) separators: `text|score|frequency|source`.
