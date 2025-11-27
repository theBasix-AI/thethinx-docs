# theThinx Policy Engine

This document describes the policy engine that intelligently selects AI providers based on availability, cost, latency, and quality requirements.

## Overview

theThinx uses a sophisticated policy engine to automatically choose the best AI provider for each request. The engine considers:

- **Hardware availability** (CPU/GPU)
- **API key presence** (OpenAI, Azure, OpenRouter, etc.)
- **Cost budgets** and **latency requirements**
- **Quality requirements** and **user preferences**
- **Provider capabilities** and **current status**

## Compute Routes

The policy engine determines the compute route based on available resources:

### CPU Only (`cpu_only`)

- **When**: No GPU detected, no cloud API keys available
- **Providers**: Local CPU models, Ollama
- **Use case**: Development, testing, cost-sensitive deployments

### GPU Available (`gpu_available`)

- **When**: GPU detected, no cloud API keys available
- **Providers**: Local GPU models, local CPU models, Ollama
- **Use case**: High-performance local inference

### Cloud Only (`cloud_only`)

- **When**: No GPU detected, cloud API keys available
- **Providers**: OpenAI, Azure OpenAI, OpenRouter, HuggingFace
- **Use case**: Cloud-first deployments without local compute

### Hybrid (`hybrid`)

- **When**: GPU detected AND cloud API keys available
- **Providers**: All available providers
- **Use case**: Production deployments with maximum flexibility

## Provider Selection Logic

### 1. Availability Filtering

First, the engine filters providers based on availability:

- **Hardware detection**: GPU availability via `nvidia-smi` or CUDA
- **API key validation**: Check for valid API keys
- **Service health**: Verify provider services are running

### 2. Constraint Application

Apply user-specified constraints:

- **Cost budget**: Filter providers by cost per token
- **Latency budget**: Filter providers by expected latency
- **Quality requirements**: Prefer high-quality providers for complex tasks

### 3. Preference Handling

Respect user preferences:

- **Prefer local**: Prioritize CPU/GPU/Ollama providers
- **Prefer cloud**: Prioritize cloud-based providers
- **Model preference**: Use specific model if available

### 4. Policy Application

Apply selection policies in order:

1. **Quality first**: For high-quality requirements, prefer cloud providers
2. **GPU preference**: Prefer GPU over CPU for local providers
3. **Cost optimization**: Select cheapest available provider
4. **Fallback**: Use CPU as final fallback

## Provider Types

### Local Providers

#### CPU Provider

- **Name**: `local-cpu-model`
- **Type**: `cpu`
- **Cost**: $0.00 per token
- **Latency**: ~100ms
- **Context**: 2048 tokens
- **Capabilities**: Text generation, reasoning

#### GPU Provider

- **Name**: `local-gpu-model`
- **Type**: `gpu`
- **Cost**: $0.00 per token
- **Latency**: ~50ms
- **Context**: 4096 tokens
- **Capabilities**: Text generation, reasoning, code generation
- **Requirements**: NVIDIA GPU with CUDA support

#### Ollama Provider

- **Name**: `ollama-model`
- **Type**: `ollama`
- **Cost**: $0.00 per token
- **Latency**: ~200ms
- **Context**: 4096 tokens
- **Capabilities**: Text generation, reasoning
- **Requirements**: Ollama service running

### Cloud Providers

#### OpenAI Provider

- **Name**: `gpt-3.5-turbo`
- **Type**: `openai`
- **Cost**: $0.000002 per token
- **Latency**: ~500ms
- **Context**: 4096 tokens
- **Capabilities**: Text generation, code generation, reasoning
- **Requirements**: `OPENAI_API_KEY` environment variable

#### Azure OpenAI Provider

