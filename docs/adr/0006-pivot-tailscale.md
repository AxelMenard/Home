# ADR-0006 — Pivot : Tailscale exit node devient la solution principale

**Statut** : Accepté — 2026-12-05. **Remplace** ADR-0001 et ADR-0002 (passés en plan B), **amende** ADR-0003, ADR-0004, ADR-0005.

## Faits nouveaux (réponses Q1, Q2, Q3)
- **CGNAT confirmé** : l'IPv4 WAN de la Box 8 est `10.x.x.x` (plage privée RFC 1918). Aucune redirection de port IPv4 possible. L'IPv6 est publique (préfixe /56).
- **Clients iPhone** (iOS) : l'app WireGuard n'a pas de filtrage par app sur iOS. L'avantage décisif de WireGuard natif (« Include only » sur Android) disparaît.
- **Hôte = PC Linux** allumé en permanence.

## Options réévaluées
| Option | Verdict |
|---|---|
| **Tailscale exit node sur le PC Linux** | Traverse le CGNAT sans port ouvert ni DDNS. Relais HTTPS (DERP) si l'UDP est bloqué. App iOS simple. Plan Personal gratuit. **Retenu** |
| WireGuard + demande d'IPv4 full-stack à SFR | Viable (gratuit sur demande d'après des retours d'utilisateurs). Mais appel au service client, port ouvert, DDNS, plus d'exploitation, pour **aucun gain sur iOS**. **Plan B** |
| WireGuard en IPv6 entrant | Échoue sur tout réseau côté fille sans IPv6 (certaines 4G, campus, hôtels). **Rejeté** |

## Décision
- Tailscale installé **nativement** (paquet officiel, pas Docker) sur le PC Linux, annoncé comme exit node, approuvé dans la console d'admin.
- iPhone/iPad de la fille : app Tailscale, connectée avec son compte ou invitée dans le tailnet du parent (plan Personal : jusqu'à 6 utilisateurs). Usage : activer l'exit node « maison » pour regarder, le désactiver après.
- **Expiration de clé désactivée** pour l'exit node et les appareils de la fille, sinon reconnexion forcée périodique (charge mentale).
- **Policy (grants)** : les appareils de la fille n'ont droit qu'à `autogroup:internet` (sortie Internet via l'exit node), pas au LAN ni aux autres nœuds.
- Aucun port ouvert sur la box. Pas de DDNS.

## Conséquences
- Constitution II : vérifier à l'inscription qu'aucune CB n'est demandée. Si une CB est exigée → plan B.
- Dépendance au serveur de coordination Tailscale (tiers). Repli : plan B WireGuard + IPv4 full-stack, documenté (runbook).
- Companion : la source de stats devient l'API locale de `tailscaled` (`tailscale status --json` : par pair `RxBytes`, `TxBytes`, `LastHandshake`, `Online`), noms exacts à vérifier sur la version installée. `wg show dump` passe en adaptateur de plan B.
- Le trafic sortant de la maison passe lui-même par le CGNAT SFR (IPv4 partagée) et par l'IPv6 du foyer. La fille sort donc **exactement comme les appareils de la maison**, ce qui est le but.
