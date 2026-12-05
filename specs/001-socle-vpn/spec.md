# Spec 001 — Socle : tunnel maison pour le streaming

**Statut** : Prêt pour plan — **Priorité** : P1 — **Dépend de** : Q1, Q2, Q3 (`docs/questions-ouvertes.md`)

## Pourquoi
La fille perd l'accès à YouTube Premium Famille (et Netflix) quand elle n'est pas passée par la connexion de la maison depuis environ 30 jours. On veut qu'elle puisse, de n'importe où (surtout en France et en Europe), faire sortir son trafic YouTube/Netflix par la connexion de la maison.

## User stories

**US1 (P1) — Regarder « depuis la maison »**
En tant que fille, depuis un Wi-Fi extérieur (ex. box Orange), j'active le tunnel sur mon téléphone, j'ouvre YouTube et les services me voient à la maison.
- *Acceptation* : tunnel actif, l'IP publique vue par un service de test (ex. ifconfig.me ouvert via une app incluse dans le tunnel, ou test équivalent sur iOS) == IP publique de la maison.
- *Acceptation* : une vidéo YouTube en 1080p se lit sans mise en mémoire tampon notable pendant 5 min.

**US2 (P1) — Seul le streaming passe par la maison**
En tant que fille, quand le tunnel est actif, mes autres apps (messagerie, banque, navigateur) ne passent pas par la maison, si mon OS le permet.
- *Acceptation (Android)* : tunnel actif, le navigateur affiche l'IP locale, YouTube et Netflix l'IP maison.
- *Acceptation (iOS)* : le guide explique d'activer le tunnel pour regarder et de le couper ensuite.

**US3 (P1) — Mise en route en 2 minutes**
En tant que fille, je configure un appareil en scannant un QR code, sans rien saisir.
- *Acceptation* : un appareil neuf est opérationnel en moins de 2 min avec le guide `docs/guide-fille.md`.

**US4 (P1) — L'IP de la maison peut changer**
En tant que parent, je n'ai rien à faire quand SFR change l'IP.
- *Acceptation* : après un redémarrage de la box avec changement d'IP, le tunnel se rétablit (désactiver/réactiver) en moins de 10 min sans intervention.

**US5 (P2) — Révoquer un appareil**
En tant que parent, je révoque un appareil perdu en moins d'une minute.
- *Acceptation* : pair supprimé dans l'UI → handshake impossible depuis cet appareil.

**US6 (P2) — Le LAN familial reste privé**
- *Acceptation* : depuis le tunnel, aucune IP du LAN (box, PC, imprimante) ne répond, sauf ce que le plan autorise explicitement.

## Exigences fonctionnelles
- FR-001 : un seul port entrant ouvert sur la box, UDP (51820 par défaut).
- FR-002 : le point d'entrée est un nom DNS stable, mis à jour automatiquement.
- FR-003 : un profil (clé) distinct par appareil, nommé `<personne>-<appareil>`.
- FR-004 : l'administration n'est accessible que depuis le LAN.
- FR-005 : le service redémarre seul après une coupure de courant ou un reboot de l'hôte.
- FR-006 : aucune dépendance payante ni demandant une CB.
- FR-007 : réinstallation complète documentée et réalisable en moins de 30 min.
- FR-008 : le tunnel route aussi l'IPv6 côté client, pour éviter les fuites de localisation.

## Hors périmètre
- Détection des check-ins et rappels → spec 002.
- Contournement de géoblocage étranger, partage hors foyer, falsification GPS (constitution IX).
- TV, Fire Stick, Chromecast côté fille.

## Critères de succès
- SC-1 : 30 jours consécutifs sans perte de l'accès YouTube Premium Famille pendant que la fille est hors de la maison, avec au moins un usage du tunnel.
- SC-2 : disponibilité du tunnel ≥ 99 % sur un mois, hors coupures SFR.

## Écarts
_(à remplir pendant l'implémentation)_
