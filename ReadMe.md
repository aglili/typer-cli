# 🩺 API Health Checker CLI

Monitor your API endpoints with ease from the command line.

## Installation

```bash
pip install healthcheck-cli
```

## Quick Start

```bash
# Add an endpoint
healthcheck health add "my-api" "https://api.example.com/health"

# Check all endpoints
healthcheck health check --all

# Monitor continuously (every 30 seconds)
healthcheck health monitor --all
```

## Commands

### Add endpoints
```bash
healthcheck health add <name> <url> [--description "text"] [--timeout 10]
```

### Check health
```bash
# Check specific endpoint
healthcheck health check "my-api"

# Check all endpoints
healthcheck health check --all
```

### Monitor continuously
```bash
# Monitor specific endpoint every 30 seconds
healthcheck health monitor "my-api"

# Monitor all endpoints every 60 seconds  
healthcheck health monitor --all --interval 60
```

### Manage endpoints
```bash
# List all endpoints
healthcheck health list

# Remove endpoint
healthcheck health remove "my-api"

# Export configuration
healthcheck health export --output config.json

# Import configuration
healthcheck health import-config config.json
```

## Status Indicators

- 🟢 **Healthy** (200-299 status codes)
- 🟡 **Warning** (300-399 status codes) 
- 🔴 **Error** (400+ status codes or connection issues)

**Response Time Colors:**
- Green: < 200ms | Yellow: 200-1000ms | Red: > 1000ms

## Example Workflow

```bash
# Set up your endpoints
healthcheck health add "web-api" "https://api.mysite.com/health"
healthcheck health add "auth" "https://auth.mysite.com/ping" --timeout 5
healthcheck health add "db" "https://db.mysite.com/status" --description "Database"

# Check them
healthcheck health check --all

# Start monitoring
healthcheck health monitor --all --interval 30
```

## Requirements

Python 3.7+