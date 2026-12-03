# Logging and Observability

> **Applies to:** all repositories that run as a service

What every log line contains, which level it uses, and the minimum signals every service exposes,
so a request can be followed end-to-end and a failure can be found without reproducing it.

## Rules

### Logging
- **MUST** use structured logging (JSON or key-value), never plain string concatenation, so logs
  are queryable in aggregation tools.
- **MUST** include these standard fields on every log line: `timestamp`, `level`, `service`,
  `trace_id` (or `request_id`), `message`.
- **MUST** use log levels as follows:
  - `ERROR`: something failed and needs human attention.
  - `WARN`: something unexpected happened but the system recovered.
  - `INFO`: significant state changes (request received, job completed).
  - `DEBUG`: verbose detail, off by default in production.
- **MUST NOT** log secrets, tokens, passwords, or full PII payloads. Redact or hash sensitive fields
  before logging.

### Observability
- **MUST** expose health/readiness endpoints in every service.
- **MUST** instrument every external call (DB, downstream service, third-party API) with latency and
  error-rate metrics.
- **MUST** propagate a trace ID across service boundaries so a single request can be followed
  end-to-end.
- Alerts **SHOULD** be actionable: if an alert fires and the response is "nothing to do", the
  threshold or the alert itself needs fixing (see
  [../operations/monitoring-and-alerting.md](../operations/monitoring-and-alerting.md)).

## Examples
```text
✅ {"timestamp": "…", "level": "INFO", "service": "orders", "trace_id": "…", "message": "job completed"}
❌ log("user " + email + " logged in with token " + token)   # concatenated, leaks PII and a secret
```

## How it's checked
Review.

## Exceptions
Record an ADR in the deviating repository ([../documentation/adr.md](../documentation/adr.md)).

## Related
- [error-handling.md](error-handling.md)
- [configuration.md](configuration.md): config is logged by name, never by value
- [../security/baseline.md](../security/baseline.md)
- [../operations/monitoring-and-alerting.md](../operations/monitoring-and-alerting.md)
