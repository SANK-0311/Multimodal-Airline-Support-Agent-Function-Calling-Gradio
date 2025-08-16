# Airline Support Agent — LLM + RAG + Eval + UI

A hands‑on mini‑stack for building an airline customer support assistant. The project uses notebooks to: sanity‑check providers, build a small knowledge base (RAG), evaluate answer quality, and launch a lightweight chat UI.

## Features
- **Multi‑provider**: OpenAI, Anthropic, Gemini (use any subset you have keys for)
- **RAG**: Embed airline docs (policies, fees, baggage rules, schedule advisories) and retrieve relevant snippets
- **Evaluation**: Tiny, fast metrics to check groundedness and basic accuracy
- **UI**: Gradio chat for local demos
- **Safe by default**: No secrets committed; large artifacts ignored

## Tech Stack
- Python 3.10+
- `openai`, `anthropic`, `google-generativeai`
- `sentence-transformers`, `faiss-cpu`, `llama-index` (or LangChain)
- `datasets`, `evaluate`, `rouge_score`
- `gradio`

## Repository Structure
```
notebooks/
  1_providers.ipynb        # provider smoke tests
  2_eval.ipynb             # tiny task/eval examples
  3_rag_build.ipynb        # ingest airline docs, build index
  4_rag_eval.ipynb         # quick RAG metrics
  5_gradio_chat.ipynb      # chat UI over RAG or direct LLM

data/                         # put PDFs/TXT/MD airline docs here (ignored by git)
indexes/                      # vector stores / FAISS / persisted indexes (ignored)
models/                       # local weights if any (ignored)
```

> Tip: Keep the repo slim. Only notebooks + minimal code; heavy artifacts stay out of git by default.

## Getting Started

### 1) Create environment & install deps
```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -U pip
pip install -r requirements.txt  # If present; otherwise install packages listed below
```
If you don’t have `requirements.txt`, the core set is:
```bash
pip install openai anthropic google-generativeai \
            sentence-transformers faiss-cpu llama-index \
            datasets evaluate rouge_score gradio tiktoken
```

### 2) Configure API keys
Create a local file `.env` (do **not** commit it) with the keys you will use:
```
OPENAI_API_KEY=your_openai_key
ANTHROPIC_API_KEY=your_anthropic_key
GOOGLE_API_KEY=your_gemini_key

# Optional model overrides
OPENAI_MODEL=gpt-4o-mini
ANTHROPIC_MODEL=claude-3-5-sonnet-latest
GOOGLE_MODEL=gemini-1.5-flash
```
> Only set the providers you plan to use. The notebooks detect missing keys and skip those checks.

### 3) Prepare airline knowledge base (RAG)
- Place policy documents in `data/` (PDF/TXT/Markdown). Examples:
  - Baggage allowance & oversize rules
  - Ticket changes/cancellations & fees
  - Check‑in/boarding timelines, special assistance
  - Refund policies, travel waivers
- Run `notebooks/day3_rag_build.ipynb` to chunk, embed, and save an index into `indexes/`.

### 4) Validate
- Run `notebooks/1_providers.ipynb` and ensure each configured provider returns **OK** in the smoke cell.
- Run `notebooks/2_eval.ipynb` for a tiny, fast sanity metric (accuracy/ROUGE on a few QA pairs).
- Run `notebooks/4_rag_eval.ipynb` to verify retrieval quality (e.g., Recall@k, groundedness).

### 5) Launch the demo UI
- Open `notebooks/day5_gradio_chat.ipynb` and run the last cell: it will launch a local Gradio app (usually at `http://127.0.0.1:7860`).
- Choose **RAG mode** to enable retrieval from your airline docs, or **Direct LLM** for generic behavior.

## Sample Prompts (Airline Domain)
- “What are the carry‑on dimensions and weight for an economy passenger?”
- “What change fee applies for a domestic itinerary rebooked within 24 hours?”
- “What’s the policy for musical instruments in cabin?”
- “I’m traveling with an infant and a stroller—what are my options?”

## Quality Checklist
- **Grounded answers**: Responses should cite the paragraph/source used from `data/`.
- **Refusal policy**: If retrieval is empty, prefer a safe fallback (ask clarifying questions or state policy unknown).
- **Date sensitivity**: Airline rules change—prefer explicit dates when summarizing policies.
- **Evaluation**: Keep a tiny labeled QA set (`eval_pairs.jsonl`) to track regressions.

## Troubleshooting
- `ModuleNotFoundError`: re‑run `pip install` (see packages above) inside the active venv.
- FAISS errors on macOS: ensure `faiss-cpu` (not `faiss-gpu`).
- Provider errors: check the correct API key and model names; some orgs require project IDs.
- Empty retrieval: verify docs are in `data/`, chunking size is reasonable (e.g., 512–1024 tokens), and index path matches.

## Safety & Privacy
- Do not store PII in the repo. If testing real tickets, redact names, emails, PNRs.
- Never commit `.env` or raw logs with secrets.

## Contributing
PRs welcome for:
- Better eval sets for airline policies
- Additional retriever backends (e.g., Chroma, Weaviate)
- UI polish and citations UX

## License
MIT (update if you prefer another license)

---

### Appendix: Minimal `requirements.txt`
If you want a pinned starter set, create a `requirements.txt` with:
```
openai>=1.30.0
anthropic>=0.34.0
google-generativeai>=0.7.2
sentence-transformers>=3.0.1
faiss-cpu>=1.8.0
llama-index>=0.11.0
datasets>=2.20.0
evaluate>=0.4.2
rouge-score>=0.1.2
gradio>=4.38.0
tiktoken>=0.7.0
python-dotenv>=1.0.1
```