[INSTALLATION.md](https://github.com/user-attachments/files/35879221/INSTALLATION.md)
# Installation complète – Lab SOC StartupMed

Reconstruire le lab de zéro sur un nouveau PC Windows : création de la VM, installation de Debian, déploiement du lab, accès depuis Windows.

Durée : environ 1 heure, dont une bonne partie d'attente (installation de Debian, téléchargement des images).

---

## 0. Ce qu'il faut

| Élément | Détail |
|---|---|
| PC Windows 10 ou 11 | 16 Go de RAM minimum (12 Go pour la VM), 4 cœurs |
| Espace disque libre | 40 Go minimum sur le PC |
| VMware Workstation Pro 17 | Téléchargeable gratuitement sur le site de Broadcom |
| ISO Debian | `debian-12.x.x-amd64-netinst.iso` ou `debian-13.x.x-amd64-netinst.iso`, sur debian.org |
| Le projet | `startupmed-soc-demo_v3.zip` |
| Connexion Internet | Pour Debian, Docker et les images (environ 5 Go à télécharger) |

---

## 1. Créer la VM dans VMware

1. **File → New Virtual Machine → Typical**.
2. **Installer disc image file (iso)** : sélectionnez l'ISO Debian.
3. **Guest operating system** : Linux, version **Debian 12.x 64-bit** (ou la plus récente proposée).
4. **Nom** : `soc-lab`.
5. **Disque** : **40 Go** (30 Go minimum). Laissez **« Allocate all disk space now » décoché** : le fichier ne grossira qu'au fur et à mesure.
6. **Customize Hardware** :
   - Memory : **12 Go** (8 Go minimum si le PC est juste)
   - Processors : **4**
   - Network Adapter : **NAT**
7. **Finish**, puis démarrez la VM.

---

## 2. Installer Debian

Choisissez **Install** (mode texte), puis :

| Écran | Réponse |
|---|---|
| Langue / pays / clavier | Français / France / Français |
| Nom de machine | `soc-lab` |
| Domaine | laisser vide |
| Mot de passe root | à définir (et à noter) |
| Utilisateur | Nom complet et identifiant : `user`, puis son mot de passe |
| Partitionnement | **Assisté – utiliser un disque entier avec LVM** |
| Schéma de partitionnement | **Tout dans une seule partition** ⚠️ |
| Miroir | France, `deb.debian.org` |
| Sélection des logiciels | **Décocher** « Environnement de bureau Debian » et « GNOME ». **Cocher** « serveur SSH » et « utilitaires usuels du système » |
| GRUB | Oui, sur `/dev/sda` |

> ⚠️ **Ne pas choisir « /home, /var et /tmp séparés »** : `/var` serait trop petit pour Docker et le lab tomberait en panne de disque. Avec une seule partition, tout l'espace est disponible.

Redémarrez à la fin de l'installation.

---

## 3. Première connexion

**Dans la console VMware**, connectez-vous en `root` et notez l'adresse IP :
```bash
ip -br a          # l'adresse de l'interface ens33, ex. 192.168.x.x
```

**Depuis Windows** (PowerShell), vérifiez que SSH fonctionne :
```powershell
ssh user@<IP_VM>
```
Puis passez root avec `su -`. La suite peut se faire depuis cette fenêtre SSH, plus pratique que la console pour copier-coller.

> Si `ssh` n'est pas reconnu sur Windows : *Paramètres → Système → Fonctionnalités facultatives → Client OpenSSH*.

---

## 4. Copier le projet dans la VM

**Depuis Windows** (PowerShell, dans le dossier du zip) :
```powershell
scp startupmed-soc-demo_v3.zip user@<IP_VM>:~
```

**Dans la VM, en root** :
```bash
apt install -y unzip
cp /home/user/startupmed-soc-demo_v3.zip /root/
cd /root
unzip startupmed-soc-demo_v3.zip
cd startupmed-soc-demo
chmod +x prepare-vm.sh setup.sh scripts/*.sh
```

---

## 5. Préparer la VM

```bash
./prepare-vm.sh user
```

Ce script :
- installe les outils (`sudo`, `git`, `curl`, `jq`…) ;
- installe **Docker Engine** et **Docker Compose** depuis le dépôt officiel ;
- configure le stockage de Docker (une seule copie par image, dans `/home` si `/var` est trop petit) ;
- règle `vm.max_map_count` de façon permanente (exigé par l'indexeur Wazuh) ;
- ajoute `user` aux groupes `docker` et `sudo`.

Il se termine par « VM prête ».

---

## 6. Déployer le lab

```bash
./setup.sh
```

Comptez **10 à 15 minutes** la première fois. Le script :
1. télécharge le SIEM Wazuh officiel (4.14.11) ;
2. désactive la détection de vulnérabilités (inutile ici, plus de 15 Go de données) ;
3. génère les certificats TLS du SIEM ;
4. installe les règles StartupMed et ferme les ports du SOC ;
5. démarre Wazuh (2 minutes d'initialisation) ;
6. génère les mots de passe du lab (`lab/.env`) et la clé SSH du bastion (`lab/secrets/`) ;
7. construit et démarre le lab.

Attendez **2 minutes**, puis vérifiez :
```bash
./scripts/00-check.sh       # uniquement des [OK]
```

---

## 7. Se connecter depuis Windows

### Dashboard Wazuh

Dans PowerShell, ouvrez le tunnel et **laissez la fenêtre ouverte** :
```powershell
ssh -L 8443:127.0.0.1:443 user@<IP_VM>
```
Puis https://localhost:8443 dans le navigateur. Acceptez le certificat auto-signé et connectez-vous avec `admin` / `SecretPassword`.

### Le site web (à travers le WAF)

http://<IP_VM>:8080

### Le bastion

Récupérez d'abord la clé SSH. **Dans la VM, en root** :
```bash
cp /root/startupmed-soc-demo/lab/secrets/admin_ed25519 /home/user/
chown user: /home/user/admin_ed25519
chmod 600 /home/user/admin_ed25519
```

**Dans PowerShell**, dans votre dossier utilisateur :
```powershell
cd $HOME
scp user@<IP_VM>:admin_ed25519 .
icacls admin_ed25519 /inheritance:r /grant:r "$($env:USERNAME):R"
ssh -i admin_ed25519 -p 2222 admin-ops@<IP_VM>
```
La bannière « Accès réservé aux administrateurs » doit s'afficher.

---

## 8. Changer le mot de passe de Wazuh

`SecretPassword` est le mot de passe public par défaut de Wazuh. Déconnectez-vous du dashboard, puis dans la VM :
```bash
cd /root/startupmed-soc-demo
./scripts/change-wazuh-password.sh
```
Le script demande le nouveau mot de passe, l'applique (empreinte bcrypt, configuration du SIEM, `securityadmin.sh`), puis vérifie la liaison entre le manager et l'indexeur. Comptez 2 à 5 minutes.

Caractères autorisés : lettres, chiffres et `! @ # % * _ + = . , : ? -`. Évitez `$ " ' \ & | /` et les espaces.

---

## 9. Faire un instantané (conseillé)

Une fois tout validé, éteignez la VM (`poweroff`) et prenez un instantané dans VMware : **VM → Snapshot → Take Snapshot**, par exemple « lab-installé ». En cas de problème, vous reviendrez à cet état en une minute.

Un instantané prend de la place sur le PC. N'en gardez qu'un ou deux.

---

## 10. Vérifications et premiers tests

| Test | Commande | Attendu |
|---|---|---|
| Tout tourne | `./scripts/00-check.sh` | Uniquement des `[OK]` |
| Cloisonnement | `./scripts/04-segmentation.sh` | 4 lignes « conforme » |
| Injection SQL | `./scripts/02-sqli-waf.sh` | Injections en 403, alertes 100110 et 100112 |
| Exfiltration | `./scripts/06-exfiltration.sh` | Alerte 100105 |
| Force brute SSH | `./scripts/05-bruteforce-ssh.sh` | Alertes 5712 et 100120 |
| Persistance | `./scripts/03-persistence.sh` | Alerte 100200 |

Les alertes se voient dans le dashboard : *Threat Hunting → Events*, filtre `rule.groups:soc-demo`.

---

## 11. Dépannage

| Symptôme | Solution |
|---|---|
| `ssh` refusé depuis Windows | Vérifier l'IP (`ip -br a`) et que SSH tourne (`systemctl status ssh`) |
| `no space left on device` | `df -h` ; voir l'espace libre. Avec plusieurs partitions, relancer `./prepare-vm.sh` pour déplacer Docker dans `/home` |
| L'indexeur redémarre en boucle | `sysctl vm.max_map_count` doit afficher 262144 |
| Le dashboard ne répond pas | Attendre 2 minutes après le démarrage ; vérifier que la fenêtre du tunnel est ouverte |
| Un agent est absent | Attendre 2 minutes ; sinon `cd lab && docker compose restart agent-app` (ou `agent-dmz`, `agent-admin`) |
| Une alerte n'apparaît pas | Cliquer sur **Refresh**, vérifier la période ; tester avec `wazuh-logtest` (voir `REGLES_WAZUH.md`) |
| L'IP de la VM a changé | Refaire `ip -br a` et utiliser la nouvelle adresse dans les commandes Windows |

---

## Documents du projet

| Fichier | Contenu |
|---|---|
| `README.md` | Présentation du lab, scénarios, limites |
| `INSTALLATION.md` | Ce guide |
| `RECAP_LAB.md` | Récapitulatif : accès, démarrage, arrêt, historique des corrections |
| `GUIDE_DEMO.md` | Chaque composant en détail et déroulé de démonstration |
| `ACCES_SERVICES.md` | Comment se connecter à chaque service, avec exemples |
| `REGLES_WAZUH.md` | Les règles de détection et les filtres du dashboard |
