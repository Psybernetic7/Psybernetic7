# Jishnu Sen

### Software Developer · C++, Python, TypeScript · MSc Computer Science

Developer in Turku, Finland. I design systems end to end and like implementing the underlying algorithms from scratch. Recently been working on ray tracing and bounding volume hierarchies. Before this, worked on Transformers, BM25 ranking, Linux containers.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jishnu-sen)
[![Email](https://img.shields.io/badge/Email-6D4AFF?style=for-the-badge&logo=protonmail&logoColor=white)](mailto:jishsen@protonmail.com)

---

## About Me

I like understanding a system by building its core pieces myself. That has led me to write a multithreaded C++ ray tracer that estimates rooftop solar energy and runs in the browser through WebAssembly. I also wrote a decoder-only Transformer in PyTorch without `nn.Transformer`, a RAG search engine using BM25 and Reciprocal Rank Fusion, and a Linux container runtime written against kernel syscalls. On the system-design side I have built a streaming speech-translation service (browser audio capture, WebSocket transport, GPU inference backend), the backend and AI layer of a 3D digital twin that placed third in a Valmet hackathon challenge, retrieval and RAG pipelines, and Next.js/TypeScript products.

I hold an MSc in Computer Science from Åbo Akademi University, where my thesis surveyed large language models for code generation, and I have a background in research. Open to full-stack, backend, C++ and ML engineering roles as well as open-source collaborations.

---

## Tech Stack

**Languages**

[![](https://skillicons.dev/icons?i=cpp,python,go,ts,js,bash)](https://skillicons.dev)

**Frontend & Graphics**

[![](https://skillicons.dev/icons?i=react,nextjs,tailwind,threejs,wasm,html,css)](https://skillicons.dev)

**Backend & Data**

[![](https://skillicons.dev/icons?i=fastapi,postgres,appwrite,pytorch,sklearn)](https://skillicons.dev)

**DevOps & Tools**

[![](https://skillicons.dev/icons?i=docker,kubernetes,aws,githubactions,cmake,git,vercel,linux)](https://skillicons.dev)

Also: SFML, Web Workers, Pydantic AI, Gemini, pandas, NumPy, SciPy, scikit-image, pytest, uv, Streamlit, Shadcn/ui, React Hook Form, Zod, sqlc, goose, sentence-transformers, faster-whisper, Docker Compose.

---

## Featured Projects

### Terrain & Sun Studio: Ray Tracer and Rooftop Solar Analysis
`C++17` · `WebAssembly` · `TypeScript` · `CMake` · `GitHub Actions` — [Live Demo](https://psybernetic7.github.io/ray-tracer/) · [Repository](https://github.com/Psybernetic7/ray-tracer)

A multithreaded C++ ray tracer that works out how much sun reaches the ground, from a mountain range down to a single roof. It loads real elevation data and OpenStreetMap buildings for any place on Earth, traces the sun through a whole year, and estimates what solar panels on each roof would produce. The same engine runs as a command-line tool and, compiled to WebAssembly, as an interactive browser app.

- Render time cut from 25.1 s to 0.62 s (40×) with a tiled multithreaded renderer; a bounding volume hierarchy is 106× faster than testing every triangle
- Precomputed horizon maps turn each sun position into a table lookup: 40× faster than brute force over a finely sampled year, within 1% of the exact result
- Checked against the EU's PVGIS reference tool: flat roofs match it exactly and tilted panels come within 2.7%, after calibrating to measured monthly sunshine
- WebAssembly module under 300 KB running at about half native speed in a Web Worker; 81 unit tests and 5 end-to-end runs in CI on Ubuntu and Windows

### Valmet DNA SpatialSense — 3rd Place, Valmet Challenge, Since AI Hackathon 2026
`Python` · `FastAPI` · `Pydantic AI` · `Gemini` · `SciPy` · `React` · `three.js` — [Repository](https://github.com/B017-12/industrialhegemony)

A browser-based 3D digital twin of a real industrial equipment room, built by a team of five in three days. A technician can walk a photoreal Gaussian-splat scan, click a machine to see its health and history, ask a copilot why it is alarming, and get a collision-free route to it. I owned the data, backend and AI layer.

- 7-stage Python pipeline turning a 378 MB raw scan into segmented objects, scene data and navigation rails, with segmentation done without a trained model (RANSAC planes, connected components, watershed, PCA bounding boxes)
- Grounded copilot that answers from a per-asset evidence pack, rejects citations that don't exist in the data, and falls back to a deterministic answer when no LLM is configured
- Natural-language scene editing ("move the office chair next to the door") where the LLM only parses intent and all geometry checks are deterministic
- 36 pytest tests plus 5 Node tests, and a one-click Windows launcher so teammates could run everything from a fresh clone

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

A 10.8M-parameter decoder-only Transformer implemented from first principles: scaled dot-product attention, multi-head attention, residual/LayerNorm blocks and causal masking written directly, without `nn.Transformer` or HuggingFace.

- Data pipeline sourcing 155 recorded talks from YouTube captions, reducing 189 MB of raw WebVTT to a 9.4 MB corpus with a custom word-overlap deduplicator
- Trained on GPU with AdamW: validation loss cut from 4.32 to 1.08 across 6 layers and 6 attention heads at 256-character context
- Interactive CLI with temperature and top-k sampling

### RAG Search Engine
`Python` · `sentence-transformers` · `cross-encoder` · `Google GenAI` · `NumPy` — [Repository](https://github.com/Psybernetic7/rag-search-engine)

A CLI search engine over a movie dataset implementing classic IR, neural retrieval and retrieval-augmented generation as modular `keyword`, `semantic`, `hybrid`, `evaluation` and `augmented_generation` stages.

- BM25 built from the ranking formula up (`k1=1.5`, `b=0.75`), semantic search with `all-MiniLM-L6-v2`, and hybrid search using weighted fusion and Reciprocal Rank Fusion
- Three re-ranking strategies (per-document LLM scoring, batch JSON ranking and a local cross-encoder) trading off latency, cost and quality
- Evaluation harness computing precision@k, recall@k and F1 against a hand-labelled golden dataset

### Cloud File Storage & Management Platform
`Next.js 15` · `TypeScript` · `Appwrite` · `Tailwind` · `Vercel` — [Live Demo](https://cloud-storage-omega-five.vercel.app/sign-in) · [Repository](https://github.com/Psybernetic7/cloud-storage)

A full-stack cloud storage app where users upload, organize, search and share files, built on the Next.js App Router.

- Passwordless email-OTP authentication and per-file access control with a relational `files → users` ownership model
- Debounced search, sorting, a storage-usage dashboard and drag-and-drop uploads up to 50 MB

---

## Built From Scratch

Algorithms and systems I implement myself to understand them properly:

- **Ray tracer** with a bounding volume hierarchy, horizon maps and ear-clipping triangulation ([ray-tracer](https://github.com/Psybernetic7/ray-tracer))
- **Transformer** with causal multi-head attention, no framework layers ([mckenna-gpt](https://github.com/Psybernetic7/mckenna-gpt))
- **BM25** ranking and **Reciprocal Rank Fusion** ([rag-search-engine](https://github.com/Psybernetic7/rag-search-engine))
- **Linux container runtime** on namespaces, `pivot_root` and cgroup v2 ([Virtual_Filesystem](https://github.com/Psybernetic7/Virtual_Filesystem))

---

## Currently Learning

- *A Tour of C++* (Bjarne Stroustrup).
- *Operating Systems: Three Easy Pieces* (Arpaci-Dusseau).
- *Designing Data-Intensive Applications* (Martin Kleppmann).
- 2D graphics with SFML 3 in C++, through small interactive experiments ([cpp-graphics-lab](https://github.com/Psybernetic7/cpp-graphics-lab)).
