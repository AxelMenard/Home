# Architecture Decision Records

| ADR | Décision | Statut |
|---|---|---|
| [0001](0001-wireguard-wg-easy.md) | WireGuard auto-hébergé via wg-easy | **Remplacé par 0006** (plan B) |
| [0002](0002-ddns-duckdns.md) | DDNS DuckDNS + ddns-updater | **Remplacé par 0006** (plan B uniquement) |
| [0003](0003-split-tunnel-a-la-demande.md) | Tunnel à la demande, limité au streaming | Accepté, amendé par 0006 (iOS : on/off manuel) |
| [0004](0004-checkin-passif-ntfy.md) | Check-in détecté passivement + rappels ntfy | Accepté, amendé par 0006 (source Tailscale) |
| [0005](0005-plan-b-tailscale.md) | Plan B Tailscale | **Inversé par 0006** : Tailscale = principal |
| [0006](0006-pivot-tailscale.md) | Tailscale exit node principal (CGNAT + iPhone) | **Accepté** |
