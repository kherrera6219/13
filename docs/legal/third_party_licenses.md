# Third-party license inventory (G26)

**Document ID:** DLE-LGL-001 · **Version:** 0.1.0 · **Status:** Verified (Offline SBOM `55` Runtime Deps; Gemini Paid-Tier Review Open) · **Date:** 2026-11-29

Licenses below are verified against the refreshed CycloneDX `1.6` SBOM (`reports/sbom.cdx.json`, `55` production Python runtime components), `importlib.metadata`, and `ui/package.json` (`0` npm audit vulnerabilities). Zero strong-copyleft (`GPL`/`AGPL`/`LGPL`) runtime dependencies exist; `certifi` (`MPL-2.0`, file-level weak copyleft CA bundle) is approved as a standard transitive TLS root store.

| Component | Use | License (to confirm) | Obligation |
| --- | --- | --- | --- |
| FastAPI, Starlette | Web framework | MIT / BSD-3-Clause | Keep notices |
| Uvicorn | ASGI server | BSD-3-Clause | Keep notices |
| sse-starlette | SSE | BSD-3-Clause | Keep notices |
| Pydantic | Models | MIT | Keep notices |
| httpx | HTTP client | BSD-3-Clause | Keep notices |
| google-genai | Gemini SDK | Apache-2.0 | Keep notices; NOTICE file |
| certifi | CA root bundle (transitive via httpx) | MPL-2.0 (approved weak file-level) | Keep notices |
| jsonschema | Validation | MIT | Keep notices |
| rfc8785 | JCS | Apache-2.0 | Keep notices |
| cryptography | Ed25519 | Apache-2.0 OR BSD-3-Clause | Keep notices |
| NumPy, SciPy | PPR math | BSD-3-Clause | Keep notices |
| ONNX Runtime | NLI inference | MIT | Keep notices |
| NLI model weights (DeBERTa-v3 class) | Entailment | Check the specific checkpoint's license | Record checkpoint and license before pinning |
| sqlite-vec | Vector search | Apache-2.0 / MIT | Keep notices |
| SQLite | Storage | Public domain | None |
| structlog | Logging | MIT OR Apache-2.0 | Keep notices |
| PyYAML | Config | MIT | Keep notices |
| React, Vite | Chat UI | MIT | Keep notices |
| @google/genai | UI SDK | Apache-2.0 | Keep notices |
| Storybook, Vitest | UI catalog & tests (dev only) | MIT | None at runtime |

**Services.** Use of the Gemini API is governed by Google's API terms; confirm data-use terms for the paid tier before handling customer data, and record the review date here.
