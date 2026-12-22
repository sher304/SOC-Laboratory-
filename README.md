# SOC Laboratory — Open-Source SIEM Implementation & Detection Engineering

> **Engineering Thesis Project** — *Systematic Analysis and Implementation of Open-Source SIEM System*  
> Polish-Japanese Academy of Information Technology (PJAIT), Warsaw — Department of Computer Networks (Specialization: Cybersecurity, System & Network Programming)

An isolated hybrid **Security Operations Center (SOC) Laboratory** integrating a deliberately vulnerable **Java 21 / Spring Boot 4.1** REST API and **PostgreSQL 15** database with a containerized **Wazuh v4.14 SIEM** stack (**OpenSearch**, **Filebeat**, **Wazuh Manager & Dashboard**). The project demonstrates end-to-end security telemetry emission, custom chained JSON log decoding, stateful XML correlation rules mapped to **MITRE ATT&CK**, and live **OWASP Top 10** attack validation.

---

## System Architecture

```mermaid
flowchart LR
    subgraph External["Traffic & Attack Simulation"]
        USER["Legitimate User /<br/>Red Team Simulator"]
    end

    subgraph TargetApp["Containerized Target Application (Docker Compose)"]
        API["Java 21 / Spring Boot 4.1 API<br/>(VulnerableAPIController :8080)"]
        FILTER["SecurityLogFilter<br/>(Servlet Telemetry Filter)"]
        DB[("PostgreSQL 15<br/>soc_db :5432")]
        LOG["Structured JSON Log<br/>./logs/soc-security.log"]

        API --> FILTER
        API <--> DB
        FILTER -->|"Neutral JSON events<br/>(timestamp, ip, method, url)"| LOG
    end

    subgraph SIEM["Wazuh v4.14 SIEM Stack (Docker)"]
        AGENT["Wazuh Agent / Filebeat<br/>(Log Collector)"]
        DECODER["Custom Chained Decoders<br/>soc-spring → soc-spring-json"]
        RULES["Detection & Correlation Engine<br/>Rules 100100–100106 (XML)"]
        INDEXER[("OpenSearch Indexer")]
        DASH["Wazuh Dashboard<br/>(MITRE ATT&CK Alerts<br/>Level 3 → Level 12 Critical)"]

        AGENT --> DECODER
        DECODER --> RULES
        RULES --> INDEXER
        INDEXER --> DASH
    end

    USER -->|"HTTP Requests &<br/>OWASP Top 10 Payloads"| API
    LOG -->|"Volume Mount /<br/>Real-Time Tail"| AGENT
```

### Key Architectural Highlights
- **Custom Application Telemetry (`SecurityLogFilter.java`):** Intercepts incoming HTTP requests and writes structured, neutral JSON events (`SecurityLogger - {...}`) to `./logs/soc-security.log`.
- **Pre-Decoding Collision Resolution (`WazuhLocalDecoder/decoder.txt`):** Uses a parent prematch decoder (`soc-spring`) chained to `JSON_Decoder` (`soc-spring-json`) to bypass Wazuh's default `windows-date-format` collision and reliably extract `ip`, `method`, and `url` fields.
- **Stateful Correlation:** Combines signature-based PCRE2 detection rules with frequency/timeframe correlation (`5+` POST `/api/user/login` requests within `60s` from the same `ip`) to detect brute-force campaigns.

---

## Use Case Diagram

```mermaid
flowchart TD
    ATTACKER(["Red Team /<br/>Attack Simulator"])
    ANALYST(["SOC Analyst<br/>(L1 / L2)"])
    SIEM_SYS(["Wazuh SIEM<br/>Engine"])

    subgraph SOC_Lab["SOC Laboratory System Boundary"]
        UC1["UC-1: Send Normal API Traffic<br/>(Baseline Level 3 Events)"]
        UC2["UC-2: Execute OWASP Top 10 Attacks<br/>(SQLi, LFI, XSS, IDOR, Env Exposure, Brute-Force)"]
        UC3["UC-3: Capture & Emit JSON Telemetry<br/>(SecurityLogFilter)"]
        UC4["UC-4: Decode & Normalize Events<br/>(soc-spring / JSON_Decoder)"]
        UC5["UC-5: Match PCRE2 & Correlate Brute-Force<br/>(Rules 100100–100106)"]
        UC6["UC-6: Monitor Live Alerts & MITRE ATT&CK<br/>(Wazuh Dashboard)"]
        UC7["UC-7: Triage Incidents & Root-Cause Analysis<br/>(Level 8–12 Escalation)"]
    end

    ATTACKER --> UC1
    ATTACKER --> UC2
    UC1 -.->|triggers| UC3
    UC2 -.->|triggers| UC3
    UC3 --> UC4
    SIEM_SYS --> UC4
    SIEM_SYS --> UC5
    UC4 --> UC5
    UC5 --> UC6
    ANALYST --> UC6
    ANALYST --> UC7
    UC6 -.->|informs| UC7
```

---

## Detection Rules & MITRE ATT&CK Mapping

