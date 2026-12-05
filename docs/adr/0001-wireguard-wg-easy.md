# ADR-0001 — WireGuard auto-hébergé via wg-easy

**Statut** : Remplacé par ADR-0006 (conservé comme plan B) — 2026-12-05

## Contexte
Il faut que le trafic streaming de la fille sorte par l'IP résidentielle SFR de la maison. Contraintes : gratuit, sans CB, redirection de port IPv4 a priori possible, utilisatrice non technique.

## Options
| Option | Avantages | Inconvénients |
|---|---|---|
| **WireGuard + wg-easy** | 100 % open source, aucun compte tiers. QR code par appareil. App Android officielle avec « Include only » par app. Protocole moderne et audité | Port UDP à ouvrir, DDNS nécessaire, un peu d'exploitation |
| Tailscale exit node | Pas de port à ouvrir, traverse le CGNAT | Compte tiers. Sur Android, le mode « seulement ces apps » exige un MDM |
| OpenVPN | Mature | Plus lourd, plus lent, config plus complexe |
| Coder un VPN | — | Hors de question (constitution I) |

## Décision
WireGuard via l'image officielle `ghcr.io/wg-easy/wg-easy`, version **épinglée**, dans Docker Compose, sur un **hôte Linux**.

Hôte :
- PC actuel **s'il tourne sous Linux** ;
- sinon **Raspberry Pi 4 ou 5 (2 Go+) en Ethernet**, sous Raspberry Pi OS 64 bits ou Debian. Faible consommation, allumé 24/7, isolé du PC familial. On évite Docker Desktop sur Windows/macOS : wg-easy a besoin du module noyau WireGuard et de `NET_ADMIN` sur l'hôte.

## Conséquences
- UDP 51820 redirigé sur la box vers l'IP fixe (bail DHCP réservé) de l'hôte.
- UI d'admin (TCP 51821) accessible uniquement depuis le LAN.
- La configuration exacte des variables d'environnement dépend de la version de wg-easy (elle a changé entre versions majeures). L'implémenteur **suit la doc de la version épinglée**, il ne recopie pas d'exemples trouvés sur Internet.