- **Name**: `azure-gpt-35-turbo`
- **Type**: `azure_openai`
- **Cost**: $0.000002 per token
- **Latency**: ~600ms
- **Context**: 4096 tokens
- **Capabilities**: Text generation, code generation, reasoning
- **Requirements**: `AZURE_OPENAI_API_KEY` and `AZURE_OPENAI_ENDPOINT`

#### OpenRouter Provider

- **Name**: `openrouter-model`
- **Type**: `openrouter`
- **Cost**: $0.000001 per token
- **Latency**: ~400ms
- **Context**: 4096 tokens
- **Capabilities**: Text generation, code generation, reasoning
- **Requirements**: `OPENROUTER_API_KEY` environment variable

#### HuggingFace Provider

- **Name**: `huggingface-model`
- **Type**: `huggingface`
- **Cost**: $0.00 per token
- **Latency**: ~300ms
- **Context**: 2048 tokens
- **Capabilities**: Text generation, reasoning
- **Requirements**: `HUGGINGFACE_API_KEY` environment variable

## Configuration

### Environment Variables

```bash
# GPU Detection
GPU_AVAILABLE=true  # Force GPU availability

# OpenAI
OPENAI_API_KEY=sk-...
OPENAI_ORG_ID=org-...

# Azure OpenAI
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_API_KEY=your-api-key
AZURE_OPENAI_API_VERSION=2024-02-15-preview

# OpenRouter
OPENROUTER_API_KEY=sk-or-...

# HuggingFace
HUGGINGFACE_API_KEY=hf_...

# Ollama
OLLAMA_BASE_URL=http://ollama:11434
OLLAMA_MODEL=llama2
```

### Policy Configuration

```python
# Default policies
policies = {
    "cost": "minimize",
    "latency": "minimize",
    "quality": "maximize",
    "availability": "maximize"
}
```

## API Usage

### Check Provider Status

```bash
# Get all provider information
curl -X GET http://localhost:3021/api/v1/health/providers

# Response
{
  "compute_route": "hybrid",
  "gpu_available": true,
  "api_keys": {
    "openai": true,
    "azure_openai": false,
    "openrouter": false,
    "huggingface": false
  },
  "providers": {
    "cpu": {
      "name": "local-cpu-model",
      "type": "cpu",
      "available": true,
      "cost_per_token": 0.0,
      "latency_ms": 100.0,
      "context_length": 2048,
      "capabilities": ["text", "reasoning"]
    },
    "gpu": {
      "name": "local-gpu-model",
      "type": "gpu",
      "available": true,
      "cost_per_token": 0.0,
      "latency_ms": 50.0,
      "context_length": 4096,
      "capabilities": ["text", "reasoning", "code"]
    },
    "openai": {
      "name": "gpt-3.5-turbo",
      "type": "openai",
      "available": true,
      "cost_per_token": 0.000002,
      "latency_ms": 500.0,
      "context_length": 4096,
      "capabilities": ["text", "code", "reasoning"]
    }
  }
}
```

### Get Compute Route

```bash
# Get compute route information
curl -X GET http://localhost:3021/api/v1/health/meta

# Response
{
  "name": "theThinx",
  "version": "0.1.0",
  "environment": "development",
  "debug": false,
  "timestamp": 1703001234.567,
  "compute_route": "hybrid",
  "gpu_available": true,
  "available_providers": 3,
  "total_providers": 6
}
```

### Request Routing

```python
# Example request context
context = {
    "request_id": "req-123",
    "user_id": "user-456",
    "cost_budget": 0.01,  # $0.01 max cost
    "latency_budget": 1000,  # 1000ms max latency
    "quality_requirement": "high",
    "prefer_local": False,
    "prefer_cloud": True,
    "model_preference": "gpt-3.5-turbo"
}

# Route request
provider = routing_engine.route_request("gpt-3.5-turbo", context)
```

## Examples

### Example 1: CPU-Only Deployment

**Environment**: No GPU, no API keys
**Compute Route**: `cpu_only`
**Available Providers**: CPU, Ollama
**Selection**: CPU (cheapest, fastest local option)

