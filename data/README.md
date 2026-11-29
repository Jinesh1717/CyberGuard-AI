# Knowledge Base & Data Documentation

## Overview
CyberGuard AI uses exclusively **public-domain U.S. Government cybersecurity guidance** from CISA (Cybersecurity and Infrastructure Security Agency) and NIST (National Institute of Standards and Technology). No private, proprietary, or user-identifiable data is stored or indexed.

## Source Manifest (`data/sources.yaml`)
| Source ID | Title | Publisher | Retrieved On | Extracted Words | Chunks |
| :--- | :--- | :--- | :--- | ---: | ---: |
| `cisa_phishing` | Recognize and Report Phishing | CISA | 2026-11-17 | 1,072 | 5 |
| `cisa_passwords` | Use Strong Passwords | CISA | 2026-11-17 | 1,153 | 5 |
| `cisa_mfa` | Require Multifactor Authentication | CISA | 2026-11-17 | 766 | 4 |
| `cisa_updates` | Keep Your Software Up to Date | CISA | 2026-11-17 | 138 | 1 |
| `nist_800_63b` | Digital Identity Guidelines: Authentication and Lifecycle Management | NIST | 2026-11-17 | 36,833 | 150 |
| **Total** | | | | **39,962** | **165** |

## Processing Pipeline
1. **Ingestion (`src/ingest.py`)**: Fetches HTML pages from `data/sources.yaml`, strips `<script>`, `<style>`, `<nav>`, and `<footer>` tags via BeautifulSoup, and writes `data/processed/documents.jsonl`.
2. **Offline Fixture Fallback**: If network access is unavailable during ingestion, `src/ingest.py` falls back to four built-in synthetic/fixture awareness passages (`fixture_phishing`, `fixture_passwords`, `fixture_mfa`, `fixture_updates`).
3. **Chunking (`src/chunk.py`)**: Splits documents into ~280-word sliding windows (`step = int(size * 0.88)`), drops chunks shorter than 20 words, deduplicates normalized text, and writes `data/processed/chunks.jsonl`.

## Licensing & Attribution
- **CISA Secure Our World**: Publicly available U.S. government educational material ([cisa.gov](https://www.cisa.gov/secure-our-world)).
- **NIST SP 800-63B (800-63-4)**: Publicly available U.S. government technical standard ([pages.nist.gov/800-63-4/sp800-63b.html](https://pages.nist.gov/800-63-4/sp800-63b.html)).
