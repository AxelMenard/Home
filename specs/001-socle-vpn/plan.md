# Plan 001 — Socle VPN

Réfs : ADR-0001, 0002, 0003, 0005. Constitution I, II, III, VIII.

## Stack
| Élément | Choix | Justification |
|---|---|---|
| Hôte | Linux (PC existant si Linux, sinon Raspberry Pi 4/5 en Ethernet) | ADR-0001 |
| Orchestration | Docker Engine + Compose v2 | Reproductible, un seul fichier |
| VPN | `ghcr.io/wg-easy/wg-easy:<version épinglée>` | ADR-0001 |
| DDNS | `ghcr.io/qdm12/ddns-updater:<version épinglée>` + DuckDNS | ADR-0002 |
| Pare-feu | nftables/iptables sur l'hôte (règles versionnées dans `infra/firewall/`) | US6 |

## Arborescence cible
```
infra/
  compose.yaml
  .env.example          # toutes les variables, commentées, sans valeurs secrètes
  firewall/
    lan-isolation.sh    # interdit wg0 → LAN, idempotent
  data/                 # volumes (gitignored)
  runbooks/
    01-installation-hote.md
    02-config-box8.md   # bail DHCP réservé + NAT UDP 51820 + vérif CGNAT
    03-ajout-appareil.md
    04-revocation.md
    05-maintenance-mensuelle.md
    06-bascule-tailscale.md
docs/guide-fille.md     # 1 page, captures, langage non technique
```

## Configuration réseau
- Sous-réseau tunnel par défaut de wg-easy (à garder sauf conflit avec le LAN).
- `AllowedIPs` clients : `0.0.0.0/0, ::/0` (ADR-0003). Sur Android, le filtrage par app se fait dans l'app WireGuard (« Include only »), pas via AllowedIPs.
- DNS clients : voir ADR-0003, à valider en test (fuites DNS).
- MTU : défaut. Si problème sur certains réseaux, tester 1280 et le documenter.
- Box 8 : réserver l'IP de l'hôte (DHCP statique) et rediriger UDP 51820 vers cette IP. Pas d'UPnP.

## Vérification CGNAT (bloquant)
IP WAN affichée par la box == IP vue par `curl -4 ifconfig.me` depuis le LAN → OK. Sinon : demande IPv4 full-stack au service client SFR, puis plan B (runbook 06).

## Tests d'acceptation (manuels, procédure écrite dans `specs/001-socle-vpn/acceptance.md`)
Depuis un téléphone en **4G** (simule l'extérieur) : US1, US2, US4, US5, US6. Le parent consigne les résultats datés.

## Risques
| Risque | Mitigation |
|---|---|
| Variables wg-easy différentes selon la version | Suivre la doc de la version épinglée, la consigner dans `.env.example` |
| Upload SFR insuffisant | Mesurer (US1). Limiter la qualité si besoin |
| YouTube utilise le GPS (Q5) | Hors de portée technique, consigné. Check-in physique en repli |
