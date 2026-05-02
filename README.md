# GPTCache — Semantic Caching for ChatGPT

Demonstrates how to add **semantic caching** to OpenAI's Chat API using [GPTCache](https://github.com/zilliztech/GPTCache), dramatically reducing API costs and latency for repeated or similar queries.

## What Is GPTCache?

GPTCache sits in front of your OpenAI calls and:
1. **Exact match cache** — returns a cached answer instantly for identical questions
2. **Semantic cache** — uses embedding similarity to match *semantically equivalent* questions (e.g. "What is GitHub?" ≈ "Can you explain GitHub?")

## Modes Demonstrated

| Mode | Description |
|------|-------------|
| OpenAI baseline | Standard API call, no caching |
| Exact-match cache | Instant hit for identical questions |
| Semantic cache | ONNX embeddings + cosine similarity for fuzzy matching |

## Setup

```bash
pip install -r requirements.txt
```

Set your API key:

```bash
export OPENAI_API_KEY=your_key_here
# or copy .env.example → .env and fill it in
```

## Usage

Open `gptcache_chat_demo.ipynb` and run all cells. The notebook shows timing comparisons between the three modes.

## References

- [GPTCache GitHub](https://github.com/zilliztech/GPTCache)
- [GPTCache Docs](https://gptcache.readthedocs.io)

## License

MIT
