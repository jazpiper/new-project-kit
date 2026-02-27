# Observability (minimal baseline)

## Metrics to capture (minimum)
- Pageview (auto)
- Core conversion event (e.g., `complete_quiz`, `save_result`, `share_click`)
- Error event (client-visible failures)

## Logging rules
- Do not log raw PII
- Prefer counts + coarse categories

## Debug info to keep
- app version/commit SHA (if possible)
- timestamp, path, error type
