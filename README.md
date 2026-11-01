# Jishnu Sen

### Programmer & Architect · MSc Computer Science

Full-stack developer in Turku, Finland. I design systems end to end and like implementing the underlying algorithms from scratch: Transformers, BM25 ranking, HTTP parsers, Linux containers.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jishnu-sen)
[![Email](https://img.shields.io/badge/Email-6D4AFF?style=for-the-badge&logo=protonmail&logoColor=white)](mailto:jishsen@protonmail.com)

---

## About Me

I like understanding a system by building its core pieces myself. That has led me to make a decoder-only Transformer in PyTorch without `nn.Transformer`, a RAG search engine using BM25 and Reciprocal Rank Fusion, an incremental HTTP/1.1 parser on raw TCP sockets, and a Linux container runtime written against kernel syscalls. On the system-design side I have built a streaming speech-translation service (browser audio capture, WebSocket transport, GPU inference backend), retrieval and RAG pipelines, and Next.js/TypeScript products.

I hold an MSc in Computer Science from Åbo Akademi University, where my thesis surveyed large language models for code generation. I have a background in research, and I currently evaluate AI-generated code and multimodal output (Three.js animations, browser games, slide decks) against functional requirements. Open to full-stack, backend, and ML engineering roles as well as open-source collaborations.

---

## Tech Stack

**Languages**

[![](https://skillicons.dev/icons?i=python,go,ts,js,bash,cpp)](https://skillicons.dev)

**Frontend**

[![](https://skillicons.dev/icons?i=react,nextjs,tailwind,html,css)](https://skillicons.dev)

**Backend & Data**

[![](https://skillicons.dev/icons?i=fastapi,postgres,appwrite,pytorch,sklearn)](https://skillicons.dev)

**DevOps & Tools**

[![](https://skillicons.dev/icons?i=docker,kubernetes,aws,git,vercel,linux)](https://skillicons.dev)

Also: Streamlit, Shadcn/ui, React Hook Form, Zod, sqlc, goose, sentence-transformers, faster-whisper, Docker Compose.

---

## Featured Projects

### Finnish-to-English Live Speech Translator
`FastAPI` · `faster-whisper` · `MarianMT` · `WebSocket` — [Repository](https://github.com/Psybernetic7/finnish-translator)

A real-time speech translation web app. The browser captures 16 kHz microphone audio and streams it to a FastAPI inference backend running on a GPU.

- Web Audio API `AudioWorklet` capture streamed over WebSocket, so audio is transcribed incrementally while the user is still speaking
- faster-whisper large-v3-turbo for Finnish ASR and Helsinki-NLP MarianMT for translation, with automatic GPU/CPU detection and quantisation
- Flush protocol guaranteeing zero audio loss between recording sessions

### Linux Container Runtime (Virtual Filesystem)
`Python` · `ctypes` · `cgroup v2` — [Repository](https://github.com/Psybernetic7/Virtual_Filesystem)

An in-memory Unix-like filesystem with a REPL, extended with a container runtime that talks to the kernel directly.

- Namespace isolation (UTS, PID, mount, network, IPC) through `ctypes` syscall wrappers, plus `pivot_root`, cgroup v2 resource limits and capability dropping
- Hierarchical filesystem tree with O(1) child lookup, symbolic links, wildcard search and grep
- Multi-user ACL permissions (owner/group/others, root escalation) enforced at every path resolution step, and AES-encrypted state persistence

### McKenna GPT — Character-Level Transformer Language Model
`Python` · `PyTorch` · `CUDA` · `yt-dlp` — [Repository](https://github.com/Psybernetic7/mckenna-gpt)

A 10.8M-parameter decoder-only Transformer implemented from first principles — scaled dot-product attention, multi-head attention, residual/LayerNorm blocks and causal masking written directly, without `nn.Transformer` or HuggingFace.

- End-to-end data pipeline sourcing 155 recorded talks from YouTube captions, reducing 189 MB of raw WebVTT to a 9.4 MB corpus via a custom word-overlap deduplicator
- Trained on GPU with AdamW: validation loss cut from 4.32 to 1.08 across 6 layers and 6 attention heads at 256-character context
- Best-validation checkpointing and train/validation gap monitoring to prevent overfitting on a small corpus
- Interactive CLI with temperature and top-k sampling

### RAG Search Engine
`Python` · `sentence-transformers` · `cross-encoder` · `Google GenAI` · `NumPy` — [Repository](https://github.com/Psybernetic7/rag-search-engine)

A CLI search engine over a movie dataset implementing classic IR, neural retrieval, and retrieval-augmented generation end to end, as modular `keyword`, `semantic`, `hybrid`, `evaluation` and `augmented_generation` stages.

- BM25 built from the ranking formula up (`k1=1.5`, `b=0.75`) with Porter stemming and stopword removal
- Semantic search with `all-MiniLM-L6-v2` (384-dim) plus hybrid search using weighted fusion and Reciprocal Rank Fusion
- Three re-ranking strategies — per-document LLM scoring, batch JSON ranking, and a local `ms-marco-TinyBERT-L2-v2` cross-encoder — trading off latency, cost, and quality
- Evaluation harness computing precision@k, recall@k, and F1 against a hand-labelled golden dataset

### Cloud File Storage & Management Platform
`Next.js 15` · `TypeScript` · `Appwrite` · `Tailwind` · `Vercel` — [Live Demo](https://cloud-storage-omega-five.vercel.app/sign-in) · [Repository](https://github.com/Psybernetic7/cloud-storage)

A full-stack cloud storage app where users securely upload, organize, search, and share files from a responsive interface built on the Next.js App Router.

- Passwordless email-OTP authentication via Appwrite Auth, removing password management entirely
- Per-file access control using a relational `files → users` ownership model with array-based sharing
- Real-time debounced search and flexible sorting (name, date, size) without a dedicated search service
- Storage dashboard with a Recharts radial chart breaking usage down by file category; drag-and-drop uploads up to 50 MB

---

## Built From Scratch

Algorithms and protocols I implement myself to understand them properly:

- **Transformer** with causal multi-head attention, no framework layers ([mckenna-gpt](https://github.com/Psybernetic7/mckenna-gpt))
- **BM25** ranking and **Reciprocal Rank Fusion** ([rag-search-engine](https://github.com/Psybernetic7/rag-search-engine))
- **HTTP/1.1 over raw TCP** with an incremental state-machine request parser, in progress ([http-server](https://github.com/Psybernetic7/http-server))
- **Linux container runtime** on namespaces, `pivot_root` and cgroup v2 ([Virtual_Filesystem](https://github.com/Psybernetic7/Virtual_Filesystem))

---

## Currently Learning

- *Operating Systems: Three Easy Pieces* (Arpaci-Dusseau).
- *Designing Data-Intensive Applications* (Martin Kleppmann).

---

## Links & Contact

- **GitHub:** [github.com/Psybernetic7](https://github.com/Psybernetic7)
- **LinkedIn:** [linkedin.com/in/jishnu-sen](https://www.linkedin.com/in/jishnu-sen)
- **Email:** [jishsen@protonmail.com](mailto:jishsen@protonmail.com)
- **Location:** Turku, Finland
