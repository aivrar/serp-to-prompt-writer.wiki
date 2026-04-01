# Analysis Tab

The Analysis tab is where you work with the generated prompt and review the NLP analysis results.

![Analysis Tab](04-analysis-tab.png)

## The Generated Prompt

The left panel shows the system prompt built from the NLP analysis. This is what you paste into ChatGPT, Claude, or any AI writing tool. It includes:

- **Content guidelines** — search intent, content type, tone, target word count
- **Target audience** — tailored guidance based on detected intent
- **Output format** — Markdown structure, meta description instructions
- **Semantic keywords** — primary phrases, single-word terms, and secondary keywords to weave in
- **Key entities** — brand names, people, places, and products to reference for topical authority
- **Recommended outline** — heading patterns found across top-ranking competitors
- **Competitive metrics** — average word count, heading density, link density
- **Related topics** — from Google's "Related Searches" and "People Also Ask"
- **Writing instructions** — specific numbered steps for the AI writer

Click **Copy** to copy the prompt to your clipboard.

## Prompt Templates

Use the **Template** dropdown to switch between four prompt styles:

| Template | Best For |
|----------|----------|
| **Full System Prompt** | Complete writing briefs — paste directly into AI chat as a system prompt |
| **Keywords Only** | Quick keyword research — just the scored keyword list without prompt structure |
| **Outline Only** | Content planning — heading patterns and recommended structure |
| **Competitive Brief** | Quick competitive overview — top 20 keywords + outline in a condensed format |

## Prompt Options

The checkboxes control which sections appear in the generated prompt:

| Checkbox | Controls |
|----------|----------|
| **Keywords** | Semantic keyword lists (primary, secondary, single-word) |
| **Entities** | Named entities section (brands, people, places) |
| **Outline** | Recommended heading structure |
| **Stats** | Competitive metrics (word count, heading counts) |
| **PAA** | People Also Ask questions |
| **Related** | Related search queries |

**Kw** and **Ent** number fields let you cap the maximum keywords and entities included in the prompt. Set to 0 for unlimited.

Changes take effect immediately — the prompt regenerates when you toggle any option.

## Analysis Summary Panel

The right panel shows a condensed overview:

- Keyword and intent with confidence percentage
- Content type and tone
- Target word count and heading count
- Competitor benchmarks (average word count, H2/H3 counts)
- Total keywords and headings found
- Full scrollable keyword list with scores

## Content Gap Analyzer

The bottom section lets you compare your existing content against what competitors are doing:

1. Paste your draft article into the input box
2. Click **Analyze Gap**
3. The result shows:
   - **Keyword coverage** — what percentage of competitor keywords your content already uses
   - **Missing keywords** — specific keywords you should add
   - **Missing headings** — heading patterns your competitors use that you don't
   - **Word count gap** — how your word count compares to the competitor average

This is especially useful for updating existing content to improve rankings.

## Auto-Save

Every analysis automatically saves three files to `output/<keyword>/`:

- `<keyword>.json` — full structured data with all 4 prompt templates
- `<keyword>.md` — formatted Markdown report
- `<keyword>.txt` — pipe-delimited data for programmatic parsing

You don't need to manually save anything.
