# Sources (consultées le 2026-12-05)

## Règles des services
- Netflix, utilisation hors du domicile (check-in mensuel depuis le lieu principal) : https://help.netflix.com/node/24853
- Netflix, règle des 31 jours et détection IP/appareil/activité (presse, 2023) : https://techcrunch.com/2023/02/01/netflix-lists-rules-and-exemptions-to-prevent-account-sharing-outside-household
- YouTube Premium Famille, conditions officielles : https://support.google.com/youtubemusic/answer/7507349?hl=en
- YouTube, contrôle du foyer (check-in 30 j, pause après ~14 j) : https://www.androidauthority.com/youtube-premium-family-plan-restrictions-3593400 , https://www.techradar.com/computing/software/youtube-has-started-flagging-premium-family-members-who-live-at-different-addresses-just-like-netflixs-password-sharing-crackdown

## Réseau SFR
- CGNAT et demande d'IPv4 full-stack chez SFR/RED (retours d'utilisateurs) : https://www.nas-forum.com/forum/topic/84088-nouveaux-equipements-et-reverse-proxy-inaccessible , https://linuxfr.org/users/pulkomandy/journaux/sortir-du-cgnat-chez-red-by-sfr-c-est-facile
- Box 8 et accès externe : https://www.nas-forum.com/forum/topic/78249-r%C3%A9solu-acc%C3%A8s-par-internet-box-sfr-box-8-fibre-impossible/

## Briques techniques
- WireGuard (site + whitepaper) : https://www.wireguard.com/ , https://www.wireguard.com/papers/wireguard.pdf
- wg-easy (dépôt officiel, image GHCR) : https://github.com/wg-easy/wg-easy
- WireGuard Android, onglets « Exclude » / « Include only » par application : https://help.privatevpn.com/en/articles/345466-how-to-setup-split-tunneling-with-wireguard-for-android , https://lists.zx2c4.com/pipermail/wireguard/2018-July/003097.html
- ddns-updater (supporte DuckDNS) : https://github.com/qdm12/ddns-updater
- ntfy (gratuit, sans compte, open source) : https://github.com/binwiederhier/ntfy , https://docs.ntfy.sh/faq/
- Tailscale, exit nodes : https://tailscale.com/docs/features/exit-nodes
- Tailscale, plan Personal gratuit : https://tailscale.com/pricing , https://tailscale.com/blog/pricing-v4
- Tailscale, split tunneling Android (le mode « seulement ces apps » exige un MDM) : https://tailscale.com/kb/1444/android-app-split-tunneling
- Tailscale, nœud chez la famille : https://tailscale.com/blog/exit-node-parents-streaming-support
- Retour d'utilisateur : services qui détectent quand même un exit node : https://forum.tailscale.com/t/exit-node-to-remove-ip-block-not-working/1468

## Méthode
- GitHub Spec Kit (Spec-Driven Development) : https://github.github.com/spec-kit/index.html , https://developer.microsoft.com/blog/spec-driven-development-spec-kit/

## Ajouts après le pivot ADR-0006
- CGNAT : l'IPv4 WAN `10.x.x.x` appartient aux plages privées (RFC 1918) : https://www.rfc-editor.org/rfc/rfc1918
- Tailscale, exemples de grants (`autogroup:internet` pour l'usage d'un exit node) : https://tailscale.com/docs/reference/examples/grants
- Tailscale, syntaxe du fichier de policy : https://tailscale.com/docs/reference/syntax/policy-file
- Tailscale, configurer un exit node : https://tailscale.com/docs/features/exit-nodes/configure
- Tailscale, expiration de clé désactivable par appareil : https://tailscale.com/blog/tagged-key-expiry
- Tailscale, champs de statut par pair (`RxBytes`, `TxBytes`, `LastHandshake`) : https://pkg.go.dev/tailscale.com/ipn/ipnstate
