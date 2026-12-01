# Linux Security & CLI Cheatsheet

A practical, hands-on reference documenting Linux command-line fundamentals, networking utilities, permissions, Git workflows, and security labs built as part of an ongoing **Cloud Security & Cybersecurity** engineering track.

> **Security & Ethics Note:** All documentation in this repository focuses strictly on methodology, commands, and defensive/analytical concepts for study and reference. No passwords, private keys, tokens, or challenge flags are included.

---

## Repository Contents

| Module | Focus Areas | Documentation |
| :--- | :--- | :--- |
| **OverTheWire: Bandit (Levels 0–34)** | Linux CLI fluency, text processing, encoding/archives, SSH & TLS/SSL sockets, SUID & `cron` mechanics, restricted shells, and Git auditing | [View Full Walkthrough](./overthewire-bandit-walkthrough.md) |

---

## Core Competencies Covered

- **Command-Line & File Operations:** Navigating filesystems, handling special filenames, inspecting file types, filtering streams (`grep`, `sort`, `uniq`, `strings`, `awk`), and unpacking multi-layer archives.
- **Networking & Encryption:** Key-based SSH authentication, interacting with raw TCP and SSL/TLS services (`nc`, `openssl s_client`), and local service reconnaissance (`nmap`).
- **System Permissions & Automation:** Identifying and understanding SUID binaries, auditing scheduled tasks (`/etc/cron.d/`), and analyzing restricted shell environments.
- **Git & DevSecOps Fundamentals:** Inspecting commit histories, branches, tags, `.gitignore` rules, and server-side push hooks to understand secret exposure risks.

---

## Planned Additions

This repository is actively maintained and structured to grow alongside ongoing practical labs:
- Linux permissions, file hardening, and log inspection cheatsheets.
- Networking fundamentals and packet/traffic analysis notes.
- Bash scripting snippets for security automation and troubleshooting.

---

## License

This repository is licensed under the [MIT License](./LICENSE).
