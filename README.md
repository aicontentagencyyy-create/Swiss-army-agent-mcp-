# n8n AI Agent System

A production-ready n8n automation platform with AI-powered workflows, data processing pipelines, and intelligent orchestration.

## Features

- 🤖 **AI Agent Orchestrator**: GPT-4 powered workflow routing
- 📊 **Data Processor**: ETL pipeline for ingestion and transformation
- 🔄 **Scheduled Automation**: Cron-based workflow execution
- 📝 **PostgreSQL Integration**: Scalable data storage
- 🐳 **Docker Deployment**: Complete containerized setup
- 📈 **Monitoring & Logging**: Built-in observability
- 🔐 **Security Best Practices**: Environment-based configuration

## Quick Start

### Prerequisites
- Docker & Docker Compose
- Node.js 18+
- API Keys: OpenAI, Slack

### Installation

```bash
git clone https://github.com/aicontentagencyyy-create/Swiss-army-agent-mcp-.git
cd Swiss-army-agent-mcp-

cp .env.example .env
nano .env

docker-compose up -d

# Access at http://localhost:5678
```

## Directory Structure

```
├── .github/workflows/
│   └── n8n-deploy.yml
├── workflows/
│   ├── ai-agent-orchestrator.json
│   └── data-processor.json
├── docker-compose.yml
├── .env.example
├── README.md
├── ARCHITECTURE.md
├── WORKFLOWS.md
└── API_INTEGRATION.md
```

## Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md) - System design and topology
- [WORKFLOWS.md](WORKFLOWS.md) - Workflow documentation
- [API_INTEGRATION.md](API_INTEGRATION.md) - API integration guide

## License

MIT License - see LICENSE file