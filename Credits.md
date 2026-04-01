# Credits & Acknowledgments

SERP to Prompt Writer is built on the shoulders of excellent open-source projects, pre-trained ML models, and web services.

## Core Libraries

| Library | Author | License | Used For |
|---------|--------|---------|----------|
| [libcurl](https://curl.se/libcurl/) | Daniel Stenberg | MIT/X | HTTP client — all API calls and web scraping |
| [SQLite](https://sqlite.org/) | D. Richard Hipp | Public Domain | Session storage, URL queue, settings persistence |
| [Gumbo HTML Parser](https://github.com/google/gumbo-parser) | Google | Apache 2.0 | HTML5 parsing for content extraction |
| [cJSON](https://github.com/DaveGamble/cJSON) | Dave Gamble | MIT | JSON serialization for sessions, API responses, exports |
| [zlib](https://zlib.net/) | Jean-loup Gailly, Mark Adler | zlib | HTTP response decompression |
| [ONNX Runtime](https://onnxruntime.ai/) | Microsoft | MIT | ML model inference for NER, embeddings, and NLI |

## Machine Learning Models

| Model | Authors | Source | Used For |
|-------|---------|--------|----------|
| [bert-base-NER](https://huggingface.co/dslim/bert-base-NER) | dslim | HuggingFace | Named Entity Recognition (PER, ORG, LOC, MISC) |
| [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) | sentence-transformers | HuggingFace | 384-dim sentence embeddings for semantic similarity |
| [distilbart-mnli-12-3](https://huggingface.co/valhalla/distilbart-mnli-12-3) | valhalla | HuggingFace | Zero-shot NLI for content type classification |

## Services

| Service | Used For |
|---------|----------|
| [Serper.dev](https://serper.dev) | Google SERP API — organic results, People Also Ask, Related Searches, Knowledge Graph |

## Build Tools

| Tool | Used For |
|------|----------|
| [CMake](https://cmake.org/) | Cross-platform build system |
| [vcpkg](https://vcpkg.io/) | C/C++ package management (curl, SQLite, Gumbo, zlib) |
| [Visual Studio 2022](https://visualstudio.microsoft.com/) | C11 compiler and Win32 SDK |

## Development

Application architecture, NLP pipeline, and codebase developed with assistance from [Claude Code](https://claude.ai/code) by [Anthropic](https://anthropic.com).

## Data Sources

| File | Source | Used For |
|------|--------|----------|
| Wikipedia frequency table | Derived from English Wikipedia | 50,000 most common words — used for corpus frequency ratio scoring |

---

Thank you to all the maintainers and contributors of these projects. Open source makes tools like this possible.
