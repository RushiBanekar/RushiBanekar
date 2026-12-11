```console
rushi@kali:~$ whoami
rushi banekar
B.Tech CSE (IoT and Cybersecurity, incl. Blockchain), VIT Pune
security tooling: on-device forensics, OSINT, policy for AI agents
```

```console
rushi@kali:~$ ls projects/
TRACE/                on-device OSINT and digital forensics (Flutter, Android)
legal-metrology/      packaged-goods label compliance (FastAPI, Tesseract)
distributed-kv-store/ Mini Dynamo: consistent hashing, quorum replication (Python)
oversight/            PolicyIQ: governance docs to Rego policy, team project (Python)
AIRIS/                hands-free voice assistant for Windows (Python)
```

| project | what it is | stack |
| --- | --- | --- |
| **[TRACE](https://github.com/RushiBanekar/TRACE)** | OSINT and digital forensics on the phone. Ranked encoding decoder, EXIF and OCR with boxes over the recognised lines, a SHA-256 hash on every evidence entry, and a public-profile dossier. 282 test cases across 29 files. | Dart, Flutter |
| **[legal-metrology](https://github.com/RushiBanekar/legal-metrology)** | Audits packaged-goods labels against Legal Metrology rules: capture quality gates, declaration extraction, pixel-to-metric calibration, a JSON rule engine, SHA-256 audit trail. | Python, FastAPI, Tesseract |
| **[distributed-kv-store](https://github.com/RushiBanekar/distributed-kv-store)** | Mini Dynamo, standard library only: consistent hashing with vnodes, N=3 quorum replication, a write-ahead log before every write, heartbeat failure detection, read repair. | Python |
| **[sovereign-multi-agent-oversight](https://github.com/shwetagore16/sovereign-multi-agent-oversight)** | Team project, and my part is PolicyIQ: it reads governance documents (EU AI Act, GDPR, NIST AI RMF), extracts clauses with heuristics plus a local Qwen3-8B pass, sends them through a human review queue, and compiles the approved ones into versioned OPA/Rego bundles. PRUTL enforces those bundles at the MCP/A2A boundary with a tamper-evident audit trail; KALKI, the behaviour monitor, is one component. | Python, FastAPI, OPA/Rego |
| **[AIRIS](https://github.com/RushiBanekar/AIRIS)** | Hands-free voice assistant for Windows: speech in and out, Gemini or OpenAI with function calling, voice control for Chrome, apps and WhatsApp Desktop. | Python |

```console
rushi@kali:~$ cat stack.txt
python  fastapi  flask  dart  flutter  tesseract  git  windows
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/RushiBanekar/RushiBanekar/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/RushiBanekar/RushiBanekar/output/github-snake.svg" />
  <img alt="Contribution graph snake" src="https://raw.githubusercontent.com/RushiBanekar/RushiBanekar/output/github-snake.svg" />
</picture>
