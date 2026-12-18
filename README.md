# lab-environment-setup

Public setup guides and helper scripts for building an isolated web application security lab.

## What this repository contains

- `distrobox/host-and-kali-setup.md` — Ubuntu/Debian host setup with a rootful Kali Distrobox and Bash/ble.sh configuration.
- `docker-vuln-apps/install_vuln_apps.sh` — installer for Docker vulnerable applications: DVWA, Juice Shop, NodeGoat, PyGoat, bWAPP, Mutillidae, WebGoat, WrongSecrets, and crAPI.
- `docker-vuln-apps/stop_vuln_apps.sh` — stops the lab containers.
- `docker-vuln-apps/lab_command_cheat_sheet.txt` — common lab commands.
- `docs/lab-urls-and-ports.md` — lab URLs and ports.
- `docs/virtualbox-networking.md` — VirtualBox networking notes.
- `docs/safety-and-scope.md` — safety and scope guidance.

## Quick start

1. Read `docs/safety-and-scope.md`.
2. Follow `distrobox/host-and-kali-setup.md` to prepare your host.
3. Review and run `docker-vuln-apps/install_vuln_apps.sh`.
4. Use `docker-vuln-apps/lab_command_cheat_sheet.txt` for day-to-day commands.

## Safety warning

> **For authorized training and isolated lab environments only. No live third-party system was targeted. Do not expose intentionally vulnerable applications to the internet.**

## Links

- Website: [spiderxdefense.com](https://spiderxdefense.com)
- Contact: [contact@spiderxdefense.com](mailto:contact@spiderxdefense.com)

---

© 2026 SpiderX Defense · Gautam Buddha Nagar, Greater Noida · spiderxdefense.com · Proof, Not Promises.
