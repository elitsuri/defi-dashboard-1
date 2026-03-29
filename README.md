# defi-dashboard

> DeFi Dashboard: DeFi protocol dashboard with yield tracking and wallet integration

## ✨ Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway

## 🧰 Tech Stack
TypeScript, ethers.js, Node.js, MongoDB

## 🏗️ Architecture
Three-tier architecture: TypeScript, ethers.js backend, React/TypeScript frontend, PostgreSQL database. Containerized with Docker.

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/defi-dashboard
cd defi-dashboard

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
