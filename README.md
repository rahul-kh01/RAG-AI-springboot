
# GenAI Spring Boot Application

### RAG + Tool Calling with Spring AI, Ollama & PgVector (Local LLMs)

This repository demonstrates how to build a **fully local, production-style GenAI backend** using **Java and Spring Boot**, combining **Retrieval-Augmented Generation (RAG)** and **LLM Tool / Function Calling**.

The goal is not a toy chatbot, but a **backend-aware LLM system** that can:

* Answer questions grounded in private documents
* Decide when to invoke backend Java logic
* Run entirely on local infrastructure (no external LLM APIs)

---

## ✨ Features

* **Local LLM inference** using Ollama
* **RAG (Retrieval-Augmented Generation)** with PDF ingestion
* **Vector search** using PostgreSQL + pgvector
* **LLM Tool / Function Calling** via Spring AI ToolCallbacks
* **Docker Compose** for infrastructure setup
* **Java-first GenAI architecture** (no Python dependency)

---

## 🏗️ Architecture Overview

```
User Request
   ↓
Spring Boot REST Controller
   ↓
Spring AI ChatClient
   ↓
Ollama LLM (llama3.1)
   ↓
 ├─ Tool Calling (Java backend functions)
 └─ Vector Search (PgVector)
   ↓
Final grounded response
```

---

## 🧰 Tech Stack

| Component       | Technology             |
| --------------- | ---------------------- |
| Language        | Java 21                |
| Framework       | Spring Boot 3.5        |
| AI Framework    | Spring AI 1.1.2        |
| LLM Runtime     | Ollama                 |
| Chat Model      | llama3.1               |
| Embeddings      | nomic-embed-text       |
| Vector Database | PostgreSQL + pgvector  |
| Infrastructure  | Docker, Docker Compose |

---

## ✅ Prerequisites

Make sure the following are installed:

* Java 21
* Docker & Docker Compose
* Ollama
* Maven
* Git

---

## 🔧 Step 1: Clone the Repository

```bash
git clone https://github.com/<your-username>/genai.git
cd genai
```

---

## 🐳 Step 2: Start Infrastructure (Postgres + PgVector)

`docker-compose.yml` provisions PostgreSQL with pgvector support.

```yaml
version: "3.9"

services:
  pgvector:
    image: pgvector/pgvector:pg16
    container_name: pgvector
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: mydatabase
      POSTGRES_USER: myuser
      POSTGRES_PASSWORD: secret
    volumes:
      - pgvector-data:/var/lib/postgresql/data

volumes:
  pgvector-data:
```

Start containers:

```bash
docker compose up -d
```

Verify:

```bash
docker ps
```

---

## 🤖 Step 3: Setup Ollama Models

Pull required models:

```bash
ollama pull llama3.1
ollama pull nomic-embed-text
```

Verify:

```bash
ollama list
```

### ⚠️ Model Compatibility (Important)

| Model        | Tool Calling Support |
| ------------ | -------------------- |
| gemma:2b     | ❌ No                 |
| phi3         | ❌ No                 |
| llama3 / 3.1 | ✅ Yes                |

> Tool calling **will not work** unless the model natively supports it.

---

## ⚙️ Step 4: Application Configuration

`application.yml`

```yaml
spring:
  application:
    name: genai

  datasource:
    url: jdbc:postgresql://localhost:5432/mydatabase
    username: myuser
    password: secret
    driver-class-name: org.postgresql.Driver

  ai:
    ollama:
      base-url: http://localhost:11434

      chat:
        options:
          model: llama3.1
          temperature: 0.2

      embedding:
        options:
          model: nomic-embed-text

vectorstore:
  pgvector:
    table-name: embeddings
    dimensions: 768
    initialize-schema: true

logging:
  level:
    org.springframework.ai: DEBUG
```

---

## 🗂️ Step 5: PDF Ingestion (RAG)

Place your PDF file at:

```
src/main/resources/India_Constitution.pdf
```

On application startup:

* PDF is split into chunks
* Chunks are embedded using `nomic-embed-text`
* Vectors are stored in pgvector

---

## ▶️ Step 6: Run the Application

```bash
./mvnw spring-boot:run
```

or

```bash
mvn spring-boot:run
```

---

## 🔍 Verify Database State

Connect to Postgres:

```bash
docker exec -it pgvector psql -U myuser -d mydatabase
```

List tables:

```sql
\dt
```

Check embeddings:

```sql
SELECT COUNT(*) FROM embeddings;
```

---

## 🌤️ Tool Calling Example (Weather)

**Endpoint**

```
GET /weather?message=What is the weather in Gurugram?
```

**Flow**

1. LLM detects intent
2. Invokes Java backend function via `ToolCallback`
3. Tool returns structured data
4. LLM formats the final response

---

## 📚 RAG Example (Indian Constitution)

**Endpoint**

```
GET /law?question=What is Article 21?
```

**Flow**

1. Relevant document chunks retrieved from pgvector
2. Context injected into prompt
3. LLM answers grounded in source documents

---

## 🧪 Debugging Tips

Enable detailed AI logs:

```yaml
logging:
  level:
    org.springframework.ai: DEBUG
```

Look for messages like:

```
Invoking tool: currentWeather
```

---

## 🚨 Common Errors & Fixes

**❌ Tool calling not working**
➡ Ensure you are using `llama3 / llama3.1`

**❌ JDBC authentication failure**
➡ Verify Docker env vars match `application.yml`

**❌ Embeddings table empty**
➡ Ensure embedding model is pulled and running

---

## 🧠 Key Engineering Learnings

* Tool calling is **model-dependent**
* Spring AI 1.1.x uses **ToolCallbacks**, not annotations
* RAG requires embedding models to be running at ingestion time
* Low temperature improves RAG accuracy
* Ollama enables fully local GenAI pipelines
* Java + Spring is production-ready for GenAI systems

---

## 🚀 Future Enhancements

* Real weather API integration
* Streaming chat responses
* Multi-tool orchestration
* Authentication & rate limiting
* UI with React / Next.js

---

## 🙌 Credits

Built using **Spring AI**, **Ollama**, and **PgVector**, inspired by real-world GenAI production challenges.

---

## ⭐ Support

If you found this useful:

* Give the repo a ⭐
* Fork it and extend it
* Use it as a reference for Java-based GenAI systems

