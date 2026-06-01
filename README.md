# Simple Bank

A full-stack banking REST API and gRPC service built with Go, featuring async task processing, JWT/PASETO authentication, and a Vue.js frontend.

## Tech Stack

### Backend

| Technology | Purpose |
|------------|---------|
| **Go 1.24** | Primary language |
| **PostgreSQL 14** | Relational database |
| **Redis 7** | Async task queue (Asynq) & session store |
| **gRPC** | High-performance RPC framework |
| **gRPC-Gateway** | REST ↔ gRPC reverse proxy |
| **Protocol Buffers** | API schema definition & code generation |
| **sqlc** | Type-safe SQL → Go code generation |
| **golang-migrate** | Database schema migrations |
| **PASETO / JWT** | Token-based authentication |
| **Asynq** | Distributed async task processing |
| **Gin** | HTTP web framework (alternative) |
| **Zerolog** | Structured logging |
| **Viper** | Configuration management |
| **Testify** | Unit testing & assertions |
| **Mock** | Interface mocking for tests |

### Frontend

| Technology | Purpose |
|------------|---------|
| **Vue 3** | Reactive UI framework |
| **TypeScript** | Type-safe JavaScript |
| **Vite** | Fast build tool & dev server |
| **PrimeVue** | UI component library |
| **Vue Router** | Client-side routing |
| **Axios** | HTTP client |
| **Vitest** | Unit testing framework |

### Infrastructure

| Technology | Purpose |
|------------|---------|
| **Docker** | Containerization |
| **Docker Compose** | Multi-service orchestration |
| **Kubernetes (EKS)** | Production deployment |
| **Swagger/OpenAPI** | API documentation |

## Project Structure

```
simplebank/
├── api/                  # REST API handlers (Gin)
├── gapi/                 # gRPC API handlers
├── pb/                   # Generated protobuf Go code
├── proto/                # Protocol Buffer definitions
├── db/
│   ├── migration/        # SQL migration files
│   ├── mock/             # Generated mock store
│   └── sqlc/             # Generated sqlc code
├── doc/                  # Swagger/OpenAPI docs
│   └── swagger/
├── eks/                  # Kubernetes deployment configs
├── frontend/             # Vue.js frontend app
│   └── src/
├── mail/                 # Email sender (Gmail SMTP)
├── token/                # JWT & PASETO token makers
├── util/                 # Config, random, password utilities
├── val/                  # Input validation
├── worker/               # Async task processor (Asynq)
│   └── mock/
├── app.env               # Environment variables
├── docker-compose.yaml   # Docker Compose config
├── Dockerfile            # Multi-stage Docker build
├── Makefile              # Development commands
├── sqlc.yaml             # sqlc configuration
└── main.go               # Application entry point
```

## Getting Started

### Prerequisites

- Go 1.24+
- Docker & Docker Compose
- PostgreSQL 14
- Redis 7
- Node.js 18+
- sqlc (`go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest`)
- migrate (`go install -tags 'postgres' github.com/golang-migrate/migrate/v4/cmd/migrate@latest`)
- protoc (Protocol Buffers compiler)

### Quick Start with Docker

```bash
# Clone the repository
git clone https://github.com/bivek7xdd/simplebank.git
cd simplebank

# Start all services
docker-compose up --build
```

This will start:
- PostgreSQL on port `5432`
- Redis on port `6379`
- API server on port `8080` (HTTP) and `9090` (gRPC)

### Manual Setup

```bash
# 1. Start PostgreSQL and Redis
docker run --name postgres -p 5432:5432 -e POSTGRES_USER=root -e POSTGRES_PASSWORD=secret -d postgres:14-alpine
docker run --name redis -p 6379:6379 -d redis:7-alpine

# 2. Create database
docker exec -it postgres createdb --username=root --owner=root simple_bank

# 3. Run migrations
migrate -path db/migration -database "postgresql://root:secret@localhost:5432/simple_bank?sslmode=disable" up

# 4. Generate code (optional)
make sqlc      # Generate sqlc code
make proto     # Generate protobuf code
make mock      # Generate mocks

# 5. Run the server
go run main.go
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

The frontend runs on `http://localhost:3000` by default.

## API Endpoints

### gRPC Server (port 9090)

| Service | Method | Description |
|---------|--------|-------------|
| SimpleBank | CreateUser | Register new user |
| SimpleBank | LoginUser | Authenticate user |
| SimpleBank | UpdateUser | Update user profile |
| SimpleBank | VerifyEmail | Verify email address |

### REST API (port 8080)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/v1/create_user` | Register new user |
| POST | `/v1/login_user` | Login and get tokens |
| PUT | `/v1/update_user` | Update user profile |
| GET | `/v1/verify_email` | Verify email address |
| GET | `/swagger/*` | Swagger UI documentation |

## Authentication

The API supports two token-based authentication methods:

- **PASETO (Platform-Agnostic Security Tokens)** - Default
- **JWT (JSON Web Tokens)** - Alternative

Tokens are issued on login:
- **Access Token**: Short-lived (default: 1 minute)
- **Refresh Token**: Long-lived (default: 24 hours)

## Async Task Processing

Background tasks are processed using Asynq (Redis-based):

- **Email Verification**: Sends verification emails asynchronously when users register

## Database

### Tables

- **users** - User accounts with username, email, hashed password
- **accounts** - Bank accounts with owner, balance, currency
- **entries** - Account transaction entries
- **transfers** - Money transfers between accounts
- **verify_emails** - Email verification tokens
- **sessions** - User sessions for refresh tokens

### Code Generation

```bash
# Generate Go code from SQL queries
make sqlc

# Run database migrations
make migrateup        # Apply all migrations
make migratedown      # Rollback all migrations
make migrateup1       # Apply next migration
make migratedown1     # Rollback last migration
make new_migration name=add_feature  # Create new migration
```

## Testing

```bash
# Run all tests
make test

# Run with verbose output
go test -v -cover -short ./...

# Run specific package tests
go test -v ./api/...
go test -v ./db/sqlc/...
go test -v ./token/...
```

## Configuration

All configuration is managed via `app.env`:

```env
ENVIRONMENT=development
DB_SOURCE=postgresql://root:secret@localhost:5432/simple_bank?sslmode=disable
HTTP_SERVER_ADDRESS=0.0.0.0:8080
GRPC_SERVER_ADDRESS=0.0.0.0:9090
TOKEN_SYMMETRIC_KEY=your-secret-key
ACCESS_TOKEN_DURATION=1m
REFRESH_TOKEN_DURATION=24h
REDIS_ADDRESS=0.0.0.0:6379
```

## Deployment

### Kubernetes (EKS)

Deployment configurations are in the `eks/` directory:

```bash
# Apply Kubernetes manifests
kubectl apply -f eks/
```

### Docker

```bash
# Build image
docker build -t simplebank .

# Run container
docker run -p 8080:8080 -p 9090:9090 --env-file app.env simplebank
```

## Development Commands

| Command | Description |
|---------|-------------|
| `make server` | Run the Go server |
| `make test` | Run all tests |
| `make sqlc` | Generate sqlc code |
| `make proto` | Generate protobuf code |
| `make mock` | Generate mocks |
| `make migrateup` | Apply database migrations |
| `make migratedown` | Rollback database migrations |
| `make new_migration name=xxx` | Create new migration file |
| `make redis` | Start Redis container |
| `make evans` | Start Evans gRPC client |
