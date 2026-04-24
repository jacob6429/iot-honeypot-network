# Healthcare - IoT Deception Honeypot Network

## Executive Summary
This project develops a proactive defense mechanism for healthcare environments. By simulating vulnerable medical IoT devices (e.g., patient monitors, HVAC systems), we deceive attackers into a sandboxed environment to analyze their techniques.

## Technology Stack
* **Simulation:** Cowrie (SSH/Telnet)
* **Isolation:** Docker / Kali Linux
* **Analysis:** Python-based log parsing (Planned for Week 3)

## Deployment Instructions
1. Clone the repository.
2. Run `docker-compose up -d`.
3. Monitor logs in `./data/logs/cowrie.json.log`.
