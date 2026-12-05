# ADR-0002 — DDNS DuckDNS + ddns-updater

**Statut** : Remplacé par ADR-0006 (conservé comme plan B) — 2026-12-05

## Contexte
L'IP publique SFR n'est pas fixe. Les profils WireGuard des appareils de la fille doivent pointer vers un nom stable.

## Décision
- Nom `<choix>.duckdns.org` (DuckDNS : gratuit, connexion via un compte existant type Google/GitHub, sans CB).
- Mise à jour par le conteneur `ghcr.io/qdm12/ddns-updater` (version épinglée), qui gère DuckDNS et d'autres fournisseurs : on peut changer de fournisseur sans code.
- Le companion vérifie périodiquement que `résolution DNS(nom) == IP publique actuelle` et alerte le parent sinon (constitution VI).

## Alternatives écartées
- Le DDNS intégré de la box : support incertain sur la Box 8, non vérifiable par le companion.
- Un nom de domaine payant : constitution II.

## Conséquences
- Token DuckDNS dans `.env` uniquement.
- Si DuckDNS tombe durablement : basculer de fournisseur via la config ddns-updater et regénérer les profils clients (runbook).
