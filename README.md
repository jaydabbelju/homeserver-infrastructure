# Homeserver Infrastruktur (Debian 13 + Docker)

## Hardware
- CPU: Intel
- RAM: 32 GB DDR3
- Storage: 240 GB SSD + 465 GB Software-RAID 1 (/mnt/raid)- Lokale KI: Ollama (huihui_ai/llama3.2-abliterate:3b) + Open WebUI

## Aktive Services
- Reverse Proxy & SSL: Nginx Proxy Manager + DuckDNS
- Security: Fail2ban + WireGuard VPN
- Passwörter: Vaultwarden
- Fotos & Medien: Immich
- Dokumenten-Management: Paperless-ngx 
- Git & DevOps: Gitea (Mirror aktiv)
- Pi-hole ("Permit all origins" + Fritz!Box-DNS auf .69)

## Weiteres
- NAS über VPN aus anderen Netzen erreichbar.
- Ein Backup-Script erstellt für die Compose-Dateien ein Backup und stoppt vorher folgende Container: Vaultwarden, Immich & Paperless.
- Lokale KI: Ollama (huihui_ai/llama3.2-abliterate:3b) + Open WebUI
- CSS-Surf-Server (Ausschließlich lokal)
