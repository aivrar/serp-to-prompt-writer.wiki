# Settings

The Settings tab has two sub-tabs: **Connection** and **Data & Tools**.

## Connection Sub-Tab

![Settings Connection](05-settings-connection.png)

### API Keys

Add your Serper.dev API keys here. The app supports multiple keys for automatic round-robin rotation — useful for high-volume batch processing.

- **Add** — paste a key and click Add
- **Remove** — select a key and click Remove (or right-click > Remove)
- **Import** — load keys from a text file (one per line)
- **Paste** — bulk-paste keys from clipboard
- **Check balance** — right-click a key to see remaining credits

Keys are saved to the `.env` file and persist across sessions.

### Private Proxies

Add HTTP/HTTPS/SOCKS5 proxies for distributed scraping. Format: `IP:PORT` or `protocol://IP:PORT`.

- Proxies rotate round-robin across scrape requests
- Proxies with < 20% success rate are automatically disabled
- **Username / Password** — optional authentication for all proxies
- **Auto-Map Keys to Proxies** — assigns each API key to a specific proxy for consistent routing

### Performance

**Threads** — number of concurrent scrape workers. Default is based on your CPU core count. Higher = faster batch processing but more system load. Start with 12-20 and adjust based on the resource monitor.

### HTTP Settings

| Setting | Default | Description |
|---------|---------|-------------|
| **GET (sec)** | 30 | Timeout for page scrape requests |
| **POST (sec)** | 30 | Timeout for API POST requests |
| **Redirects** | 5 | Maximum HTTP redirects to follow |
| **Retries** | 3 | Retry count on failure (with exponential backoff) |
| **Base (sec)** | 2 | Base delay for exponential backoff (doubles each retry) |

## Data & Tools Sub-Tab

![Settings Data](06-settings-data.png)

### Domain Blocklist

Domains in this list are filtered out of SERP results before scraping. Pre-configured with 100+ non-competitive domains:

- Encyclopedias (Wikipedia, Britannica)
- Marketplaces (Amazon, eBay, Walmart)
- Social media (Facebook, Reddit, Instagram)
- Video platforms (YouTube, Vimeo)
- News outlets (CNN, BBC, NYT)
- Tech giants (Google, Microsoft, Apple)

Add or remove domains as needed. Changes take effect on the next search.

- **Import** — load domains from a text file
- **Paste** — bulk-paste from clipboard

### Tools

**Download NLP Models** — downloads the ONNX models (~1.5 GB) for entity extraction, semantic scoring, and content classification. Only needed once. The button shows download progress and model status.

**Purge Database** — clears all session data, scraped URLs, and analysis results. Settings and API keys are preserved (stored in a separate database). Use this to start fresh.

### System

Shows real-time hardware information:

- **CPU** — model, core count, current utilization with bar graph
- **RAM** — total memory and current usage with bar graph
- **GPU** — detected NVIDIA GPUs with VRAM and utilization (requires NVIDIA drivers)

The resource monitor updates every second and is also visible in the status bar at the bottom of every tab.

## Settings Persistence

All settings are saved to `data/settings.db` and restored on startup. This includes:

- Thread count
- HTTP timeouts
- Checkbox states (Auto Scrape, Auto NLP, Use Proxies)
- Prompt template selection
- Prompt option checkboxes and keyword/entity caps
- Window state

The settings database is separate from the analysis database and survives a "Purge Database" operation.
