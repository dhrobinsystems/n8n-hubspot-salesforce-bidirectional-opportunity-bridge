# Changelog

All notable changes to `n8n-hubspot-salesforce-bidirectional-opportunity-bridge` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.0.0] - 2026-11-28

### Added
- **Bidirectional Opportunity Bridge Workflow (`workflow.json`):** Added `POST /webhook/hs-sf-opp-bridge` ingress with constant-time shared secret authentication (`crypto.timingSafeEqual`) and HMAC-SHA256 loop-prevention token verification.
- **Stage-Mapping Validation & Field-Ownership Precedence:** Implemented bidirectional HubSpot-to-Salesforce stage mapping, strict stage validation gate (`STRICT_STAGE_VALIDATION`), timestamp comparison, and field-ownership conflict detection.
- **Sandbox Dry-Run & Target CRM Upsert Routing:** Added `SANDBOX_MODE=true` default dry-run mode alongside live HubSpot deal batch upsert and Salesforce opportunity upsert nodes with fault-tolerant error handling (`continueOnFail: true`).
- **RevOps Conflict & Error Alerting:** Added optional zero-PII Slack notifications (`ENABLE_SLACK_ALERTS`) for CRM write errors and ownership conflicts.
- **Repository Documentation & Examples:** Added `README.md`, `DISCLAIMER.md`, `LICENSE`, `.env.example`, `.gitignore`, and `examples/sample-output.md`.