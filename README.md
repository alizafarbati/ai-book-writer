# AI Book Writer — Z-BOT Suite v2.0

> A desktop application that generates a complete book page-by-page with Google Gemini, lets you edit every page, and exports a typeset PDF.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-blue?style=flat&logo=python" alt="Python" />
  <img src="https://img.shields.io/badge/GUI-Tkinter-green?style=flat" alt="Tkinter" />
  <img src="https://img.shields.io/badge/AI-Gemini-orange?style=flat&logo=google" alt="Gemini" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat" alt="License" />
</p>

---

## Overview

AI Book Writer is a single-window Tkinter application that drives Google Gemini to write a
book one page at a time. Each page is generated with the previous page's tail as context, so
the narrative stays coherent; a per-page regeneration control lets you rewrite any page you
dislike. The finished manuscript is exported to PDF with a generated title page and
chapter/heading styles.

The entire program is `book.py` — one file, no build step, no server.

## Features

| Feature | Description |
|:--------|:------------|
| **Page-by-page generation** | 300–400 word pages, each seeded with the tail of the previous page |
| **Book metadata** | Title, author, genre/category, writing style/tone |
| **Plot direction** | Free-text plot points, one per line, injected into every prompt |
| **Auto headings** | Optional `[CHAPTER]: …` every 6th page and `[HEADING]: …` otherwise |
| **Per-page regeneration** | Rewrite a single page using the surrounding pages as context |
| **Live editor** | Generated text lands in an editable pane before export |
| **Styled PDF export** | Title page, centred chapter titles, justified body with first-line indent |
| **Cost guardrails** | Hard 50-page cap and an explicit cost-confirmation dialog before any API call |

## Requirements

- Python 3.9 or newer (verified on CPython 3.12)
- A Google Gemini API key
- Internet access to reach the Gemini API

## Installation

```bash
git clone https://github.com/alizafarbati/ai-book-writer.git
cd ai-book-writer
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
```

## Quick Start

```bash
python book.py
```

1. Paste your Gemini API key into **Gemini API Key**. The key lives only in the widget for
   the lifetime of the process — it is never written to disk.
2. Fill in **Book Title**, **Author Name** and **Category/Genre**.
3. Set **Number of Pages** (1–50).
4. Optionally set **Writing Style/Tone** and add **Key Plot Points** (one per line).
5. Choose whether to auto-generate chapter titles/headings.
6. Press **GENERATE NEW BOOK** and confirm the cost estimate.
7. Edit any page in the right-hand editor, then press **Save as PDF**.

## Architecture

```
book.py
├── BookWriterApp            Tkinter window: controls, editor, progress, status
│   ├── generate_book()      Sequential generation loop, one Gemini call per page
│   ├── regenerate_specific_page()
│   │                        Rewrites one page using prev/next page context
│   ├── _do_update_editor_view()
│   │                        Renders pages into the ScrolledText editor
│   └── save_as_pdf()        Parses [CHAPTER]/[HEADING] markers → ReportLab story
├── _validate_generation_inputs()  Bounds checks + cost confirmation
└── _get_model()             genai.Client(api_key=…) → _GeminiModel adapter
```

**SDK.** Generation uses the supported `google-genai` SDK (`from google import genai`).
`_get_model()` builds a client-scoped `genai.Client` and wraps it in a small
`_GeminiModel` adapter that keeps the `model.generate_content(prompt)` call shape the
generation loop expects.

**Generation loop.** For page *N*, the prompt contains the book title, genre, style, plot
points, the last ~200 characters of page *N-1*, and the heading instruction. The response
text is appended to `pages_content` and mirrored to the editor.

**PDF assembly.** `save_as_pdf()` splits the editor text on the `--- PAGE n ---` separators,
scans each line for `[CHAPTER]:` / `[HEADING]:` markers, and builds a ReportLab story with
four custom `ParagraphStyle`s plus a title page.

**Threading.** Generation runs in a daemon thread; UI mutations are marshalled onto the Tk
main loop through `_ui()` (`root.after(0, …)`).

## Configuration

There is no configuration file: the API key is read from the GUI entry widget only. Limits and
the model id are module constants at the top of `book.py`:

| Constant | Default | Meaning |
|:---------|--------:|:--------|
| `MAX_PAGES` | `50` | Hard cap on pages per book; also bounds the spinboxes |
| `COST_PER_PAGE_ESTIMATE` | `0.001` | USD per page used for the pre-flight cost dialog |
| `DEFAULT_MODEL` | `gemini-2.5-flash` | Model id sent to `generate_content`; override with the `BOOKWRITER_MODEL` environment variable |

`gemini-1.5-flash-latest`, the id hard-coded before the `google-genai` migration, was retired
upstream and now returns 404 on generate — hence the current GA default.

## Project Structure

```
ai-book-writer/
├── book.py                      # Entire application (GUI + generation + PDF)
├── requirements.txt             # google-genai, reportlab
├── yara_rules/default_rules.yar # Standalone YARA ruleset (not imported by book.py)
├── SECURITY.md
├── CONTRIBUTING.md  (in .github/)
├── .github/workflows/cross-platform-ci.yml
└── LICENSE
```

## Troubleshooting

| Symptom | Cause / Fix |
|:--------|:------------|
| `ModuleNotFoundError: google.genai` | Activate the venv and run `pip install -r requirements.txt` (installs `google-genai>=3.9.0`) |
| `404 model not found` on generate | The id in `DEFAULT_MODEL` is not available to your key. Set `BOOKWRITER_MODEL=<model-id>` or edit the constant; `gemini-1.5-flash-latest` is retired upstream |
| `429 RESOURCE_EXHAUSTED` | The key hit its rate/quota limit. The app surfaces the SDK error per page — wait or use a key with quota |
| `RuntimeError: Gemini returned no text content` | The response was blocked or truncated (`finish_reason=SAFETY` / `MAX_TOKENS`). Adjust the prompt and regenerate that page |
| `API Error: Couldn't configure the Gemini API` | Key is empty or malformed — re-paste it |
| PDF is empty after export | The editor must contain `--- PAGE n ---` separators; regenerate rather than clearing the pane |
| UI freezes or misbehaves mid-generation | Tkinter widgets are read from the worker thread during validation and prompt building. Keep the window focused and avoid interacting with controls while a run is in progress |
| `reportlab` install fails | You need a wheel for your platform/Python; use CPython 3.9–3.12 |

## Notes on bundled artifacts

`yara_rules/default_rules.yar` is a valid ruleset (two rules: suspicious-process keywords and
ransomware-note filenames) but **nothing in `book.py` loads it**. It is inert — documentation
describes it as such rather than claiming a feature that does not exist.

Two SQLite databases (`zshield_baseline.db`, `zshield_v3_sentinel.db`) were previously tracked
here. Nothing in this repository ever read them — they are `file_baseline`/`firewall_rules`
scratch DBs from an unrelated project — so they were removed rather than left to imply a
feature that does not exist.

## Security

See [SECURITY.md](SECURITY.md). The application sends your manuscript prompts to Google's
Gemini API; do not paste confidential material into a project unless that is acceptable to you.

## Contributing

See [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md).

## License

MIT — see [LICENSE](LICENSE).

---

*Write your story with AI.*
