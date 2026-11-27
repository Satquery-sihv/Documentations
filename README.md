# SatQuery

> **AI-driven satellite data querying & analytics platform**  
> *Your natural-language gateway to Earth observation intelligence*

[![SIH 2026](https://img.shields.io/badge/SIH-2026-blue)](https://www.sih.gov.in/)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11+-green.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.95+-teal.svg)](https://fastapi.tiangolo.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 🌍 The Problem

Satellite data is everywhere—but fragmented.

Scientists, urban planners, environmental consultants, and researchers spend weeks manually:
- Collecting imagery from multiple platforms (Sentinel-2, Landsat, Copernicus, Google Earth Engine)
- Wrangling geospatial formats (GeoTIFF, NetCDF, HDF5)
- Running custom analysis pipelines for each project
- Synthesizing findings into reports

**There's no unified, intelligent interface.**

## ✨ SatQuery: The Solution

Ask natural language questions about satellite data. Get instant answers with visualizations, change maps, and narrative insights—powered by a multi-agent AI system.

```
User: "How much deforestation occurred in the Amazon Q3 2024?"
         ↓
    [Query Planner Agent] — Decompose intent
         ↓
    [Data Fetcher Agent] — Retrieve Sentinel-2 imagery
         ↓
    [RAG Retrieval] — Find similar past analyses
         ↓
    [Analysis Agent] — Compute change detection, NDVI trends
         ↓
    [LLM Synthesis Agent] — Generate narrative, visualizations, PDF
         ↓
Result: Interactive dashboard + downloadable report
```

## 🎯 Key Features

| Feature | Description |
|---------|------------|
| **Smart Query Parsing** | Natural-language intent classification → location, time range, data type, analysis type |
| **Multi-Source Retrieval** | Unified API for Sentinel-2, Landsat, Copernicus, Google Earth Engine, Planet Labs |
| **RAG-Powered Search** | Vector embeddings for historical analyses, metadata, and similar queries |
| **Geospatial Analysis** | NDVI, NDBI, deforestation detection, flood mapping, urban growth tracking |
| **Interactive Dashboards** | Real-time visualizations, change maps, time-series charts |
| **PDF Reports** | Synthesized narratives with charts, statistics, and methodology |
| **Multi-Agent Orchestration** | 5 specialized agents collaborate via Claude API |

## 🏗 Architecture

### The 5-Agent Orchestration

1. **Query Planner Agent**
   - Decomposes user question into sub-tasks
   - Identifies spatial extent, temporal range, and analysis type
   - Coordinates workflow

2. **Data Fetcher Agent**
   - Queries satellite APIs (OAuth, credentials, rate limits)
   - Pre-processes imagery (radiometric correction, cloud masking)
   - Caches results in S3/blob storage

3. **Index Manager Agent**
   - Maintains PostgreSQL + pgvector RAG indices
   - Embeds historical analyses & metadata
   - Enables semantic search over past projects

4. **Analysis Agent**
   - Runs NumPy/GDAL computations
   - Generates change maps, statistics, time-series
   - Exports GeoJSON/GeoTIFF results

5. **Report Generator Agent**
   - Synthesizes findings into narratives via Claude
   - Creates PDF reports with charts & methodology
   - Generates shareable links

### Data Flow

```
┌─────────────────────────────────────────────────────────┐
│                   User Query (NLP)                       │
└────────────┬────────────────────────────────────────────┘
             │
        ┌────▼──────────────────┐
        │  Query Planner Agent  │ (Claude orchestration)
        └────┬──────────────────┘
             │
   ┌─────────┼──────────┬──────────────┐
   │         │          │              │
┌──▼──┐  ┌───▼──┐  ┌───▼──┐   ┌──────▼────┐
│Data │  │RAG   │  │Index │   │Analysis   │
│Fetch│  │Search│  │Update│   │Pipeline   │
└──┬──┘  └───┬──┘  └───┬──┘   └──────┬────┘
   │         │         │             │
   └─────────┼─────────┴─────────────┘
             │
        ┌────▼──────────────────┐
        │ Report Generator Agent│ (PDF, charts, narrative)
        └────┬──────────────────┘
             │
    ┌────────▼─────────────┐
    │  User-facing Result  │
    │ (Dashboard + Report) │
    └──────────────────────┘
```

## 💻 Tech Stack

| Layer | Technology |
|-------|------------|
| **AI/LLM** | Claude API (Sonnet 4) · Anthropic SDK |
| **Agent Orchestration** | LangChain · Tool calling · Prompt engineering |
| **Geospatial** | GDAL · Rasterio · GeoPandas · Shapely |
| **Data Processing** | NumPy · SciPy · Scikit-image · Pandas |
| **Backend** | FastAPI · Pydantic · SQLModel |
| **Database** | PostgreSQL 15 · pgvector (vector embeddings) |
| **Caching & Storage** | Redis · AWS S3 (or local) |
| **Frontend** | React 18 · Mapbox GL · Plotly |
| **DevOps** | Docker · Docker Compose · GitHub Actions |

## 🚀 Quick Start

### Prerequisites
- Python 3.11+
- PostgreSQL 15+ with pgvector extension
- Docker & Docker Compose (optional)
- API keys: Anthropic, Google Earth Engine, Copernicus

### Installation

```bash
# Clone repo
git clone https://github.com/AyushDas4890/SatQuery.git
cd SatQuery

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Configuration

Create a `.env` file:

```env
# Anthropic
ANTHROPIC_API_KEY=sk-...

# Geospatial APIs
GOOGLE_EARTH_ENGINE_KEY=path/to/credentials.json
GOOGLE_CLOUD_PROJECT=your-project
COPERNICUS_USERNAME=your-username
COPERNICUS_PASSWORD=your-password
PLANETARY_API_KEY=...

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/satquery
REDIS_URL=redis://localhost:6379

# Storage
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_S3_BUCKET=satquery-data

# Frontend
MAPBOX_TOKEN=pk_...
REACT_APP_API_URL=http://localhost:8000
```

### Run

```bash
# Start all services (DB, Redis, backend, frontend)
docker-compose up -d

# Or manually:
# 1. Backend
uvicorn satquery.api:app --reload

# 2. Frontend (in another terminal)
cd frontend
npm start
```

Visit **http://localhost:3000**

## 📝 Example Queries

Try these to see SatQuery in action:

```
🌲 "How much forest was lost in the Amazon rainforest between 2020 and 2024?"

💧 "Show me the extent of flooding in Pakistan during the 2023 monsoon season"

🏙️ "What's the urban expansion rate in Bangalore over the last decade?"

🌾 "Track NDVI trends for wheat cultivation in Punjab for the past 5 years"

🌊 "How has the Aral Sea area changed since 2000? Generate a report."

💰 "Identify areas suitable for solar farm development in Rajasthan"
```

## 📊 Example Output

### Dashboard
- Interactive map with change overlays
- Time-series charts (NDVI, area, pixel counts)
- Before/after imagery sliders
- Statistical summaries

### PDF Report
- Executive summary with key findings
- Methodology & data sources
- High-res maps & change detection visualizations
- Quantitative analysis tables
- Conclusions & recommendations

## 🔄 Workflow

1. **User asks** → Natural language query
2. **System decomposes** → Sub-tasks created by Query Planner
3. **Data ingestion** → Multi-source satellite imagery fetched
4. **RAG enrichment** → Historical analyses retrieved for context
5. **Geospatial analysis** → Indices, masks, time-series computed
6. **AI synthesis** → Claude generates narrative insights
7. **Delivery** → Dashboard + PDF report generated

## 🧪 Testing

```bash
# Run unit tests
pytest tests/ -v

# Coverage report
pytest --cov=satquery tests/

# Integration tests (requires services running)
pytest tests/integration/ -v
```

## 📦 Project Structure

```
SatQuery/
├── satquery/
│   ├── api/                    # FastAPI routes
│   ├── agents/                 # Multi-agent orchestration
│   │   ├── planner.py
│   │   ├── fetcher.py
│   │   ├── analyzer.py
│   │   ├── reporter.py
│   │   └── index_manager.py
│   ├── services/               # Business logic
│   │   ├── geospatial.py
│   │   ├── rag.py
│   │   └── report_generation.py
│   ├── models/                 # Data models
│   ├── utils/                  # Helpers
│   └── main.py                 # Entry point
├── frontend/                   # React dashboard
├── tests/                      # Unit & integration tests
├── docker-compose.yml
├── requirements.txt
└── README.md
```

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Areas to Help
- [ ] Add new satellite data sources (ESA, JAXA, NOAA)
- [ ] Enhance geospatial algorithms (segmentation, ML-based classification)
- [ ] Build domain-specific analysis templates (agriculture, water, urban)
- [ ] Improve PDF report formatting and visualization
- [ ] Optimize agent prompts and RAG retrieval

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

## 👨‍💻 Author

**Ayush Das** — AI/ML Engineer, LLM & Geospatial Specialist  
🔗 [GitHub](https://github.com/AyushDas4890) · [Email](mailto:das.ayush4890@gmail.com)

## 🙏 Acknowledgments

- **Smart India Hackathon 2026** for the problem statement
- **Anthropic Claude API** for multi-agent orchestration
- **Open Geospatial Foundation** libraries (GDAL, GEOS)
- Earth observation communities on Copernicus & Google Earth Engine

## 📚 Resources

- [Sentinel-2 Data Guide](https://scihub.copernicus.eu/dhus/#/home)
- [Google Earth Engine Docs](https://developers.google.com/earth-engine)
- [LangChain Multi-Agent](https://python.langchain.com/docs/modules/agents/)
- [Anthropic Tool Use](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)

---

**Questions?** Open an issue or reach out via email.

**Want to demo SatQuery?** [Schedule a call](mailto:das.ayush4890@gmail.com?subject=SatQuery%20Demo)

**Star ⭐ if you find this useful!**