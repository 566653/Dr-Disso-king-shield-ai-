# Dr Disso King Shield AI

**Offline defensive security analysis project** — Windows event triage, endpoint posture checks and explainable alerts.

This repository provides a practical starter implementation for authorized defenders. The source is based on the locally maintained KING-SHIELD-AI project and is published here as a separate repository copy so that this project name has a real, testable codebase rather than an empty placeholder.

## What is included

1. **Event analysis:** parses normalized JSONL Windows Security events and identifies selected security-relevant event IDs.
2. **Explainable anomaly heuristic:** compares failed-logon source patterns within an input batch using a robust statistical method.
3. **Endpoint posture audit:** produces a local, read-only report of selected Windows security settings.
4. **Local event export:** optional PowerShell helper for authorized, read-only Security log export.
5. **Desktop review:** a Tkinter interface for supported local event data.
6. **Quality controls:** unit tests and GitHub Actions CI for Python 3.9, 3.11 and 3.13.

## Installation and use

Requires Python 3.9+.

~~~powershell
py -3.11 -m unittest discover -s tests -v
py -3.11 -m kingshield sample-events.jsonl --anomalies
py -3.11 -m kingshield.gui
~~~

To generate a local endpoint posture report:

~~~powershell
py -3.11 -m kingshield.endpoint --audit --output endpoint-report.json
~~~

Use the collection and audit functions only on systems you own or are explicitly authorized to assess.

## Project map

| Path | Purpose |
|---|---|
| kingshield/ | Python application modules |
| tests/ | Unit and regression tests |
| docs/ | Architecture, coverage, limitations and test guidance |
| scripts/ | Read-only PowerShell helpers |
| .github/workflows/tests.yml | Automated test workflow |

## Scope and limitations

The implementation is a prototype for offline defensive triage. It is not a production SIEM, EDR, antivirus, trained AI model or remote-control system. It does not guarantee detection. The anomaly score is a heuristic over one input batch, not a time-window detection engine. Alerts must be investigated by a qualified human.

The application does not implement covert access, credential collection, unauthorized surveillance, remote exploitation or automatic blocking. Reports may contain sensitive operational information; store and share them securely.

## Test before use

~~~powershell
py -3.11 -m unittest discover -s tests -v
~~~

Review SECURITY.md, CONTRIBUTING.md and the documentation in docs/. Licensed under Apache License 2.0.

---
Dr Disso King Shield AI — versioned defensive software prototype.