```bash
curl -X GET http://localhost:3021/api/v1/health/meta
# Response: "compute_route": "cpu_only"
```

### Example 2: GPU-Available Deployment

**Environment**: GPU detected, no API keys
**Compute Route**: `gpu_available`
**Available Providers**: GPU, CPU, Ollama
**Selection**: GPU (fastest local option)

```bash
curl -X GET http://localhost:3021/api/v1/health/meta
# Response: "compute_route": "gpu_available"
```

### Example 3: Cloud-Only Deployment

**Environment**: No GPU, OpenAI API key available
**Compute Route**: `cloud_only`
**Available Providers**: OpenAI, HuggingFace (if key available)
**Selection**: OpenAI (high quality, cloud-based)

```bash
curl -X GET http://localhost:3021/api/v1/health/meta
# Response: "compute_route": "cloud_only"
```

### Example 4: Hybrid Deployment

**Environment**: GPU detected, OpenAI API key available
**Compute Route**: `hybrid`
**Available Providers**: All providers
**Selection**: Depends on context and requirements

```bash
curl -X GET http://localhost:3021/api/v1/health/meta
# Response: "compute_route": "hybrid"
```

## Troubleshooting

### Common Issues

#### 1. No Providers Available

**Error**: "No providers available"
**Cause**: No hardware detected, no API keys configured
**Solution**:

- Ensure at least one provider is available
- Check API key configuration
- Verify hardware detection

#### 2. GPU Not Detected

**Issue**: GPU available but not detected
**Solutions**:

- Install NVIDIA drivers and CUDA
- Set `GPU_AVAILABLE=true` environment variable
- Check `nvidia-smi` command availability

#### 3. API Key Issues

**Issue**: API keys configured but providers unavailable
**Solutions**:

- Verify API key validity
- Check network connectivity
- Verify service endpoints

#### 4. Provider Selection Issues

**Issue**: Wrong provider selected
**Solutions**:

- Check request context parameters
- Verify provider availability
- Review selection policies

### Debug Mode

Enable debug logging to see detailed provider selection:

```python
import logging
logging.getLogger("app.core.policy").setLevel(logging.DEBUG)
```

### Health Checks

Monitor provider health:

```bash
# Check all providers
curl -X GET http://localhost:3021/api/v1/health/providers

# Check specific provider
curl -X GET http://localhost:3021/api/v1/health/providers | jq '.providers.cpu'
```

## Performance Considerations

### Latency Optimization

- **GPU**: Fastest for local inference (~50ms)
- **CPU**: Good for development (~100ms)
- **Cloud**: Higher latency due to network (~400-600ms)

### Cost Optimization

- **Local providers**: $0.00 per token
- **Cloud providers**: $0.000001-0.00003 per token
- **Policy engine**: Automatically selects cheapest available

### Resource Management

- **GPU memory**: Monitor VRAM usage
- **API quotas**: Respect rate limits
- **Circuit breakers**: Prevent cascade failures

## Security Considerations

### API Key Management

- Store keys securely (environment variables)
- Rotate keys regularly
- Monitor key usage

### Local Security

- Secure local model storage
- Control access to GPU resources
- Audit local inference logs

### Network Security

- Use HTTPS for cloud providers
- Implement request signing
- Monitor network traffic

## Monitoring

### Metrics to Track

- **Provider availability**: Uptime and health
- **Selection accuracy**: Correct provider chosen
- **Performance**: Latency and throughput
- **Cost**: Token usage and costs
- **Errors**: Selection failures and fallbacks

### Alerts

- **Provider down**: Immediate notification
- **High latency**: Threshold-based alerts
- **Cost overrun**: Budget exceeded
- **Selection failures**: Policy engine errors

---

For more information, see:

- [API Reference](api-reference.md)
- [Configuration Guide](configuration.md)
- [Troubleshooting Guide](troubleshooting.md)
