# theThinx Configuration Guide

This document describes the configuration options and settings for theThinx.

## Overview

theThinx uses a hierarchical configuration system with environment variables, YAML files, and runtime settings. Configuration is loaded in the following order:

1. Default values
2. Environment variables
3. Configuration files
4. Runtime overrides

## Environment Variables

### Application Settings

```bash
# Application name and version
APP_NAME=theThinx
APP_VERSION=0.1.0

# Environment (development, staging, production)
ENVIRONMENT=development

# Debug mode
DEBUG=true

# Service port
THETHINX_PORT=3021
```

### Logging Configuration

```bash
# Log level (DEBUG, INFO, WARNING, ERROR, CRITICAL)
LOG_LEVEL=INFO

# Log format (json, text)
LOG_FORMAT=json

# Enable request ID middleware
ENABLE_REQUEST_ID=true

# Enable performance logging
ENABLE_PERFORMANCE_LOGS=true
```

### Database Configuration

```bash
# PostgreSQL database
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/thethinx
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=thethinx
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres

# Redis cache
REDIS_URL=redis://localhost:6379/0
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_DB=0
```

### AI Provider Configuration

```bash
# OpenAI
OPENAI_API_KEY=your_openai_api_key
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_TIMEOUT=60

# Azure OpenAI
AZURE_OPENAI_API_KEY=your_azure_api_key
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com
AZURE_OPENAI_API_VERSION=2024-02-15-preview

# Anthropic
ANTHROPIC_API_KEY=your_anthropic_api_key
ANTHROPIC_BASE_URL=https://api.anthropic.com

# OpenRouter
OPENROUTER_API_KEY=your_openrouter_api_key
OPENROUTER_BASE_URL=https://openrouter.ai/api/v1

# Ollama (local)
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_TIMEOUT=120
```

### Routing Configuration

```bash
# Default routing policies
DEFAULT_COST_POLICY=minimize
DEFAULT_LATENCY_POLICY=minimize
DEFAULT_QUALITY_POLICY=maximize

# Circuit breaker settings
CIRCUIT_BREAKER_THRESHOLD=5
CIRCUIT_BREAKER_TIMEOUT=60

# Request timeout
REQUEST_TIMEOUT=30

# Retry settings
MAX_RETRY_ATTEMPTS=3
RETRY_DELAY=1.0
```

### Security Configuration

```bash
# CORS settings
CORS_ORIGINS=["http://localhost:3000", "http://localhost:3100"]
CORS_ALLOW_CREDENTIALS=true

# API key validation
ENABLE_API_KEY_VALIDATION=false
API_KEY_HEADER=X-API-Key

# Rate limiting
RATE_LIMIT_REQUESTS=100
RATE_LIMIT_WINDOW=60
```

## Configuration Files

### Model Configuration (`configs/models.yaml`)

The model configuration file defines available AI models, their capabilities, and routing policies.

```yaml
# Model definitions
models:
  local-cpu-model:
    name: "Local CPU Model"
    provider: "local"
    type: "text-generation"
    context_length: 2048
    cost_per_token: 0.0
    latency_ms: 100
    capabilities: ["text", "reasoning"]
    status: "available"
    description: "Simple rule-based local model for MVP testing"

# Provider configurations
providers:
  local:
    type: "local"
    base_url: "http://localhost:8000"
    timeout: 30
    retry_attempts: 3
    circuit_breaker_threshold: 5
    circuit_breaker_timeout: 60

# Routing policies
routing:
  default_policy: "cost_optimized"
  policies:
    cost_optimized:
      priority: ["cost", "latency", "quality"]
      max_cost_per_request: 0.01
      max_latency_ms: 5000
```

### Docker Configuration

#### Dockerfile

```dockerfile
FROM python:3.11-slim-bullseye

# Set environment variables
ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1
ENV THETHINX_PORT=3021

# Install system dependencies
RUN apt-get update && apt-get install -y \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Set working directory
WORKDIR /app

# Copy requirements and install dependencies
COPY pyproject.toml ./
RUN pip install --no-cache-dir -e .

# Copy application code
COPY . .

# Create non-root user
RUN useradd --create-home --shell /bin/bash thethinx
USER thethinx

# Expose port
EXPOSE 3021

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:3021/health/livez || exit 1

# Run application
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "3021"]
```

#### docker-compose.yml

```yaml
version: "3.8"

services:
  thethinx-backend:
    build: .
    ports:
      - "3021:3021"
    environment:
      - THETHINX_PORT=3021
      - ENVIRONMENT=development
      - DEBUG=true
      - LOG_LEVEL=INFO
      - DATABASE_URL=postgresql://postgres:postgres@postgres:5432/thethinx
      - REDIS_URL=redis://redis:6379/0
    depends_on:
      - postgres
      - redis
    volumes:
      - ./configs:/app/configs
      - ./logs:/app/logs
    restart: unless-stopped

  postgres:
    image: postgres:15
    environment:
      - POSTGRES_DB=thethinx
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    restart: unless-stopped

  redis:
    image: redis:7
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    restart: unless-stopped

volumes:
  postgres_data:
  redis_data:
```

