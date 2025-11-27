# theThinx Demo Guide

This guide shows how to run theThinx locally with Docker and test its basic functionality.

## Prerequisites

- Docker and Docker Compose installed
- Git (to clone the repository)
- curl (for testing API endpoints)
- API keys for desired providers (optional for basic testing)

## Quick Start

### 1. Clone and Setup

```bash
git clone <repository-url>
cd thethinx/repo
cp .env.example .env
```

### 2. Start Services

```bash
docker-compose up -d
```

This will start:

- theThinx API service (port 3021)
- PostgreSQL database
- Redis cache
- Ollama service (port 11434)

### 3. Wait for Services to be Ready

```bash
# Check if services are running
docker-compose ps

# Wait for health checks to pass
curl -f http://localhost:3021/health/livez
curl -f http://localhost:3021/health/readyz
```

### 4. Access the Service

- **API**: http://localhost:3021
- **API Documentation**: http://localhost:3021/docs
- **Health Dashboard**: http://localhost:3021/health/meta

## Testing the Service

### 1. Health Checks

```bash
# Basic health check
curl http://localhost:3021/health/livez

# Readiness check
curl http://localhost:3021/health/readyz

# Service metadata
curl http://localhost:3021/health/meta

# Version information
curl http://localhost:3021/health/version

# AI providers status
curl http://localhost:3021/health/providers
```

### 2. Inference API

```bash
# Basic inference
curl -X POST http://localhost:3021/api/v1/inference/ \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "What is the capital of France?",
    "model": "gpt-3.5-turbo",
    "max_tokens": 100
  }'

# Chat-style inference
curl -X POST http://localhost:3021/api/v1/inference/chat \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Hello, how are you?",
    "model": "gpt-3.5-turbo",
    "temperature": 0.7
  }'

# Get available models
curl http://localhost:3021/api/v1/inference/models

# Get routing policy
curl http://localhost:3021/api/v1/inference/routing/policy
```

### 3. Provider Management

```bash
# Get all providers
curl http://localhost:3021/api/v1/providers/

# Get specific provider status
curl http://localhost:3021/api/v1/providers/openai

# Test a provider
curl -X POST http://localhost:3021/api/v1/providers/openai/test

# Get provider models
curl http://localhost:3021/api/v1/providers/openai/models
```

## Running Smoke Tests

```bash
# Make the script executable (Linux/Mac)
chmod +x scripts/smoke.sh

# Run smoke tests
./scripts/smoke.sh
```

On Windows, you can run the smoke tests using Git Bash or WSL:

```bash
# Using Git Bash
bash scripts/smoke.sh

# Using WSL
wsl bash scripts/smoke.sh
```

## Development Mode

### Backend Development

```bash
# Install Python dependencies
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -e .[dev]

# Run backend in development mode
uvicorn app.main:app --reload --host 0.0.0.0 --port 3021
```

## Provider Configuration

### OpenAI (Optional)

Add your OpenAI API key to `.env`:

```bash
OPENAI_API_KEY=your_openai_api_key_here
OPENAI_ORG_ID=your_org_id_here  # Optional
```

### Azure OpenAI (Optional)

```bash
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_API_KEY=your_azure_api_key
AZURE_OPENAI_API_VERSION=2024-02-15-preview
```

### OpenRouter (Optional)

```bash
OPENROUTER_API_KEY=your_openrouter_api_key
```

### HuggingFace (Optional)

```bash
HUGGINGFACE_API_KEY=your_huggingface_api_key
```

### Ollama (Local - Default)

Ollama is included in the Docker Compose setup and will be available at `http://localhost:11434`.

## Troubleshooting

### Services Not Starting

```bash
# Check logs
docker-compose logs

# Check specific service logs
docker-compose logs thethinx
docker-compose logs postgres
docker-compose logs redis
docker-compose logs ollama
```

### Port Conflicts

If you have port conflicts, modify the ports in `docker-compose.yml`:

```yaml
services:
  thethinx:
    ports:
      - "3022:3021" # Change 3021 to 3022
```

### Database Issues

```bash
# Reset database
docker-compose down -v
docker-compose up -d
```

### Provider Issues

```bash
# Check provider status
curl http://localhost:3021/api/v1/providers/

# Test specific provider
curl -X POST http://localhost:3021/api/v1/providers/openai/test
```

## Expected Behavior

### Successful Startup

1. All services should start without errors
2. Health checks should return 200 status codes
3. API should be accessible at http://localhost:3021
4. API documentation should be available at http://localhost:3021/docs

### API Responses

- Health endpoints should return JSON with status information
- Inference endpoints should return placeholder responses (unless real providers are configured)
- Provider endpoints should return configuration status
- All responses should include proper CORS headers

### Provider Status

- **Ollama**: Should show as "healthy" if running
- **OpenAI**: Will show as "not_configured" unless API key is provided
- **Other providers**: Will show as "not_configured" unless configured

## Integration with Braix

To test theThinx with Braix:

1. Start both services:

   ```bash
   # Terminal 1: Start theThinx
   cd thethinx/repo
   docker-compose up -d

   # Terminal 2: Start Braix
   cd braix/repo
   docker-compose up -d
   ```

2. Test the integration:
   ```bash
   # Test Braix query (should route to theThinx)
   curl -X POST http://localhost:3100/api/v1/queries/ \
     -H "Content-Type: application/json" \
     -d '{"query": "What is the capital of France?"}'
   ```

## Next Steps

After successfully running the demo:

1. **Configure Real Providers**: Add API keys for OpenAI, Azure OpenAI, etc.
2. **Test Real Inference**: Use actual AI models instead of placeholder responses
3. **Configure Routing**: Set up intelligent routing policies
4. **Deploy to Production**: Use the provided Docker images for production deployment

## Support

If you encounter issues:

1. Check the logs: `docker-compose logs`
2. Verify all services are running: `docker-compose ps`
3. Test individual endpoints with curl
4. Check the GitHub issues for known problems
5. Create a new issue with detailed error information

## LOCAL RUN

```bash
# From repo root
cd G:/Basix-Foundations/theThinx/repo

# Start service
docker compose up -d

# Health
curl http://localhost:3021/health/livez
curl http://localhost:3021/health/readyz
```

## TESTS

```bash
# Smoke matrix
chmod +x scripts/smoke_matrix.sh 2>/dev/null || true
./scripts/smoke_matrix.sh

# E2E complete suite (Python)
python tests/e2e_complete.test.py --url http://localhost:3021 --output test-results/e2e.json

# Minimal happy-path only
python tests/e2e_smoke_min.test.py --url http://localhost:3021
```
