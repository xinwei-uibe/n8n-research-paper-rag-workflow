# Automated Daily arXiv & PubMed Research Paper RAG Digest (n8n + Apify)

Automatically fetch the latest **arXiv** and **PubMed / PMC** academic papers on your research topics every morning in **n8n** — turning raw papers into **clean section-aware Markdown, figure captions, BibTeX citations, and token-aware RAG chunks** with zero fragile PDF parsers or browser scrapers.

![n8n Research RAG Workflow Preview](./docs/workflow-preview.svg)

## Why This Workflow?

Feeding raw academic PDFs or scraped HTML directly into LLMs breaks context windows, garbles math formulas, and drops citations.
This workflow calls **[Research Paper RAG & Markdown Extractor (arXiv & PubMed)](https://apify.com/xinwei-labs/research-paper-rag-ingestor)** on Apify, which queries official open academic APIs directly:

- **100% Official APIs (Zero Browser Overhead)**: Uses arXiv Atom API + arXiv HTML5 full-text and NCBI PubMed / PubMed Central (PMC) E-utilities XML APIs — finishes in 2–6 seconds.
- **Clean Section-Aware Full Text & Math**: Extracts structured headings (`Abstract`, `Introduction`, `Method`, `Results`, `Conclusion`), preserves LaTeX math annotations (`$...$`), and captures figure/table captions.
- **Vector-DB-Ready RAG Chunks**: Optional `outputMode: "chunks"` or `"both"` splits each paper by token window + overlap while attaching `paperId`, `sectionTitle`, `citation`, `doi`, and `estimatedTokens` to every chunk for **Pinecone, Qdrant, Supabase pgvector, RAGFlow, or Dify**.
- **Auto-Generated BibTeX + Markdown Brief**: Every paper comes with a valid BibTeX entry plus a concise `RESEARCH_BRIEF.md`.

## Ready-to-Run Public Tasks (Try in 1 Click)

Test pre-configured presets in your browser before importing into n8n:

- **Daily AI & LLM arXiv Paper RAG Extractor**: [Run on Apify](https://apify.com/xinwei-labs/daily-ai-llm-arxiv-paper-rag-extractor)
- **PubMed Clinical & Biomedical Literature RAG Extractor**: [Run on Apify](https://apify.com/xinwei-labs/pubmed-clinical-biomedical-literature-rag-extractor)
- **Full Configurable Actor (MCP-Ready)**: [Research Paper RAG & Markdown Extractor](https://apify.com/xinwei-labs/research-paper-rag-ingestor)

## How the n8n Workflow Works

1. **Daily 8AM Trigger** — runs on a daily schedule (or manually on demand).
2. **Fetch Research Papers (Apify)** — calls `xinwei-labs~research-paper-rag-ingestor` over official arXiv & PubMed APIs and extracts full text, BibTeX, and optional RAG chunks.
3. **Filter Paper Records** — selects structured paper records (or route `rag_chunk` records straight into an embeddings / vector DB node).
4. **Format Research Digest** — produces a clean Markdown literature brief ready for **Notion, Slack, Gmail, Discord, or Telegram**.

## Quick Setup (2 Minutes)

1. Get a free [Apify API token](https://console.apify.com/settings/integrations) (Apify includes free monthly credits to test).
2. In n8n, open **Menu (`...`) -> Import JSON** and select [`workflow/daily-ai-research-rag-digest-n8n.json`](./workflow/daily-ai-research-rag-digest-n8n.json).
3. Open the **Fetch Research Papers (Apify)** node and create a **Header Auth** credential:
   - **Name**: `Authorization`
   - **Value**: `Bearer YOUR_APIFY_TOKEN`
4. Customize `queries`, `sources` (`arxiv` / `pubmed`), and `outputMode` (`papers`, `chunks`, or `both`), then click **Execute**.

## Also Works With Claude / Cursor (MCP)

Connect the same Actor directly to Claude Desktop, Cursor, or any MCP-compatible AI agent via the **Apify MCP Server**:

> *"Find the 5 newest arXiv and PubMed papers on multi-agent clinical reasoning, extract their methods and key findings as clean Markdown, and include BibTeX citations."*

## License

MIT
