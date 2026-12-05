# Constitution — Projet Home

Version 1.1 — 2026-12-05 (article III amendé par ADR-0006). Toute spec, tout plan et tout code doivent la respecter. Une dérogation exige un ADR.

## Articles

**I. Réutilisation d'abord.** On n'écrit du code que si aucune brique open source maintenue ne fait le travail. Le seul code maison autorisé à ce jour est `companion/`.

**II. Coût zéro.** Aucune dépendance (service, logiciel, API) ne peut exiger une carte bancaire ou un abonnement, même gratuit au départ.

**III. Sécurité par défaut.** Aucun port entrant (Tailscale), au plus UDP WireGuard en plan B. Aucune interface d'administration accessible depuis Internet. Une identité (clé) par appareil, révocable individuellement. Aucun secret versionné.

**IV. Périmètre minimal.** Seul le trafic des apps de streaming ciblées doit passer par la maison, quand la plateforme le permet. Sinon, le tunnel reste à activer à la demande.

**V. Utilisatrice non technique.** Toute fonctionnalité côté fille se résume à : se connecter une fois, actionner un interrupteur, lire une notification. Une fonctionnalité qui exige plus est refusée.

**VI. Observabilité.** Chaque mode de panne connu a une détection automatique et une alerte au parent.

**VII. Testabilité.** Le domaine du companion est pur et testé unitairement. Chaque spec a des critères d'acceptation vérifiables, automatiques ou par procédure manuelle écrite.

**VIII. Reproductibilité.** Tout l'état reconstructible est décrit en code (compose, `.env.example`, runbooks). Versions épinglées.

**IX. Loyauté.** Le système sert un membre réel du foyer. Il n'inclut aucun mécanisme de falsification (GPS, identité d'appareil) ni de partage hors foyer.

## Gouvernance
- Spec (`spec.md`) = quoi et pourquoi, sans technologie.
- Plan (`plan.md`) = comment, avec technologies et justifications.
- Tâches (`tasks.md`) = unités indépendantes, testables, ordonnées. `[P]` = parallélisable.
- Un écart constaté pendant l'implémentation → arrêt, note dans la spec (section « Écarts »), validation humaine.
