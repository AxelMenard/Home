# Plan 001 — Socle (Tailscale exit node)

Réfs : ADR-0006 (principal), ADR-0001/0002 (plan B). Constitution I, II, III, VIII.

## Stack
| Élément | Choix | Justification |
|---|---|---|
| Hôte | PC existant, **Alpine Linux** (OpenRC), Docker installé | Q2 |
| VPN | `tailscaled` natif, paquet `tailscale` du dépôt Alpine community (`apk`) | ADR-0006. Natif plutôt que Docker : routage et forwarding plus simples, mises à jour de sécurité via le gestionnaire de paquets |
| Exit node | `tailscale set --advertise-exit-node`, approuvé dans la console | Doc Tailscale « exit nodes » |
| Forwarding | `net.ipv4.ip_forward=1`, `net.ipv6.conf.all.forwarding=1` dans `/etc/sysctl.d/99-tailscale.conf` | Requis pour un exit node Linux |
| Policy | Grants : `group:famille-fille` → `autogroup:internet` ; parent → `*` | ADR-0006, US6 |
| Clients | App Tailscale iOS (App Store, gratuite) | — |

## Arborescence cible
```
infra/
  tailscale/
    policy.hujson               # copie versionnée de la policy appliquée dans la console
    sysctl-99-tailscale.conf
  runbooks/
    01-installation-exit-node.md   # installation selon la distro, forwarding, advertise, approbation, expiration de clé désactivée
    02-ajout-appareil-fille.md     # invitation, connexion, nommage, expiration désactivée
    03-revocation.md
    04-maintenance-mensuelle.md    # MAJ OS, vérif console (expirations, offre gratuite inchangée), test 4G
    05-plan-b-wireguard.md         # demande IPv4 full-stack SFR + wg-easy + DuckDNS (ADR-0001/0002)
  compose.yaml                     # spec 002 (companion)
  .env.example
docs/guide-fille.md                # 1 page, captures iOS, langage non technique
```

## Points d'attention
- **iOS** : l'exit node se choisit dans l'app Tailscale. Le guide doit montrer les 2 gestes (activer « maison » / revenir à « aucun »).
- **Interaction exit node et LAN** : vérifier que la policy empêche l'accès au LAN. Ne **pas** annoncer de subnet routes. Si le test US6 échoue, ajouter des règles nftables sur l'hôte (consigner l'écart).
- **IPv6** : le PC a une IPv6 publique. Vérifier que la sortie IPv6 de la fille passe bien par l'exit node (US1).
- **Inscription** : noter dans `acceptance.md` le parcours d'inscription et confirmer qu'aucune CB n'a été demandée (FR-005).
- **Relais** : en relais DERP le débit peut baisser. Mesurer en US1/US4.

## Tests d'acceptation
Manuels, procédure et résultats datés dans `specs/001-socle-vpn/acceptance.md`. Exécutés depuis l'iPhone en **4G** et sur un Wi-Fi tiers.

## Risques
| Risque | Mitigation |
|---|---|
| Tailscale change son offre gratuite ou exige une CB | Plan B documenté (runbook 05), veille mensuelle |
| YouTube utilise la localisation de l'iPhone (Q5) | Hors de portée technique, consigné. Check-in physique en repli |
| La fille oublie de couper l'exit node | Sans gravité (tout marche, un peu plus lent). Rappel dans le guide |