All custom decoders and XML detection rules are defined in [`WazuhLocalDecoder/decoder.txt`](WazuhLocalDecoder/decoder.txt):

| Rule ID | Severity | Attack Vector / Trigger | Detection Logic | MITRE ATT&CK |
| :--- | :---: | :--- | :--- | :--- |
| **`100100`** | `3` (Info) | Baseline API Traffic | Decoded as `soc-spring` | — |
| **`100101`** | `10` (High) | Path Traversal (LFI) | PCRE2 on `url`: `../`, `..%2f`, `etc/passwd` | `T1083` (File & Directory Discovery) |
| **`100102`** | `10` (High) | Reflected XSS | PCRE2 on `url`: `<script`, `%3cscript`, `alert(`, `onerror=` | `T1059.007` (JavaScript) |
| **`100103`** | `12` (Critical) | SQL Injection (SQLi) | PCRE2 on `url`: `%27`, `OR ... =`, `UNION`, `SELECT`, `--` | `T1190` (Exploit Public-Facing App) |
| **`100104`** | `8` (Medium) | Sensitive Env Exposure | PCRE2 on `url`: `^/api/user/debug/env` | `T1592` (Gather Victim Host Info) |
| **`100105`** | `5` (Low) | Login Attempt Tracking | `method=POST` & `url=^/api/user/login` | — |
| **`100106`** | `10` (High) | Brute-Force Correlation | `frequency="5"` in `timeframe="60"` on `100105` (`same_field: ip`) | `T1110` (Brute Force) |

**Validation Results:** End-to-end live attack simulations across all 6 scenarios generated **28 indexed security events** in OpenSearch with **0 missed attack vectors**, escalating cleanly from **Level 3** baseline traffic to **Level 12 Critical** alerts.

---

## Lab Endpoints & Attack Simulation Scenarios

| # | Scenario | Normal Request | Simulated Attack Payload |
| :-: | :--- | :--- | :--- |
| 1 | **SQL Injection** | `GET /api/user/search?username=admin` | `GET /api/user/search?username=admin'+OR+'1'='1` |
| 2 | **IDOR / SQLi** | `GET /api/user/profile/1` | `GET /api/user/profile/2` / `GET /api/user/profile/1+OR+1=1` |
| 3 | **Path Traversal (LFI)** | `GET /api/user/download?file=test.txt` | `GET /api/user/download?file=../../../../../../../../etc/passwd` |
| 4 | **Reflected XSS** | `GET /api/user/greet?name=Shermat` | `GET /api/user/greet?name=<script>alert('XSS')</script>` |
| 5 | **Info Exposure** | — | `GET /api/user/debug/env` |
| 6 | **Brute-Force** | `POST /api/user/login?username=admin&password=...` | `5+` rapid `POST` requests within 60s from the same IP |

---

## Tech Stack

- **Backend Target App:** Java 21, Spring Boot 4.1.0, Spring Data JPA, Gradle
- **Database:** PostgreSQL 15 (`postgres:15-alpine`)
- **SIEM & Observability:** Wazuh v4.14, OpenSearch, Filebeat, Custom XML Decoders & PCRE2 Rules
- **Containerization:** Docker & Docker Compose
- **Comparative Research (Thesis):** Splunk, Microsoft Sentinel, IBM QRadar vs. Wazuh

---

## Repository Structure

```text
SOC-Laboratory-/
├── src/main/java/com/example/SOC_Lab/
│   ├── SocLabApplication.java
│   ├── SecurityLogFilter.java              # Custom JSON security telemetry filter
│   ├── Controller/VulnerableAPIController.java
│   ├── Model/User.java
│   ├── Repository/UserRepository.java
│   └── Service/UserService*.java
├── WazuhLocalDecoder/
│   └── decoder.txt                         # Custom Wazuh decoders & XML rules (100100–100106)
├── docker-compose.yml                      # Spring Boot API (:8080) + PostgreSQL 15 (:5432)
├── dockerfile
├── build.gradle
└── readme.txt                              # Quick test URLs & payloads
```

---

## Quick Start

1. **Start the target API and PostgreSQL database:**
   ```bash
   docker compose up --build -d
   ```
2. **Load custom Wazuh decoder and detection rules:**
   - Add the `<decoder>` blocks from [`WazuhLocalDecoder/decoder.txt`](WazuhLocalDecoder/decoder.txt) into Wazuh Manager's `local_decoder.xml`.
   - Add the `<group name="soc_lab,web_security,">` rules (`100100–100106`) into `local_rules.xml` and restart `wazuh-manager`.
   - Point your Wazuh Agent / Filebeat collector to monitor `./logs/soc-security.log`.
3. **Run attack simulations** (e.g., Brute-Force):
   ```bash
   for i in {1..6}; do
     curl -s -X POST "http://localhost:8080/api/user/login?username=admin&password=123456" > /dev/null
   done
   ```
4. **Inspect alerts** in the Wazuh Dashboard under **Threat Hunting** / **MITRE ATT&CK**.

> **Disclaimer:** This repository contains intentionally vulnerable endpoints built strictly for educational research and isolated local SOC testing. Do not expose this application to public networks.
