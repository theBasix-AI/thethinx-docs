# theThinx Observability Guide

This document describes the observability features and monitoring capabilities of theThinx.

## Overview

theThinx provides comprehensive observability through structured logging, metrics collection, health monitoring, and request tracing. This enables effective monitoring, debugging, and performance optimization.

## Logging

### Structured Logging

All logs are structured in JSON format with consistent fields:

```json
{
  "timestamp": "2024-12-19T10:30:45.123Z",
  "level": "INFO",
  "logger": "app.api.v1.inference",
  "message": "Complete request received",
  "rid": "req-12345",
  "prompt_length": 25,
  "model": "local-cpu-model",
  "provider": "local",
  "total_time_ms": 150.5
}
```

### Log Levels

- **DEBUG**: Detailed information for debugging
- **INFO**: General information about application flow
- **WARNING**: Warning messages for potential issues
- **ERROR**: Error messages for failed operations
- **CRITICAL**: Critical errors that may cause service failure

### Request ID (RID) Tracing

Every request is assigned a unique Request ID (RID) that is:

- Generated automatically if not provided
- Extracted from `X-Request-ID` header if present
- Included in all log entries for the request
- Returned in API responses for client tracking

Example:

```bash
curl -X POST http://localhost:3021/api/v1/inference/complete \
  -H "Content-Type: application/json" \
  -H "X-Request-ID: my-custom-rid-123" \
  -d '{"prompt": "Test request"}'
```

### Log Configuration

Configure logging via environment variables:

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

## Health Monitoring

### Health Endpoints

#### `/health/livez`

Basic liveness check - returns 200 if service is running.

```bash
curl http://localhost:3021/health/livez
```

Response:

```json
{
  "status": "alive",
  "timestamp": "2024-12-19T10:30:45.123Z"
}
```

#### `/health/readyz`

Readiness check - returns 200 if service is ready to accept requests.

```bash
curl http://localhost:3021/health/readyz
```

Response:

```json
{
  "status": "ready",
  "checks": {
    "database": "healthy",
    "redis": "healthy",
    "model_registry": "healthy"
  },
  "timestamp": "2024-12-19T10:30:45.123Z"
}
```

#### `/health/meta`

Detailed service metadata and status.

```bash
curl http://localhost:3021/health/meta
```

Response:

```json
{
  "version": "0.1.0",
  "build_info": {
    "git_commit": "abc123",
    "build_date": "2024-12-19T00:00:00Z"
  },
  "uptime": 3600.5,
  "environment": "development",
  "debug": true
}
```

#### `/health/providers`

Available AI providers and their status.

```bash
curl http://localhost:3021/health/providers
```

Response:

```json
{
  "providers": [
    {
      "name": "local",
      "status": "available",
      "models": ["local-cpu-model"],
      "last_check": "2024-12-19T10:30:45.123Z"
    },
    {
      "name": "openai",
      "status": "available",
      "models": ["gpt-3.5-turbo", "gpt-4"],
      "last_check": "2024-12-19T10:30:45.123Z"
    }
  ]
}
```

#### `/health/version`

Version information and build details.

```bash
curl http://localhost:3021/health/version
```

Response:

```json
{
  "version": "0.1.0",
  "build_date": "2024-12-19T00:00:00Z",
  "git_commit": "abc123",
  "python_version": "3.11.0"
}
```

## Metrics Collection

### Performance Metrics

#### Response Time Metrics

- **Total Response Time**: End-to-end request processing time
- **Model Execution Time**: Time spent in AI model inference
- **Routing Time**: Time spent selecting and routing to providers
- **Database Time**: Time spent on database operations

#### Throughput Metrics

- **Requests Per Second**: Current request rate
- **Successful Requests**: Count of successful requests
- **Failed Requests**: Count of failed requests
- **Error Rate**: Percentage of failed requests

#### Resource Metrics

- **CPU Usage**: Current CPU utilization
- **Memory Usage**: Current memory consumption
- **Database Connections**: Active database connections
- **Cache Hit Rate**: Redis cache hit percentage

### Custom Metrics

#### Model Usage Metrics

```json
{
  "model": "local-cpu-model",
  "provider": "local",
  "usage_count": 150,
  "total_tokens": 50000,
  "avg_latency_ms": 120.5,
  "success_rate": 0.98,
  "last_used": "2024-12-19T10:30:45.123Z"
}
```

#### Provider Performance Metrics

```json
{
  "provider": "openai",
  "requests": 1000,
  "successful_requests": 995,
  "failed_requests": 5,
  "avg_latency_ms": 500.0,
  "cost_total": 0.15,
  "circuit_breaker_state": "closed"
}
```

## Monitoring and Alerting

### Health Check Monitoring

Set up monitoring for health endpoints:

```bash
# Check service liveness every 30 seconds
*/30 * * * * curl -f http://localhost:3021/health/livez || alert "Service down"

# Check service readiness every 30 seconds
*/30 * * * * curl -f http://localhost:3021/health/readyz || alert "Service not ready"
```

