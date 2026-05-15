# 📄 PaperDigest — AI Research Companion

> Digest any research paper in seconds. Paste text, upload a PDF, or drop in a URL — PaperDigest extracts structured insights, scores novelty, maps concepts, and lets you ask follow-up questions.

---

## 🔗 Live Demo

👉 **[Launch PaperDigest](https://your-username.github.io/paperdigest)**

---

## 📸 Preview

![PaperDigest Screenshot](assets/preview.png)

---

## ✨ Features

| Feature | Description |
|---|---|
| 📝 **Multi-input** | Paste text, upload PDF / DOC / DOCX / TXT, or enter a URL / DOI |
| 🔬 **Structured Analysis** | Summary, Key Findings, Methodology, Contributions, Limitations, Verdict |
| 🎯 **Scoring** | Novelty, Rigor, and Impact scores for every paper |
| 🧠 **Concept Map** | Interactive mind map of the paper's key ideas |
| 💬 **Follow-up Q&A** | Ask anything about the paper after analysis |
| 📖 **PDF Viewer** | Built-in viewer with zoom controls — rendered directly in the browser |
| 🔁 **Analysis Modes** | Quick Digest · Deep Dive · Critical Review · ELI5 |
| 🔌 **Multi-Provider** | Works with Anthropic, OpenAI, vLLM, LiteLLM, Ollama, or any custom endpoint |

---

## 🚀 How to Use

1. **Open `paperdigest.html`** in any modern browser — no install, no server needed.
2. Click the **⚙ settings icon** (top right) and enter your API key + model.
3. Choose your input method: **Paste Text**, **Upload PDF/Doc**, or **URL/DOI**.
4. Select an **analysis depth** and hit **Analyze Paper**.
5. Explore results, ask follow-up questions, or view the **Concept Map**.

---

## 🔌 Supported AI Providers

Configure any of these from the settings drawer:

- 🟠 **Anthropic** (Claude) — `https://api.anthropic.com`
- ⚫ **OpenAI** (GPT-4o, etc.) — `https://api.openai.com`
- ⚡ **vLLM** — self-hosted local endpoint
- 🔀 **LiteLLM** — proxy for 100+ models
- 🦙 **Ollama** — run models locally
- 🔧 **Custom** — any OpenAI-compatible endpoint

> API keys are stored in memory only and never leave your browser.

---

## 🛠️ Tech Stack

- **Pure HTML + CSS + JavaScript** — zero frameworks, zero build step
- [PDF.js](https://mozilla.github.io/pdf.js/) — PDF rendering & text extraction
- [Mammoth.js](https://github.com/mwilliamson/mammoth.js) — DOC/DOCX conversion
- [Marked.js](https://marked.js.org/) — Markdown rendering in Q&A
- [KaTeX](https://katex.org/) — LaTeX math formula rendering
- [Highlight.js](https://highlightjs.org/) — code syntax highlighting
- [html2canvas](https://html2canvas.hertzen.com/) — DOCX page rendering

---

## 📂 File Structure

```
paperdigest/
└── paperdigest.html    ← The entire app in a single file
```

---

## 🤖 Built With Claude

This app was designed and built in collaboration with **Claude (Anthropic)**. Claude assisted with:
- Application architecture and UX design
- AI prompt engineering for structured paper analysis
- PDF parsing and multi-provider API integration
- The interactive SVG concept map renderer
- Follow-up Q&A with rich Markdown + math rendering

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 🙌 Acknowledgements

- [ArXiv API](https://arxiv.org/help/api) for open paper metadata
- [CrossRef API](https://www.crossref.org/) for DOI resolution
- [allorigins.win](https://allorigins.win/) for CORS proxy on web URLs
