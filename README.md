# TaskForge

An asynchronous job processing system built with Rust, designed to explore backend engineering, concurrent processing, and reliable job execution.

## Project Status

Early development — v0.1.0

## Features

### Implemented

- Asynchronous HTTP server using Axum and Tokio
- Health check REST endpoint
- Custom API error types
- Shared job models
- JSON serialization and deserialization
- Modular project structure

### Planned

- Job submission and retrieval endpoints
- PostgreSQL-backed job queue
- Background job processing
- Job scheduling and retry mechanisms
- Authentication and authorization
- Automated testing
- Docker containerization
- CI/CD with GitHub Actions

## Technology Stack

| Technology | Purpose |
|---|---|
| Rust | Primary programming language |
| Axum | REST API framework |
| Tokio | Asynchronous runtime |
| Serde | Serialization and deserialization |
| Cargo | Build and dependency management |
| Git | Version control |

## Project Structure

```text
TaskForge/
├── api/       # HTTP API service
├── shared/    # Shared job models
├── worker/    # Planned background processing service
├── src/       # Root package
├── Cargo.toml
└── README.md
```

## Getting Started

### Prerequisites

- Rust and Cargo
- Microsoft C++ Build Tools (Windows MSVC)

### Clone the Repository

```bash
git clone https://github.com/Tsummers3/TaskForge.git
cd TaskForge
```

### Run the API

```bash
cargo run --manifest-path api/Cargo.toml
```

The API runs at http://localhost:3000.

### Health Check

```http
GET /health
```

Example response:

```json
{
    "status": "ok",
    "message": "Server is running"
}
```

## Development Roadmap

- [x] Initialize Rust project
- [x] Configure API dependencies
- [x] Implement health check endpoint
- [x] Define shared job models
- [ ] Configure Cargo workspace
- [ ] Implement job management endpoints
- [ ] Integrate PostgreSQL
- [ ] Implement background worker
- [ ] Add automated tests
- [ ] Configure Docker and CI/CD

## Author

Terrance Summers

Computer Science Student — Arkansas State University

[LinkedIn](https://www.linkedin.com/in/tsummers2003/)
