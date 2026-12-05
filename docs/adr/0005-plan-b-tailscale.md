# ADR-0005 — Plan B Tailscale

**Statut** : Inversé par ADR-0006 (Tailscale devient la solution principale) — 2026-12-05

## Déclencheurs
- La box est derrière un CGNAT (Q3) et SFR refuse l'IPv4 full-stack, ou
- Des réseaux fréquentés par la fille bloquent l'UDP 51820 de façon récurrente.

## Décision
Installer Tailscale sur le même hôte en **exit node** (plan Personal, gratuit pour un usage non commercial). Il traverse le NAT et, en dernier recours, passe par des relais en HTTPS. La fille installe l'app Tailscale et sélectionne l'exit node « maison ».

## Limites connues
- Compte tiers (Google, Apple ou GitHub). Vérifier au moment de l'inscription qu'aucune CB n'est demandée (constitution II).
- Android : exclusion d'apps possible. Le mode « seulement ces apps » exige un MDM, donc on exclut les apps non streaming ou on active à la demande. iOS : pas de per-app.
- Le companion devra lire l'état via `tailscale status --json` au lieu de `wg show` : prévoir l'adaptateur derrière une interface `PeerStatsSource` (plan 002).