### Performance Monitoring

Monitor key performance indicators:

```bash
# Check response time
curl -w "Response time: %{time_total}s\n" -o /dev/null -s http://localhost:3021/health/livez

# Check error rate
curl -s http://localhost:3021/health/meta | jq '.error_rate'

# Check memory usage
docker stats --no-stream thethinx-backend | grep thethinx-backend
```

### Log Monitoring

Monitor logs for errors and warnings:

```bash
# Monitor for errors
docker-compose logs -f thethinx-backend | grep ERROR

# Monitor for warnings
docker-compose logs -f thethinx-backend | grep WARNING

# Monitor request patterns
docker-compose logs -f thethinx-backend | grep "Complete request"
```

## Debugging

### Request Tracing

Use Request ID to trace requests through the system:

```bash
# Find all logs for a specific request
docker-compose logs thethinx-backend | grep "req-12345"

# Trace request flow
docker-compose logs thethinx-backend | grep -E "(req-12345|Complete request|routing|model execution)"
```

### Performance Analysis

Analyze performance bottlenecks:

```bash
# Check slow requests
docker-compose logs thethinx-backend | grep "total_time_ms" | awk -F'total_time_ms":' '{if($2 > 1000) print $0}'

# Check routing decisions
docker-compose logs thethinx-backend | grep "Request routed"

# Check model performance
docker-compose logs thethinx-backend | grep "Model execution"
```

### Error Investigation

Investigate errors and failures:

```bash
# Check error logs
docker-compose logs thethinx-backend | grep ERROR

# Check failed requests
docker-compose logs thethinx-backend | grep "success.*false"

# Check circuit breaker state
docker-compose logs thethinx-backend | grep "circuit_breaker"
```

## Integration with Monitoring Tools

### Prometheus Integration

Expose metrics for Prometheus scraping:

```yaml
# prometheus.yml
scrape_configs:
  - job_name: "thethinx"
    static_configs:
      - targets: ["localhost:3021"]
    metrics_path: "/metrics"
    scrape_interval: 15s
```

### Grafana Dashboards

Create dashboards for:

- Service health and status
- Request rates and response times
- Error rates and types
- Model usage and performance
- Provider availability and costs

### ELK Stack Integration

Send logs to Elasticsearch:

```yaml
# logstash.conf
input {
docker {
type => "thethinx"
}
}

filter {
if [type] == "thethinx" {
json {
source => "message"
}
}
}

output {
elasticsearch {
hosts => ["elasticsearch:9200"]
index => "thethinx-logs-%{+YYYY.MM.dd}"
}
}
```

## Best Practices

### Logging Best Practices

1. **Use structured logging**: Always log in JSON format
2. **Include Request ID**: Add RID to all log entries
3. **Log at appropriate levels**: Use DEBUG for detailed info, ERROR for failures
4. **Include context**: Add relevant context to log messages
5. **Avoid sensitive data**: Never log API keys or personal information

### Monitoring Best Practices

1. **Set up health checks**: Monitor all health endpoints
2. **Track key metrics**: Monitor response times, error rates, throughput
3. **Set up alerts**: Alert on service down, high error rates, slow responses
4. **Monitor resources**: Track CPU, memory, and database usage
5. **Regular reviews**: Review logs and metrics regularly

### Performance Optimization

1. **Monitor response times**: Track and optimize slow endpoints
2. **Cache frequently used data**: Use Redis for caching
3. **Optimize database queries**: Monitor and optimize database performance
4. **Load testing**: Regular load testing to identify bottlenecks
5. **Capacity planning**: Monitor resource usage for capacity planning

## Troubleshooting

### Common Issues

#### Service Not Starting

```bash
# Check logs
docker-compose logs thethinx-backend

# Check port availability
lsof -i :3021

# Check environment variables
docker-compose config
```

#### High Response Times

```bash
# Check model performance
docker-compose logs thethinx-backend | grep "model_ms"

# Check routing performance
docker-compose logs thethinx-backend | grep "routing_ms"

# Check database performance
docker-compose logs thethinx-backend | grep "database"
```

#### High Error Rates

```bash
# Check error logs
docker-compose logs thethinx-backend | grep ERROR

# Check circuit breaker state
curl http://localhost:3021/health/providers

# Check provider availability
curl http://localhost:3021/health/readyz
```

### Performance Tuning

#### Database Optimization

```bash
# Check database connections
docker-compose logs postgres | grep "connection"

# Monitor query performance
docker-compose logs postgres | grep "slow query"
```

#### Cache Optimization

```bash
# Check cache hit rate
docker-compose logs redis | grep "hit"

# Monitor cache memory usage
docker stats redis
```

#### Model Performance

```bash
# Check model execution times
docker-compose logs thethinx-backend | grep "Model execution"

# Monitor model usage
curl http://localhost:3021/api/v1/inference/models
```
