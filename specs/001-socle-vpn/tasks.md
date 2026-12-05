# Tâches 001 — Socle (Tailscale exit node)

Format : `Txxx [P?] [Owner] Description — Done quand…`. `[P]` = parallélisable. `[HUMAIN]` = geste physique ou compte à créer par le parent (l'agent prépare la procédure). `[BLOQUÉ:Qn]` = attendre la réponse.

## Phase 0 — Prérequis
- T001 [HUMAIN] Préciser la distribution Linux du PC (Q2) et confirmer le modèle de la tablette (Q1) — Done quand c'est écrit dans `docs/questions-ouvertes.md`.
- T002 [HUMAIN] Créer le tailnet (plan Personal) avec le compte du parent. Consigner le parcours et confirmer « aucune CB demandée » dans `acceptance.md` — Done quand la console est accessible et FR-005 confirmée.
- T003 [P] [agent] Écrire `infra/runbooks/01-installation-exit-node.md` : dépôt officiel selon la distro, `tailscale up`, sysctl de forwarding, `--advertise-exit-node`, approbation console, expiration de clé désactivée, démarrage au boot — [BLOQUÉ:Q2] pour les commandes de la distro — Done quand le parent peut le suivre sans aide.

## Phase 1 — Exit node
- T010 [agent] Écrire `infra/tailscale/sysctl-99-tailscale.conf` et `infra/tailscale/policy.hujson` (grants : fille → `autogroup:internet` ; parent → tout ; aucun secret) — Done quand la policy est validée par l'éditeur de la console (pas d'erreur de syntaxe).
- T011 [HUMAIN+agent] Exécuter le runbook 01 sur le PC — Done quand `tailscale status` montre le PC en ligne et l'exit node approuvé.

## Phase 2 — Appareils de la fille
- T012 [agent] Écrire `infra/runbooks/02-ajout-appareil-fille.md` (invitation, connexion Apple/Google, nommage `fille-iphone` / `fille-ipad`, expiration désactivée) — [BLOQUÉ:Q6] — Done quand il est relu.
- T013 [P] [agent] Écrire `docs/guide-fille.md` (1 page iOS : installer l'app, se connecter, activer « maison », couper après ; si ça ne marche pas : passer en 4G et réessayer, puis prévenir la maison) — Done quand la fille le suit seule.
- T014 [HUMAIN] Enrôler l'iPhone (et l'iPad) de la fille — Done quand ils apparaissent nommés et sans expiration.
- T015 [HUMAIN] Tests d'acceptation US1 à US6 (4G et Wi-Fi tiers), résultats dans `acceptance.md`. Inclure l'observation YouTube sur 30 j (Q5) — Done quand tout est vert ou que les écarts sont consignés.

## Phase 3 — Exploitation
- T016 [P] [agent] `infra/runbooks/03-revocation.md` et `04-maintenance-mensuelle.md` — Done quand ils sont relus.
- T017 [P] [agent] `infra/runbooks/05-plan-b-wireguard.md` (demande IPv4 full-stack au service client SFR, wg-easy, DuckDNS, NAT UDP 51820 sur la Box 8), non exécuté — Done quand il est relu.
- T018 [agent] Test de reconstruction : réinstaller l'exit node en suivant uniquement les runbooks, chronométré — Done quand c'est fait en moins de 30 min (FR-006).
