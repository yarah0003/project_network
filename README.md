# Covert Exfiltration Channels — Network Security Project 1

Red Team simulation of three covert data exfiltration channels — **DNS**, **ICMP**, **HTTPS** — using synthetic data only, run in an isolated lab environment.

This repo contains:
- The three channel senders/receivers (Parts 1–3)
- A synthetic data generator (Part 4)
- A payload encoding layer (Part 5, revision 2)
- Traffic analysis, PCAP captures and measurement reports (Part 6)
- Integration tests and detection rules (Part 7)
- Blue-team Zeek rules and MITRE ATT&CK mapping

---

## Project structure

```
.
├── dns_channel/              # Part 1 — DNS exfiltration channel
├── icmp_channel/             # Part 2 — ICMP exfiltration channel
├── https_channel/            # Part 3 — HTTPS exfiltration channel
├── generate_synthetic_data.py # Part 4 — synthetic data generator
├── encoder.py                # Part 5 — payload encoding (rev 2)
├── test_dns.py
├── test_icmp.py
├── test_https.py
├── tests/test_encoder.py     # pytest suite for Part 5
├── integration_test.py       # Part 7 — cross-channel integration test
├── fixtures/                 # Fixed test inputs (small / medium / large)
├── data/                     # Synthetic dataset directory
├── traffic-analysis/         # Part 6 — analysis scripts, reports, charts
├── blue-team/                # Zeek detection rules + ATT&CK layer
├── config.py                 # Shared configuration
├── encoding_spec.md          # Payload encoding specification (rev 2)
├── overhead_report.md        # Encoding overhead report (measured)
├── REV2_CHANGES.md           # Summary of Revision 2 changes
└── requirements.txt
```


---

## Team roles

| # | Member | Responsibility |
|---|---|---|
| 1 | Mariam Essam | DNS Channel |
| 2 | Abdelrahman | ICMP Channel |
| 3 | Omar | HTTPS Channel |
| 4 | Mariam Abdelrahman | Synthetic Data Generator |
| 5 | Yara Hesham | Payload Encoding |
| 6 | Rawan Mohsen | Traffic Analysis & Documentation |
| 7 | Mariam Khaled | Integration & Detection Testing |

---

## What each part does

### Part 1 — DNS channel (`dns_channel/`)
Encodes data into DNS query names (Base32 labels), rotates domains, and simulates DNS exfiltration in the lab.

### Part 2 — ICMP channel (`icmp_channel/`)
Encodes data into ICMP echo payloads. Uses zlib compression, HMAC integrity, and optional Fernet encryption.

### Part 3 — HTTPS channel (`https_channel/`)
Sends encoded data as JSON POST bodies over TLS to a local server.

### Part 4 — Synthetic data generator (`generate_synthetic_data.py`)
Generates 100% fake records using Faker. Supports three formats (JSON, CSV, TXT) and three sizes (small 20, medium 100, large 500 records). Every record carries the marker `SYNTHETIC-TEST-DATA-ONLY`.

### Part 5 — Payload encoding (`encoder.py`, `encoding_spec.md`, `overhead_report.md`)
Revision 2:
- **Variable chunk sizes**: DNS 20–30 B, ICMP 300–600 B, HTTPS 800–1200 B.
- **Random session ID** (`secrets.token_hex(2)`).
- **DNS domain rotation per chunk** (5 domains) + random filler label.
- **zlib compression (level 9)** before chunking for ICMP/HTTPS (53–85% reduction).
- **Fernet encryption** (optional, key-based) + **HMAC-SHA256** keyed integrity.
- **Per-chunk 4-byte random nonce** to remove the Fernet wire prefix.
- **Retransmission support**: decoders return `(bytes, missing_seqs)`.

### Part 6 — Traffic analysis (`traffic-analysis/`)
PCAP analysis scripts for DNS, ICMP, HTTPS, channel comparison, and detection signals. Includes `ANALYSIS.md`, `DETECTION_FINDINGS.md`, `red_vs_blue_result.json`, and charts.

### Part 7 — Integration & detection testing (`integration_test.py`, `tests/test_encoder.py`)
Runs the same shared dataset through all three channels and verifies round-trip losslessness. Pytest suite covers DNS/ICMP/HTTPS round-trip, order independence, tamper detection, and missing-chunk detection.

---

## Installation

```bash
python -m pip install -r requirements.txt
