# Runbook 01 — Installer l'exit node Tailscale sur le PC Alpine

> **Statut : brouillon à valider** (tâche 001-T003). Rédigé à partir de sources communautaires : Tailscale ne publie pas de guide officiel « exit node sur Alpine ». Chaque étape a une vérification. Si une vérification échoue, s'arrêter et consigner l'écart dans `specs/001-socle-vpn/spec.md`.
> Toutes les commandes se lancent en `root` sur le PC.

## 0. Pré-vérifications
```sh
cat /etc/os-release        # Alpine
uname -m                   # x86_64 ou aarch64 attendu
grep -E '^[^#].*community' /etc/apk/repositories   # le dépôt community doit être actif
docker compose version     # sinon : apk add docker-cli-compose
```
Si le dépôt `community` est commenté dans `/etc/apk/repositories`, décommenter la ligne correspondant à la version d'Alpine, puis `apk update`.

## 1. Module TUN
```sh
modprobe tun
grep -qx tun /etc/modules || echo tun >> /etc/modules
ls -l /dev/net/tun         # doit exister
```

## 2. Installer Tailscale
```sh
apk add -U tailscale
rc-update add tailscale default
rc-service tailscale start
rc-service tailscale status   # doit afficher "started"
```
Un bug Alpine signale déjà un tailscaled qui ne démarre pas sous rc-service. Si c'est le cas : `cat /var/log/tailscale*.log` (ou `logread`), puis consigner l'écart.

## 3. Activer le routage (forwarding)
```sh
cp infra/tailscale/sysctl-99-tailscale.conf /etc/sysctl.d/99-tailscale.conf
rc-update add sysctl boot
sysctl -p /etc/sysctl.d/99-tailscale.conf
sysctl net.ipv4.ip_forward net.ipv6.conf.all.forwarding   # les deux = 1
```

## 4. Connecter le PC et l'annoncer comme exit node
```sh
tailscale up --advertise-exit-node --hostname=maison
```
Ouvrir l'URL affichée et se connecter avec le compte du **parent** (crée le tailnet, plan Personal). **Noter dans `specs/001-socle-vpn/acceptance.md` si une CB a été demandée** (FR-005). Si oui : s'arrêter, plan B.

## 5. Console d'admin (https://login.tailscale.com/admin/machines)
1. Machine `maison` → menu **Edit route settings** → cocher **Use as exit node**.
2. Machine `maison` → menu **Disable key expiry**.
3. **Access controls** : coller `infra/tailscale/policy.hujson` (tâche 001-T010), sauvegarder.

Vérification :
```sh
tailscale status           # "maison" en ligne, offre l'exit node
```

## 6. Démarrage automatique après coupure de courant
- BIOS du PC : activer « Power on after AC loss » (le nom varie selon la carte mère).
- Redémarrer le PC (`reboot`) puis vérifier : `rc-service tailscale status` = started, `tailscale status` OK, `sysctl net.ipv4.ip_forward` = 1.

## 7. Instantané pour le companion (tâche 002-T019)
```sh
install -m 755 infra/cron/home-ts-status /usr/local/bin/home-ts-status
grep -q home-ts-status /etc/crontabs/root || echo '* * * * * /usr/local/bin/home-ts-status' >> /etc/crontabs/root
rc-update add crond default
rc-service crond start
sleep 70; ls -l /var/lib/home-companion/ts-status.json   # date de modification < 1 min
```

## Sources
- Paquet `tailscale` du dépôt community et OpenRC : https://techoverflow.net/2022/05/11/how-to-install-tailscale-in-alpine-linux/ , https://peet-io.connorpeet.vercel.app/blog/0004-tailscale-on-alpine-linux
- Bug de démarrage connu : https://gitlab.alpinelinux.org/alpine/aports/-/issues/14961
- Exit node (`--advertise-exit-node` + approbation console) : https://tailscale.com/docs/features/exit-nodes/configure
