# NATTEQ ERP

Institutional ERP development repository for NATTEQ.

## Current development baseline

**V2.1.5 — استكمال الذكاء الاصطناعي المؤسسي**

This release advances the embedded Update Manager roadmap from V2.1.4 to V2.1.5. The institutional AI assistant remains local-only through Ollama on `127.0.0.1:11434` and does not automatically read ERP employee, payroll, correspondence, or document data.

### V2.1.5 changes
- Ollama local health check and installed-model discovery.
- Select or enter a local model.
- Institutional drafting modes.
- Request cancellation and timeout handling.
- Input/output limits and clearer validation.
- Audit events store operation/outcome only, not prompt/response text.
- Human review remains mandatory; AI output is an unapproved draft.

### Validation status
Static JSON/XML and release-sequence checks passed in the development workspace. Windows 10/11, Ollama runtime, WPF build, and installer acceptance remain pending.
