# InsightLens: AI-Powered Market Intelligence Platform

**Live Demo**: [InsightLens](https://insightlens-nexus.vercel.app)

**Frontend**: [Insightlens Dashboard](https://github.com/NexusSavvy/InsightLens-Dashboard)

**Backend**: [Insightlens API](https://github.com/NexusSavvy/InsightLens-API)

**InsightLens** is a full-stack, AI-powered analytics platform that automates the extraction of business intelligence from unstructured web data. It transforms fragmented news articles and customer reviews into a cohesive, interactive dashboard for real-time market research.

---

## 🏗️ The Problem It Solves

In the fast-paced business world, market research is often a bottleneck:

- **Information Overload**: Analysts struggle to manually sift through thousands of news articles and reviews.

- **Latency**: Traditional reporting is slow; by the time data is compiled, it's often outdated.

- **Static Data**: Reports are usually read-only, preventing users from asking follow-up questions.

InsightLens solves this by:

1. **Aggregating** multi-source data (NewsAPI + Custom Web Scrapers) in real-time.

2. **Synthesizing** insights using a custom NLP pipeline (Summarization, Classification, QA).

3. **Delivering** results instantly via a geo-optimized global infrastructure.

---

## ✨ Key Features

- **Multi-Stage AI Pipeline**: Orchestrates Hugging Face Transformer models to perform text summarization, zero-shot topic classification, and context-aware question answering.

- **Edge-Computed Geo-Routing**: Implements **Vercel Edge Middleware** to dynamically route user traffic to the nearest backend instance (Virginia, US or Singapore), minimizing latency for a global user base.

- **Asynchronous Job Queue**: distinct from standard synchronous APIs, this uses FastAPI `BackgroundTasks` to handle intensive AI compute loads without blocking the user interface.

- **Multi-Source Ingestion**: Combines structured API data (NewsAPI) with unstructured data scraped from web pages (Customer Reviews) using BeautifulSoup and HTTPX.

- **Smart Caching Layer**: Features a time-based in-memory caching system to serve instantaneous results for frequent queries, reducing API costs and redundant computation.

---

## 🛠️ System Architecture

The application follows a decoupled client-server architecture, optimized for performance and scalability.

```
graph TD
    User((User)) -->|Request| Edge[Vercel Edge Network]
    Edge -->|Middleware| Router{Geo-Router}
    
    Router -->|User in America| US_Backend[Render Backend (Virginia)]
    Router -->|User in Asia| SG_Backend[Render Backend (Singapore)]
    
    US_Backend -->|Fetch| NewsAPI[News API]
    US_Backend -->|Scrape| Web[Web Scraper]
    US_Backend -->|Process| HF[Hugging Face AI]
    
    SG_Backend -->|Fetch| NewsAPI
    SG_Backend -->|Scrape| Web
    SG_Backend -->|Process| HF
```

---

## 🚀 Local Setup & Installation

Follow these instructions to run the project on your local machine.

**Prerequisites**

- Node.js (v18+)

- Python (v3.9+)

- Docker (Optional)

1. **Backend Setup** (`InsightLens-API`)

```sh
# Clone the repository
git clone https://github.com/NexusSavvy/InsightLens-API.git
cd InsightLens-API

# Create virtual environment
python -m venv venv
source venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure Environment Variables
# Create a .env file and add your keys:
# NEWS_API_KEY=your_key_here
# HF_API_KEY=your_key_here

# Run the server
uvicorn main:app --reload
```

The backend will start at `http://localhost:8000`

2. **Frontend Setup** (`InsightLens-Dashboard`)

```sh
# Clone the repository
git clone https://github.com/NexusSavvy/InsightLens-Dashboard.git
cd InsightLens-Dashboard

# Install dependencies
npm install

# Run the development server
npm run dev
```

The frontend will start at `http://localhost:3000`






