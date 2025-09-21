# Elasticsearch Database Project

A Docker-based Elasticsearch and Kibana setup for development and testing.

## Project Structure

```
elastic-search-db/
├── docker-compose.yml          # Main docker compose configuration
├── docker-compose-test.yml     # Test environment configuration
├── elasticsearch/              # Elasticsearch configuration files
├── kibana/                     # Kibana configuration files
└── .gitignore                  # Git ignore rules
```

## Prerequisites

- Docker
- Docker Compose

## Quick Start

### Development Environment

1. Start the services:
   ```bash
   docker-compose up -d
   ```

2. Access the services:
   - Elasticsearch: http://localhost:9200
   - Kibana: http://localhost:5601

3. Stop the services:
   ```bash
   docker-compose down
   ```

### Test Environment

1. Start the test environment:
   ```bash
   docker-compose -f docker-compose-test.yml up -d
   ```

2. Stop the test environment:
   ```bash
   docker-compose -f docker-compose-test.yml down
   ```

## Services

### Elasticsearch
- Port: 9200
- Configuration located in `elasticsearch/` directory

### Kibana
- Port: 5601
- Configuration located in `kibana/` directory

## Data Persistence

Data is persisted using Docker volumes. To completely reset the data:

```bash
docker-compose down -v
```

## Troubleshooting

### Check service status
```bash
docker-compose ps
```

### View logs
```bash
docker-compose logs elasticsearch
docker-compose logs kibana
```

### Reset everything
```bash
docker-compose down -v
docker-compose up -d
```