## Runtime Configuration

### Configuration Loading

The application loads configuration in the following order:

1. **Default values** - Hardcoded defaults in `app/config.py`
2. **Environment variables** - From system environment
3. **Configuration files** - From `configs/` directory
4. **Runtime overrides** - Via API endpoints

### Configuration API

#### Get Configuration

```bash
# Get current configuration
curl http://localhost:3021/api/v1/config

# Get specific configuration section
curl http://localhost:3021/api/v1/config/routing
```

#### Update Configuration

```bash
# Update routing policy
curl -X POST http://localhost:3021/api/v1/config/routing \
  -H "Content-Type: application/json" \
  -d '{
    "cost_policy": "minimize",
    "latency_policy": "minimize"
  }'
```

## Configuration Validation

### Schema Validation

All configuration values are validated against Pydantic schemas:

```python
class Settings(BaseSettings):
    app_name: str = "theThinx"
    app_version: str = "0.1.0"
    environment: str = "development"
    debug: bool = False
    thethinx_port: int = 3021

    # Validation
    @validator('environment')
    def validate_environment(cls, v):
        if v not in ['development', 'staging', 'production']:
            raise ValueError('Environment must be development, staging, or production')
        return v

    @validator('thethinx_port')
    def validate_port(cls, v):
        if not 1 <= v <= 65535:
            raise ValueError('Port must be between 1 and 65535')
        return v
```

### Configuration Testing

Test configuration loading:

```bash
# Test configuration loading
python -c "from app.config import settings; print(settings.dict())"

# Test configuration validation
python -c "from app.config import settings; print('Configuration valid')"
```

## Environment-Specific Configuration

### Development Environment

```bash
# .env.development
ENVIRONMENT=development
DEBUG=true
LOG_LEVEL=DEBUG
THETHINX_PORT=3021
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/thethinx_dev
REDIS_URL=redis://localhost:6379/0
```

### Staging Environment

```bash
# .env.staging
ENVIRONMENT=staging
DEBUG=false
LOG_LEVEL=INFO
THETHINX_PORT=3021
DATABASE_URL=postgresql://postgres:postgres@postgres:5432/thethinx_staging
REDIS_URL=redis://redis:6379/0
```

### Production Environment

```bash
# .env.production
ENVIRONMENT=production
DEBUG=false
LOG_LEVEL=WARNING
THETHINX_PORT=3021
DATABASE_URL=postgresql://postgres:postgres@postgres:5432/thethinx_prod
REDIS_URL=redis://redis:6379/0
```

## Configuration Management

### Configuration Backup

```bash
# Backup configuration
cp configs/models.yaml configs/models.yaml.backup
cp .env .env.backup

# Restore configuration
cp configs/models.yaml.backup configs/models.yaml
cp .env.backup .env
```

### Configuration Versioning

```bash
# Track configuration changes
git add configs/models.yaml .env.example
git commit -m "Update model configuration"

# Tag configuration versions
git tag -a v0.1.0-config -m "Configuration for v0.1.0"
```

### Configuration Validation

```bash
# Validate configuration files
python -m app.config validate

# Validate model configuration
python -m app.config validate-models

# Validate environment variables
python -m app.config validate-env
```

## Best Practices

### Configuration Security

1. **Never commit secrets**: Use `.env` files for secrets, not configuration files
2. **Use environment variables**: Override sensitive settings via environment
3. **Validate input**: Always validate configuration values
4. **Use secure defaults**: Set secure defaults for all settings
5. **Rotate secrets**: Regularly rotate API keys and passwords

### Configuration Organization

1. **Group related settings**: Group related configuration options together
2. **Use descriptive names**: Use clear, descriptive names for configuration options
3. **Document defaults**: Document default values and their purpose
4. **Version control**: Track configuration changes in version control
5. **Environment separation**: Use separate configurations for different environments

### Configuration Testing

1. **Test all environments**: Test configuration in all environments
2. **Validate schemas**: Use schema validation for configuration
3. **Test edge cases**: Test configuration with edge case values
4. **Monitor changes**: Monitor configuration changes in production
5. **Rollback capability**: Ensure configuration can be rolled back

## Troubleshooting

### Configuration Issues

#### Invalid Configuration

```bash
# Check configuration validation
python -c "from app.config import settings; print('OK')"

# Check specific configuration
python -c "from app.config import settings; print(settings.database_url)"
```

#### Missing Environment Variables

```bash
# Check environment variables
env | grep THETHINX

# Check .env file
cat .env | grep THETHINX
```

#### Configuration Not Loading

```bash
# Check configuration file paths
ls -la configs/

# Check file permissions
ls -la .env

# Check configuration loading
python -c "from app.config import settings; print(settings.dict())"
```

### Performance Issues

#### Slow Configuration Loading

```bash
# Check configuration file size
ls -la configs/models.yaml

# Check configuration complexity
python -c "import yaml; print(len(yaml.safe_load(open('configs/models.yaml'))))"
```

#### Memory Usage

```bash
# Check memory usage
docker stats thethinx-backend

# Check configuration memory usage
python -c "from app.config import settings; import sys; print(sys.getsizeof(settings))"
```
