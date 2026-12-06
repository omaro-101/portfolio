# Omar Bel-housseine (`omaro-101`) — Cybersecurity & Systems Engineering Portfolio

A single-file, zero-dependency interactive portfolio built in a Dracula-inspired terminal aesthetic (`#0d1117` / `#161b22` with `#bd93f9`, `#50fa7b`, and `#8be9fd` accents). Designed to showcase defensive security architecture, hardware/cryptographic prototyping, virtualized network labs, and full-stack/systems engineering work.

**Live Site:** `https://omaro-101.github.io` *(or your deployed repository URL)*

---

## Key Features

- **System & Security Posture Telemetry:** Interactive hero status widget reflecting active M1 CDIN focus areas, defensive security posture, and lab readiness.
- **Filterable Engineering & Security Case Studies:** Category filters (`All`, `Hardware & Crypto`, `Defensive & Audit`, `IoT & Systems`, `C++ & Creative`) with architecture breakdown modals for every build.
- **Interactive Arsenal & Lab Matrix:** Tabbed technical breakdown covering security governance & defensive tooling, virtualized infrastructure labs, systems programming languages, and embedded IoT hardware.
- **Academic & Community Timeline:** Highlights progression from the Licence in Computer Science (Cybersecurity) to the Master's in *Cybersécurité et Défense des Infrastructures Numériques* (CDIN) at FSSM (Université Cadi Ayyad), alongside leadership as Founding Organizer of the FSSM Cybersecurity Club.
- **Interactive Shell & Mini-CTF Challenge:** Built-in terminal supporting live commands (`help`, `whoami`, `projects`, `skills`, `club`, `decode <hex>`, `flag`, `clear`) with a lightweight cryptographic/encoding Easter egg for visitors.
- **Client-Side Dossier Exports:** One-click generation of a clean Markdown CV (`.md`) and vCard contact file (`.vcf`) directly in the browser without external servers.

---

## Featured Projects

| Project | Domain | Core Stack |
| :--- | :--- | :--- |
| **UDS (ISO 14229) Hardware Dongle** | Hardware Security & Licensing | ESP32, C++, WinUI 3, Windows App SDK, Challenge-Response Auth |
| **Kerberos-Authenticated ESP32-D Messaging** | Applied Cryptography & Embedded | ESP32-D, C++, Ubuntu 24.04, MIT Kerberos KDC |
| **Cyberlab Security Audit & Remediation** | Defensive Python & Code Auditing | Python, `unittest`, Fail-Closed Design, Session & Auth Hardening |
| **IoT Datacenter Access & Incident Monitor** | Embedded IoT & Telemetry | ESP32, MFRC522 RFID, DHT11/Gas/Current/Water Sensors, MQTTS, Node-RED |
| **Secure File Management Web App** | Web Security & Databases | Python, MySQL, Role-Based Access Control ([Repo](https://github.com/omaro-101/file-management-)) |
| **Trayl Dades <=> Kech** | Systems & 2D Game Development | C++, SFML, Custom Sprite & Physics Pipeline |

---

## Architecture & Tech Stack

- **Frontend:** Semantic HTML5, Modern CSS3 (CSS Grid, Flexbox, Custom Properties), Vanilla ES6+ JavaScript
- **Typography & Styling:** Monospace and clean sans-serif pairing (`JetBrains Mono` / `Fira Code` / `Inter` system fallbacks) in a high-contrast Dracula dark palette
- **Dependencies:** Zero runtime frameworks, zero build steps, zero external trackers—runs from a single `index.html` file

---

## Local Setup & Deployment

### Run Locally
Because the portfolio is self-contained in `index.html`, no bundler or package manager is required:

```bash
git clone [https://github.com/omaro-101/omaro-101.github.io.git](https://github.com/omaro-101/omaro-101.github.io.git)
cd omaro-101.github.io
# Open directly in your browser or serve locally:
python3 -m http.server 8080
