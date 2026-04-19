<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=200&section=header&text=RAGForge&fontSize=80&fontColor=ffffff&fontAlignY=38&desc=AI-Powered%20Semantic%20Search%20Engine&descAlignY=58&descSize=22&descColor=a78bfa&animation=fadeIn" width="100%"/>

<br/>

[![Java](https://img.shields.io/badge/Java%2017-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://adoptium.net)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot%203.2-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Ollama](https://img.shields.io/badge/Ollama-Local%20LLM-black?style=for-the-badge&logo=llama&logoColor=white)](https://ollama.com)
[![MIT License](https://img.shields.io/badge/License-MIT-a78bfa?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-34d399?style=for-the-badge)](CONTRIBUTING.md)

<br/>

> **A production-grade Vector Database & RAG Pipeline built from scratch in Java —**
> **no cloud, no paid APIs, 100% local. 🔒**

<br/>

[✨ Features](#-features) · [🧩 Architecture](#-architecture) · [🚀 Quick Start](#-quick-start) · [🔌 API Reference](#-rest-api-reference) · [🧠 Algorithms](#-algorithms-deep-dive) · [📸 Screenshots](#-screenshots)

</div>

---

## 🌟 What Is RAGForge?

**RAGForge** is a fully functional **Vector Database Engine** built from the ground up in Java, replicating the core internals of production AI tools like **Pinecone**, **Weaviate**, and **Chroma**.

It implements **HNSW**, **KD-Tree**, and **Brute Force** search algorithms with a complete **Retrieval-Augmented Generation (RAG)** pipeline powered by a local LLM via Ollama.

> 💡 *Built not just to use AI search — but to deeply understand how it works under the hood.*

---

## ✨ Features

| Feature | Description |
|---|---|
| 🧠 **3 Search Algorithms** | HNSW · KD-Tree · Brute Force — run all three and compare speed side-by-side |
| 📐 **3 Distance Metrics** | Cosine Similarity · Euclidean Distance · Manhattan Distance |
| 🎯 **16D Demo Vectors** | 20 pre-loaded semantic vectors across 4 categories: CS, Math, Food, Sports |
| 📊 **Live PCA Scatter Plot** | Real-time 2D visualization of semantic space — watch clusters form dynamically |
| 📄 **Real Document Embedding** | Paste any text → Ollama embeds it using `nomic-embed-text` (768D) |
| 🤖 **Full RAG Pipeline** | Ask questions → HNSW retrieves context → local LLM generates precise answers |
| 🔌 **REST API** | 13 endpoints: insert, delete, search, benchmark, hnsw-info, doc/ask |
| ⚡ **Algorithm Benchmark** | Compare real-time latency of all 3 algorithms on identical queries |

---

## 🧩 Architecture

```
📝  Your Text Input
       │
       ▼
🔢  Ollama (nomic-embed-text)      ←  Converts raw text → 768-dimensional vector
       │
       ▼
🕸️   HNSW Index (Java)             ←  Indexes vector in a multilayer navigable graph
       │
       ▼
🔍  Semantic Search                 ←  Finds nearest neighbours in high-dimensional space
       │
       ▼
🤖  Ollama (llama3.2)               ←  Reads retrieved chunks, generates a grounded answer
       │
       ▼
✅  Final Answer
```

---

## 📁 Project Structure

```
src/main/java/com/vectordb/
│
├── 🚀  VectorDBApplication.java        ← Spring Boot entry point & bean configuration
│
├── 🎮  controller/
│   ├── VectorController.java           ← Demo vector endpoints (search, insert, benchmark)
│   └── DocumentController.java         ← RAG pipeline endpoints (embed, ask, list)
│
├── ⚙️   index/
│   ├── HNSW.java                       ← Hierarchical Navigable Small World  O(log N)
│   ├── KDTree.java                     ← K-Dimensional Tree spatial index     O(log N)
│   └── BruteForce.java                 ← Exact linear scan — ground truth      O(N)
│
├── 🗄️   db/
│   ├── VectorDB.java                   ← 16D demo vector database  (thread-safe)
│   ├── DocumentDB.java                 ← RAG document chunk store  (thread-safe)
│   └── DemoData.java                   ← 20 pre-loaded semantic vectors
│
├── 📦  model/
│   ├── VectorItem.java                 ← Demo vector record
│   └── DocItem.java                    ← RAG document chunk record
│
├── 🦙  ollama/
│   └── OllamaClient.java               ← HTTP client for local Ollama API
│
└── 🔧  util/
    ├── Metrics.java                    ← Euclidean / Cosine / Manhattan distance
    └── TextChunker.java                ← Splits long text into overlapping chunks

src/main/resources/
├── 🌐  static/index.html               ← Full Web UI (served by Spring Boot)
└── ⚙️   application.properties          ← Server port & config
```

---

## 🚀 Quick Start

### ✅ Prerequisites

You need **3 things** installed before running:

<details>
<summary><b>☕ 1 — Java 17+</b></summary>

Download from [Adoptium](https://adoptium.net)

```bash
java -version
# java version "17.x.x" ...
```
</details>

<details>
<summary><b>🔨 2 — Maven 3.8+</b></summary>

Download from [maven.apache.org](https://maven.apache.org/download.cgi), extract and add `bin/` to your system `PATH`.

```bash
mvn -version
# Apache Maven 3.x.x ...
```
</details>

<details>
<summary><b>🦙 3 — Ollama + Models</b></summary>

Download from [ollama.com](https://ollama.com), then pull the required models:

```bash
ollama pull nomic-embed-text   # Embedding model  (768D vectors)
ollama pull llama3.2           # Generation model (RAG answers)
```
</details>

---

### ▶️ Run in 4 Steps

```bash
# 1️⃣  Clone the repository
git clone https://github.com/YOUR_USERNAME/RAGForge.git
cd RAGForge

# 2️⃣  Build the project
mvn package

# 3️⃣  Run the JAR
java -jar target/vectordb.jar

# 4️⃣  Open in your browser
open http://localhost:8080
```

On successful startup you will see:

```
=== RAGForge — AI-Powered Semantic Search Engine ===
  http://localhost:8080
  20 demo vectors | 16 dims | HNSW + KD-Tree + BruteForce
  Ollama: ONLINE
    embed : nomic-embed-text
    gen   : llama3.2
```

> 🔧 **Change the port:** edit `src/main/resources/application.properties` → `server.port=9090`

---

### 💡 Running in IntelliJ IDEA

1. **File → Open** → select the project folder
2. Click **Trust Project**
3. Wait for Maven dependencies to resolve
4. Open `VectorDBApplication.java`
5. Click the green **▶ Run** button
6. Visit `http://localhost:8080`

---

## 🔌 REST API Reference

### 🎯 Demo Vector Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/search?v=f1,f2,...&k=5&metric=cosine&algo=hnsw` | KNN semantic search |
| `POST` | `/insert` | Insert a new vector |
| `DELETE` | `/delete/{id}` | Remove a vector by ID |
| `GET` | `/items` | List all stored vectors |
| `GET` | `/benchmark?v=...&k=5&metric=cosine` | Compare all 3 algorithm speeds |
| `GET` | `/hnsw-info` | Inspect HNSW graph structure |
| `GET` | `/stats` | Database statistics |

### 🤖 RAG Document Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/doc/insert` | Embed and store a document |
| `DELETE` | `/doc/delete/{id}` | Delete a document chunk |
| `GET` | `/doc/list` | List all stored document chunks |
| `POST` | `/doc/search` | Semantic search over documents |
| `POST` | `/doc/ask` | **Full RAG** — question → retrieval → LLM answer |
| `GET` | `/status` | Ollama + DB health check |

### 📋 Sample Requests

**Insert a Document**
```json
POST /doc/insert
{
  "title": "System Design Notes",
  "text": "HNSW builds a multilayer graph for approximate nearest neighbour search..."
}
```

**Ask a Question (Full RAG)**
```json
POST /doc/ask
{
  "question": "What is HNSW and why is it used in production?",
  "k": 3
}
```

**Benchmark All Algorithms**
```
GET /benchmark?v=0.1,0.9,0.4,0.3,0.7,0.2,0.5,0.8,0.1,0.6,0.3,0.4,0.7,0.2,0.9,0.5&k=5&metric=cosine
```

---

## 🧠 Algorithms Deep-Dive

### ⚡ HNSW — Hierarchical Navigable Small World

> The industry standard. Used by **Pinecone**, **Weaviate**, and **Chroma** in production.

- Builds a **multilayer graph** — top layers are sparse long-range connections, bottom layers are dense local connections
- Search begins at the top layer and zooms in with each descent
- **O(log N)** complexity — blazing fast at scale
- Delivers approximate nearest neighbours with near-perfect accuracy

```
Layer 2:  ●────────────────────────────●
Layer 1:  ●──────●─────────────────●───●
Layer 0:  ●──●──●──●──●──●──●──●──●───●  ← dense, exact neighborhood
```

### 🌲 KD-Tree — K-Dimensional Tree

- Recursively partitions space along alternating axes (axis-aligned hyperplanes)
- Efficient for **low-dimensional data** (< 20 dimensions)
- **O(log N)** average case, degrades with high dimensionality (the "curse of dimensionality")
- Ideal for spatial queries and smaller vector sets

### 🔍 Brute Force — Exact Linear Scan

- Compares the query against **every single vector** in the database
- Always returns the **exact** nearest neighbour — 100% accurate
- **O(N)** — becomes prohibitively slow at scale
- Used as the **ground truth baseline** for benchmarking accuracy

---

## 📐 Distance Metrics

| Metric | Formula | Best Used For |
|---|---|---|
| **Cosine Similarity** | `cos(θ) = (A·B) / (‖A‖‖B‖)` | Text embeddings, semantic search |
| **Euclidean Distance** | `√Σ(aᵢ - bᵢ)²` | Spatial data, image features |
| **Manhattan Distance** | `Σ|aᵢ - bᵢ|` | Grid-based problems, sparse vectors |

---

## 🎯 Interview-Ready Concepts

<details>
<summary><b>Q: What is a Vector Database?</b></summary>

A vector database stores data as high-dimensional numerical vectors and retrieves them by **semantic similarity** rather than exact key lookup. This enables search based on *meaning*, not just keywords.
</details>

<details>
<summary><b>Q: What is RAG (Retrieval-Augmented Generation)?</b></summary>

RAG is a technique where you:
1. **Embed** your documents into vectors and store them
2. **Retrieve** the most semantically relevant chunks for a query
3. **Pass** those chunks as context to an LLM
4. **Generate** a grounded, accurate answer — reducing hallucinations

</details>

<details>
<summary><b>Q: Why HNSW over Brute Force?</b></summary>

Brute Force is **O(N)** — with 1 million vectors it checks all 1M every single query. HNSW is **O(log N)** — it checks only ~20–30 nodes per query. Same effective accuracy, over **1000× faster** at scale.
</details>

<details>
<summary><b>Q: Why is this project valuable on a resume?</b></summary>

- Demonstrates understanding of **core AI infrastructure** (vector DBs, embeddings, RAG)
- Shows ability to implement **advanced data structures** (HNSW, KD-Tree) from scratch
- Proves capability to build a **full-stack system** (Spring Boot REST API + LLM integration + Web UI)
- Differentiates from "I called the OpenAI API" by going one layer deeper
</details>

---

## 🛠️ Tech Stack

| Technology | Version | Purpose |
|---|---|---|
| ☕ **Java** | 17 | Core language |
| 🍃 **Spring Boot** | 3.2 | HTTP server, REST API, DI |
| 🔧 **Jackson** | (bundled) | JSON serialization |
| 🦙 **Ollama** | Latest | Local LLM runtime |
| 📦 **nomic-embed-text** | Latest | 768D text embeddings |
| 💬 **llama3.2** | Latest | Answer generation |

---

## 📸 Screenshots

> *Web UI · Scatter Plot · Algorithm Benchmark*

<img width="1919" height="904" alt="image" src="https://github.com/user-attachments/assets/5ee1c965-671d-43aa-a6ab-beb30000458c" />
</br>
<img width="1918" height="908" alt="image" src="https://github.com/user-attachments/assets/340bbcf8-7831-46ac-8737-6767b7e64e7c" />
</br>

https://github.com/user-attachments/assets/ef635c9c-25c8-4dc9-a341-3e40bf452ed5




<!-- Add screenshots here: -->
<!-- ![Dashboard](screenshots/dashboard.png) -->
<!-- ![PCA Scatter](screenshots/scatter.png) -->
<!-- ![Benchmark](screenshots/benchmark.png) -->

---

## 👨‍💻 Author

<div align="center">

**Kalpana**
*B.Tech CSE — NIET Greater Noida*

[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github)](https://github.com/Kalpu2004)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/kalpana-636300256/)

</div>

---

## 📄 License

This project is licensed under the **MIT License** — free to use, modify, and distribute.

See [LICENSE](LICENSE) for full details.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:24243e,50:302b63,100:0f0c29&height=120&section=footer" width="100%"/>

**If this project helped you understand AI search internals, please ⭐ the repo!**

*Built with ☕ Java · 🦙 Ollama · 💜 Passion*

</div>
