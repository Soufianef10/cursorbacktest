# PWB-AlphaEvolve X

**Enterprise-Grade Multi-Asset Backtesting Platform with AI-Driven Strategy Evolution**

## Overview

PWB-AlphaEvolve X is an institutional-quality backtesting platform that delivers advanced strategy development across all major asset classes (Futures, Stocks, ETFs, FX, Bonds). The platform combines:

- **Hybrid Backtesting Engine**: Vectorized speed with event-driven accuracy
- **AI-Powered Knowledge Mining**: RAG-powered LLM integration for mining academic papers, books, and real-time web data
- **Agentic Strand Filtering**: Multi-agent system for automated strategy evaluation
- **Real-Time Frontend**: Modern React-based UI with live updates and interactive visualizations

## Key Features

### Backend
- Futures-first architecture with native handling of term structure, rollovers, and funding rates
- Vectorized + Event-driven hybrid engine for both speed and accuracy
- AWS Bedrock Claude 4.5 integration for intelligent strategy generation
- Multi-source knowledge mining (arXiv, Books, Web, GitHub, TradingView)
- Walk-forward optimization with purging and embargo
- Machine learning integration for regime detection and volatility forecasting

### Frontend
- React 18 + TypeScript with modern tooling (Vite, TanStack Query, TanStack Router)
- Real-time WebSocket updates for backtest progress
- TradingView Lightweight Charts for financial visualization
- Knowledge graph visualization with Cytoscape.js
- Monaco Editor for strategy code editing
- Responsive design with mobile support

## Project Structure

```
cursorbacktest/
├── backend/              # Python backend (alphaevolve)
│   ├── data/            # Data management
│   ├── backtester/      # Hybrid engine
│   ├── knowledge/       # Mining & RAG
│   ├── synthesis/       # Strategy generation
│   └── api/             # FastAPI endpoints
├── frontend/            # React frontend
│   ├── src/
│   │   ├── core/        # Providers, layouts, hooks
│   │   ├── features/    # Feature modules
│   │   └── shared/      # Shared components
├── terraform/           # Infrastructure as code
└── docs/                # Documentation
```

## Documentation

- [Backend Specification](./backend.md) - Complete backend architecture and implementation details
- [Frontend Specification](./frontend.md) - Frontend architecture, UI/UX design, and component specifications

## Technology Stack

### Backend
- Python 3.11+
- FastAPI
- Polars (DataFrames)
- Numba (Vectorization)
- AWS Services (ECS, RDS, S3, Bedrock, Neo4j)
- PostgreSQL with pgvector
- DuckDB

### Frontend
- React 18.x + TypeScript 5.x
- Vite 5.x
- Tailwind CSS 3.x
- shadcn/ui
- TradingView Lightweight Charts
- Socket.IO client
- TanStack Query & Router

## Getting Started

### Prerequisites
- Python 3.11+
- Node.js 18+
- AWS Account (for production deployment)
- Docker (for local development)

### Installation

```bash
# Clone the repository
git clone https://github.com/Soufianef10/cursorbacktest.git
cd cursorbacktest

# Backend setup
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# Frontend setup
cd ../frontend
npm install
```

### Development

```bash
# Start backend API
cd backend
uvicorn alphaevolve.api.main:app --reload

# Start frontend dev server
cd frontend
npm run dev
```

## License

[To be determined]

## Contributing

[Contributing guidelines to be added]

## Contact

Repository: https://github.com/Soufianef10/cursorbacktest

