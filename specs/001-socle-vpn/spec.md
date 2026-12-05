# Spec 001 — Socle : sortir sur Internet « depuis la maison »

**Statut** : Prêt pour implémentation — **Priorité** : P1 — **Décision** : ADR-0006 (Tailscale exit node)

## Pourquoi
La fille perd l'accès à YouTube Premium Famille (et Netflix) quand elle n'est pas passée par la connexion de la maison depuis environ 30 jours. Elle doit pouvoir, de n'importe où (surtout en France et en Europe), faire sortir son trafic par la connexion de la maison, depuis son iPhone et sa tablette. La box est en CGNAT : aucun port ne peut être ouvert.

## User stories

**US1 (P1) — Regarder « depuis la maison »**
En tant que fille, depuis un Wi-Fi extérieur (ex. box Orange) ou en 4G, j'active « maison » dans l'app et les services me voient à la maison.
- *Acceptation* : exit node actif, l'IP affichée par ifconfig.me sur l'iPhone == celle affichée par ifconfig.me sur un appareil de la maison (IPv4 **et** IPv6, ou l'IPv6 du préfixe du foyer).
- *Acceptation* : une vidéo YouTube en 1080p se lit sans mise en mémoire tampon notable pendant 5 min.

**US2 (P1) — Le tunnel n'est utilisé que quand elle le veut**
En tant que fille, quand l'exit node est désactivé, mon trafic sort normalement (iOS ne permet pas de filtrer par app).
- *Acceptation* : exit node désactivé → ifconfig.me affiche l'IP du réseau local.
- *Acceptation* : `docs/guide-fille.md` explique « activer pour regarder, couper après ».

**US3 (P1) — Mise en route en 5 minutes, puis plus jamais**
En tant que fille, j'installe l'app, je me connecte une fois, et je n'ai plus jamais à me reconnecter.
- *Acceptation* : un iPhone neuf est opérationnel en moins de 5 min avec le guide.
- *Acceptation* : expiration de clé désactivée pour ses appareils et pour l'exit node (vérifié dans la console).

**US4 (P1) — Fonctionne malgré CGNAT et réseaux restrictifs**
- *Acceptation* : US1 réussit en 4G **et** sur au moins un Wi-Fi tiers. Le chemin (direct ou relais) est noté via `tailscale status` côté maison.

**US5 (P2) — Révoquer un appareil**
- *Acceptation* : appareil supprimé dans la console → il ne peut plus utiliser l'exit node.

**US6 (P2) — Le LAN familial reste privé**
- *Acceptation* : depuis l'iPhone de la fille via l'exit node, ni la box (192.168.1.1) ni le PC (IP LAN) ne répondent.

## Exigences fonctionnelles
- FR-001 : aucun port ouvert sur la box.
- FR-002 : l'exit node démarre seul au boot du PC et après une coupure de courant.
- FR-003 : policy versionnée dans le dépôt (`infra/tailscale/policy.hujson`), sans secret.
- FR-004 : appareils nommés `<personne>-<appareil>` dans le tailnet.
- FR-005 : aucune dépendance payante ni demandant une CB (vérification consignée lors de l'inscription).
- FR-006 : réinstallation complète documentée et réalisable en moins de 30 min.
- FR-007 : le plan B (IPv4 full-stack SFR + WireGuard) est documenté, sans être déployé.

## Hors périmètre
- Détection des check-ins et rappels → spec 002.
- Contournement de géoblocage étranger, partage hors foyer, falsification de la localisation (constitution IX).
- TV, Fire Stick, Chromecast côté fille.

## Critères de succès
- SC-1 : 30 jours consécutifs sans perte de l'accès YouTube Premium Famille pendant que la fille est hors de la maison, avec au moins un usage de l'exit node.
- SC-2 : exit node joignable ≥ 99 % du temps sur un mois, hors coupures SFR.

## Écarts
_(à remplir pendant l'implémentation)_
