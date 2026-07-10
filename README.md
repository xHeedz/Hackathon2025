# Automated AI-Driven Threat Analysis Pipeline

Built for the Technologia × 42 Beirut Agentic AI & Cybersecurity Hackathon (2025).

An n8n-based SOC pipeline that ingests firewall logs, filters high-risk events, enriches source IPs with GeoIP/ISP context, and uses LLM agents (GPT/Gemini) to reason about and triage security incidents.

## Structure

- `workflows/` — n8n workflow export (`threat_analysis_pipeline.json`)
- `docs/` — write-up describing the pipeline stages
- `demo/` — demo video

## Pipeline stages

1. **Ingest & clean** — parse and normalize firewall log CSVs
2. **Security-driven filtering** — keep only Medium/High severity, high anomaly score, blocked, relevant traffic types
3. **GeoIP & context enrichment** — resolve source IPs to location/ISP via ip-api
4. **AI triage** — LLM agents analyze enriched events and produce incident summaries

See `docs/threat_analysis_pipeline_writeup.pdf` for full details.
