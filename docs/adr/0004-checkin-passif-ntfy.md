# ADR-0004 — Check-in détecté passivement + rappels ntfy

**Statut** : Accepté, amendé par ADR-0006 — 2026-12-05

## Contexte
Le vrai risque n'est pas technique : c'est d'**oublier** le check-in pendant plus de 30 jours (YouTube) ou un mois (Netflix). La fille ne doit rien avoir à déclarer (constitution V).

## Décision
- Le companion lit périodiquement l'état des pairs WireGuard (`wg show <iface> dump` : dernier handshake, octets reçus/émis par pair).
- **Check-in présumé** : pour un pair, sur une fenêtre glissante (par défaut 1 h), volume reçu ≥ seuil (par défaut 20 Mo, soit quelques dizaines de secondes de vidéo). Sur Android en « Include only », ce trafic vient forcément de YouTube ou Netflix. Sur iOS c'est une approximation, acceptée.
- Échéance = dernier check-in présumé + 30 j. Rappels ntfy à la fille à **J+20 et J+25** (configurable), alerte au parent à **J+28**.
- Supervision (alertes parent) : hôte/wg down, DNS désynchronisé, IP publique changée (info).
- Notifications via **ntfy.sh** : gratuit, sans compte. Topics aléatoires de 32+ caractères. Auto-hébergement possible plus tard sans changer le code (URL configurable).

## Alternatives écartées
- Bouton « j'ai fait le check-in » : demande une action, et en « Include only » le navigateur ne passe pas par le tunnel.
- Interroger YouTube ou Netflix pour connaître l'état du foyer : aucune API publique, scraping fragile et contraire aux CGU.

## Conséquences
- Le companion partage l'espace réseau du conteneur wg-easy (ou y a accès en lecture) pour exécuter `wg show`. Détail dans le plan 002.
- Un check-in présumé n'est pas une preuve. Le message de rappel l'explique en une phrase.
