# Troubleshooting

## "No API key configured"

You haven't added a Serper API key. Go to **Settings > Connection** and add one, or edit the `.env` file directly. See [Getting Started](Getting-Started) for details.

## Search returns no results

- Check that your API key has remaining credits (right-click the key in Settings > **Check Credits**)
- Verify your internet connection
- Check the **Log** tab for error details — look for `Serper` error messages
- Some very niche keywords may return few organic results from Google

## Pages show very low word counts (< 50 words)

This usually means the page relies heavily on JavaScript to render content. The app automatically retries with a headless browser (Chrome/Edge), but some sites may still block scraping.

- Check the **Log** tab for "JS fallback" messages
- Pages with very low word counts and many headings are typically product grids or navigation pages — they pollute heading analysis but contribute little to keyword extraction
- The NLP pipeline automatically excludes non-article pages (product grids, listings) from analysis

## No entities found (0 entities)

The NLP models haven't been downloaded. Go to **Settings > Data & Tools** and click **Download NLP Models**. Without models, the app runs TF-IDF analysis but can't do entity extraction, semantic scoring, or content classification.

If models are installed but entity count is still 0:
- Check the Log tab for "ONNX NER" error messages
- The NER model may have crashed on a specific page — it continues processing other pages after a crash
- Very short pages (< 50 words) produce few or no entities

## Application feels slow during scraping

- Reduce **Threads** in Settings (try 8-12 instead of 20+)
- Check the resource monitor in the status bar — if CPU/RAM is maxed, you're overloading your system
- If using proxies, slow proxies bottleneck the entire pipeline
- JS rendering (headless browser fallback) is inherently slower than direct HTML parsing — expect 5-20 seconds per JS page vs < 1 second for HTML pages

## ONNX CUDA errors on startup

```
ONNX: CUDA init failed (...) -- using CPU
```

This is normal if you don't have NVIDIA GPU drivers installed or if the CUDA DLLs don't match your driver version. The app falls back to CPU automatically. NLP still works, just a few seconds slower per analysis.

To fix: install the latest NVIDIA drivers, or simply ignore the message.

## Database seems corrupted

Click **Purge Database** in Settings > Data & Tools. This clears all session data but preserves your settings (API keys, proxies, thread count). The database is recreated fresh on next use.

## Models failed to download

- Check your internet connection
- Check disk space (models need ~1.5 GB in the `models/` directory)
- Check the Log tab for specific error messages
- Try again — partial downloads are cleaned up automatically
- If behind a corporate firewall, the downloads connect to huggingface.co and github.com

## "wiki_freq.txt not found" warning

The Wikipedia frequency table is normally embedded in the exe and extracted automatically. If you see this warning:
- The exe may have been rebuilt without the resource file
- Copy `wiki_freq.txt` from the `data/` directory in the source repository to your app's `data/` directory

Without this file, keyword scoring is degraded — the Wikipedia frequency ratio signal falls back to defaults.

## Prompt text looks garbled in the UI

If the prompt appears as a single long line without line breaks, you're running an older build. Update to the latest build which converts line endings for Win32 display. The **Copy** button always copies with correct formatting regardless.

## Pending queue doesn't show all keywords

If you submit a batch with Auto Scrape off and the last keyword's URLs don't appear in the pending queue, update to the latest build. This was a UI refresh timing issue that has been fixed.

## How to report other issues

Check the **Log** tab first — it records every pipeline phase, every scrape attempt, every error. The log file is saved as `debug.log` in the app directory.

For bug reports, include:
1. What you did (keyword, settings, steps)
2. What you expected
3. What happened instead
4. The relevant section of `debug.log`
