# AI Engineering

Learning AI concepts for fun. I pick a topic, write some code, and see what happens.

## What's inside

Everything lives in `src/ai_engg_rag/`:

| Folder | What I'm playing with |
| --- | --- |
| `1_call_llm` | Calling an LLM through OpenRouter, with full and streaming responses |
| `2_learn_rag_basics` | Embeddings, similarity search, Qdrant, HNSW and quantization |
| `3_langchain_rag` | A small help-desk RAG assistant over policy documents, built with LangChain |

## Running it

You'll need Python 3.11+ and [uv](https://docs.astral.sh/uv/).

```bash
uv sync
```

Create a `.env` file with your OpenRouter key. The notebooks in `2_learn_rag_basics` read it under a different name, so set both:

```
OPENROUTER_API_KEY=your-key
OPEN_API_KEY=your-key
```

Try a script:

```bash
uv run src/ai_engg_rag/1_call_llm/call_llm_streaming.py
```

The rest are notebooks. The ones in `2_learn_rag_basics` also need Qdrant running locally:

```bash
docker run -p 6333:6333 qdrant/qdrant
```
