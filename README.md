### Hi there 👋 I'm Ruslan Kondrashuk

I'm an **AI / Data Engineer** from Moscow. I build LLM applications that run on self-hosted models, and the data pipelines behind company analytics.

🚀 **What I do**
- Build **LLM applications**: RAG, tool-using agents (LangGraph, MCP), OCR with vision models, speech-to-text, image generation
- Run them on **self-hosted models**: Ollama, llama.cpp, LiteLLM, Open WebUI
- Build **data platforms**: Airflow pipelines into a PostgreSQL warehouse (raw → stg → mart), Superset dashboards, CI/CD, installs in closed networks
- Package everything as small **FastAPI services** in Docker behind Nginx or Caddy

🤖 **Corporate assistant** — the runtime of a universal corporate assistant and its tools
- [dialogue-agent](https://github.com/GoodchildTrevor/dialogue-agent) — the runtime: FastAPI, LangGraph, LiteLLM, PostgreSQL + pgvector, SSE streaming
- [dialogue-agent-mcp](https://github.com/GoodchildTrevor/dialogue-agent-mcp) — MCP server that gives the agent its tools
- [file-converter-mcp](https://github.com/GoodchildTrevor/file-converter-mcp) — MCP server that exports content to DOCX, PPTX, XLSX and PDF
- [pg-vector-ingester](https://github.com/GoodchildTrevor/pg-vector-ingester) — stores message embeddings in pgvector
- [file-viewer](https://github.com/GoodchildTrevor/file-viewer) — document preview in the browser

📚 **Local RAG** — an offline chat over your own documents
- [local-rag-chat](https://github.com/GoodchildTrevor/local-rag-chat) — the chat app: NiceGUI, FastAPI, Qdrant, Ollama
- [qdrant-searcher](https://github.com/GoodchildTrevor/qdrant-searcher) — hybrid search API: dense + sparse
- [qdrant-ingester](https://github.com/GoodchildTrevor/qdrant-ingester) — chunk → embed → upsert pipeline
- [document-chunker](https://github.com/GoodchildTrevor/document-chunker) — parses PDF, DOCX and XLSX into chunks

🧰 **Other projects**
- [alpheus](https://github.com/GoodchildTrevor/alpheus) — a personal feed: Telegram channels, VK communities and RSS in one chronological timeline, without ranking algorithms
- [scan-recognizer](https://github.com/GoodchildTrevor/scan-recognizer) — OCR of scanned archives with a vision LLM: each page is read twice, rules flag doubtful pages, a person reviews them in Open WebUI; the output is searchable PDF and DOCX
- [file-worker](https://github.com/GoodchildTrevor/file-worker) — text extraction from documents, images, audio and video
- [text2image](https://github.com/GoodchildTrevor/text2image) — OpenAI-compatible image generation API on local FLUX.1-schnell
- [ballot-processing](https://github.com/GoodchildTrevor/ballot-processing) and [BallotProcessing.jl](https://github.com/GoodchildTrevor/BallotProcessing.jl) — a voting app and a ballot counter for a film award (FastAPI and Julia)
- [Smart Cashback System](https://github.com/AlexStr94/finodays) — AI-driven cashback categorization for financial apps (team project)

🛠️ **Tech stack**
- **Languages:** Python, SQL, Bash, some Julia
- **LLM / ML:** LangGraph, LangChain, MCP, LiteLLM, Ollama, llama.cpp, Transformers, PyTorch, TensorFlow, spaCy
- **Search and storage:** Qdrant, pgvector, PostgreSQL, ClickHouse, DuckDB
- **Data engineering:** Airflow, Superset, Apache Spark, Hadoop, Pandas
- **Backend:** FastAPI, Django, SQLAlchemy, NiceGUI
- **DevOps:** Docker, Nginx, Caddy, GitHub Actions, GitLab CI

🎓 **Education**
- Ph.D. in History, 2024

![Stats](https://github-readme-stats.shion.dev/api?username=GoodchildTrevor&show_icons=true&theme=github_dark&hide_border=true)
![Top Langs](https://github-readme-stats.shion.dev/api/top-langs/?username=GoodchildTrevor&layout=compact&theme=github_dark&hide_border=true&size_weight=0.5&count_weight=0.5)
