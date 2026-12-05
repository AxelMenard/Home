# ADR-0003 — Tunnel à la demande, limité aux apps de streaming

**Statut** : Accepté, amendé par ADR-0006 — 2026-12-05

## Contexte
Le demandeur veut que seul le streaming (YouTube, Netflix) passe par la maison. La fille gère l'activation elle-même.

## Décision
- **Android** : profil WireGuard en mode **« Include only »** avec les applications YouTube et Netflix. Le reste du trafic ne passe pas par le tunnel, même quand il est activé.
- **iOS/iPadOS** : l'app WireGuard ne propose pas de filtrage par application. Le profil route tout (`AllowedIPs = 0.0.0.0/0, ::/0`), et la fille **active le tunnel pour regarder et le coupe ensuite**. C'est documenté dans son guide.
- `AllowedIPs` inclut `::/0` même si le tunnel ne fait que de l'IPv4 en sortie : sinon les apps pourraient sortir en IPv6 depuis le réseau local de la fille et révéler sa position réelle.
- DNS du profil : un résolveur joignable via le tunnel (celui de wg-easy ou de la box), pour que les CDN choisissent des serveurs proches de la maison.

## Conséquences
- Profil différent selon l'OS (Q1). Les tâches de génération de profil en dépendent.
- Débit vidéo limité par l'**upload** de la fibre SFR. En HD/4K c'est en général suffisant, à mesurer (spec 001).
