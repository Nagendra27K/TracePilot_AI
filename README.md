# TracePilot AI

Production-style payment reliability triage built for a Software Engineer internship portfolio.

## Why this project
TracePilot accepts synthetic payment telemetry, validates the request, detects reliability and security signals, calculates a deterministic 0–100 risk score, and returns an actionable incident report. It demonstrates production software, systems thinking, testing, API design, code review readiness, and clear engineering communication.

## Architecture
Browser UI → Spring Boot REST API → Validation → Risk Engine → Structured Incident Report

The deterministic risk engine is intentionally reliable and testable. An LLM enhancement layer can be added later behind an interface without making core incident classification dependent on an external model.

## Features
- Java 17 + Spring Boot production API
- Input validation and safe structured errors
- Payment failure, latency, rate-limit, and secret-exposure signals
- RAG-style incident status and weighted risk score
- Unit tests for critical and healthy paths
- GitHub Actions CI
- Zero secrets required for local use
- Small JavaScript dashboard

## Run
Requirements: Java 17 and Maven.

```bash
mvn spring-boot:run
```

Open `http://localhost:8080`.

## Test
```bash
mvn test
```

## API example
```bash
curl -X POST http://localhost:8080/api/v1/triage \
  -H "Content-Type: application/json" \
  -d '{"eventId":"evt_1","merchantId":"m_1","status":"failed","amountCents":4999,"currency":"INR","errorCode":"rate_limit","message":"gateway timeout","latencyMs":2600}'
```

## Engineering decisions
- Core decisions are deterministic so tests are stable and external AI outages cannot break incident classification.
- Records make request/response contracts concise and immutable.
- The risk engine is isolated from transport code so it can be tested and upgraded independently.
- CI runs tests before packaging, supporting high-quality pull requests with minimal defects.

## Suggested next pull requests
1. Add an `IncidentExplainer` interface with optional Gemini integration and timeout/fallback.
2. Add idempotency-key support and duplicate-event tests.
3. Add PostgreSQL persistence and incident history.
4. Add load tests and OpenTelemetry metrics.

## Safety
Use only synthetic or redacted telemetry. Never send payment credentials, API keys, or personal data.

## License
MIT
