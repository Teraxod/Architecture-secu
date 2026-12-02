# Lab SOC StartupMed

Lab de détection d'attaques sur une plateforme de téléconsultation **fictive** (StartupMed) qui héberge des données de santé. Toutes les données sont fictives.

> ⚠️ Lab volontairement vulnérable (injection SQL dans l'API). Ne jamais l'exposer sur Internet.

---

## 1. Architecture

| Zone | Conteneur | Rôle |
|---|---|---|
| Internet | `attacker` | Lance les scénarios d'attaque |
| DMZ | `waf` (nginx + ModSecurity + OWASP CRS) | Seule entrée web, bloque les attaques |
| APP | `api` | API de téléconsultation, journal d'audit des accès |
| DATA | `postgres` | 200 patients fictifs, sans accès Internet |
| ADMIN | `bastion` | Seule porte d'administration, SSH par clé uniquement |
| SOC | Wazuh 4.14.11 + 3 agents | Reçoit les journaux de toutes les zones et lève les alertes |

Chaque zone est un réseau Docker isolé. Seuls les flux prévus sont possibles (Default Deny).

**Infrastructure**

- Hôte : Windows + VMware Workstation Pro 17
- VM : Debian 12 `soc-lab`, 4 vCPU, 12 Go RAM, disque 30 Go (LVM)
- Docker : stockage dans `/home/docker` (pilote `overlay2`)
- Projet : `/root/startupmed-soc-demo`

---

## 2. Se connecter depuis Windows

Remplacer `<IP_VM>` par l'adresse de la VM (`ip -br a` dans la VM).

| Service | Comment |
|---|---|
| **VM (admin)** | `ssh user@<IP_VM>` puis `su -` (root ne se connecte pas en SSH) |
| **Dashboard Wazuh** | Tunnel : `ssh -L 8443:127.0.0.1:443 user@<IP_VM>` (fenêtre à laisser ouverte), puis https://localhost:8443 |
| **Site web via le WAF** | http://<IP_VM>:8080 |
| **Bastion** | `ssh -i admin_ed25519 -p 2222 admin-ops@<IP_VM>` |

Le dashboard n'écoute que sur `127.0.0.1` dans la VM (pour que l'attaquant ne puisse pas l'atteindre), d'où le tunnel SSH.

La clé du bastion est générée dans `lab/secrets/admin_ed25519`. Pour la récupérer sur Windows, la copier d'abord dans `/home/user/` (avec `chown user:` et `chmod 600`), puis depuis PowerShell :

```powershell
scp user@<IP_VM>:admin_ed25519 .
```

---

## 3. Démarrer, vérifier, arrêter

Toutes les commandes se lancent dans la VM, en root.

**Premier lancement** (installe et démarre tout) :
```bash
cd ~/startupmed-soc-demo
./setup.sh
```

**Démarrer** (le SIEM d'abord, toujours) :
```bash
cd ~/startupmed-soc-demo/wazuh-docker/single-node && docker compose up -d
# attendre 2 minutes
cd ~/startupmed-soc-demo/lab && docker compose up -d
```

> Les conteneurs redémarrent seuls au boot de la VM. Ces commandes servent après un arrêt manuel.

**Vérifier** :
```bash
cd ~/startupmed-soc-demo
./scripts/00-check.sh     # tout doit être [OK]
./scripts/zones.sh        # carte des zones et des flux
```

**Arrêter** (le lab d'abord) :
```bash
cd ~/startupmed-soc-demo/lab && docker compose stop
cd ~/startupmed-soc-demo/wazuh-docker/single-node && docker compose stop
```

**Tout supprimer** (alertes et base patients comprises) :
```bash
cd ~/startupmed-soc-demo/lab && docker compose down -v
cd ~/startupmed-soc-demo/wazuh-docker/single-node && docker compose down -v
```

---

## 4. Utiliser les outils

### Wazuh (SIEM)

- **Alertes** : menu *Threat Hunting*, filtre `rule.groups:soc-demo` ou `rule.id:100102`.
- **Agents** : menu *Agents*. `dmz-waf`, `app-api` et `admin-bastion` doivent être actifs.
- **Tester une règle** sur une ligne de journal :
  ```bash
  docker exec -it single-node-wazuh.manager-1 /var/ossec/bin/wazuh-logtest
  ```
- **Règles personnalisées** : `wazuh/local_rules.xml` (identifiants 100100 à 100200). Pour les recharger après modification, relancer `./setup.sh`.

### WAF

- Test : `curl http://localhost:8080/health` → `200`
- Passer en mode détection seule (la faille devient exploitable, alerte 100111) :
  ```bash
  cd ~/startupmed-soc-demo/lab
  WAF_MODE=DetectionOnly docker compose up -d waf
  docker compose up -d waf     # retour au mode bloquant
  ```

### Bastion

Connexion par clé uniquement, `root` interdit, 3 essais maximum, bannière d'avertissement. Ses connexions SSH et son dossier `/etc/cron.d` sont surveillés par Wazuh.

### Scénarios d'attaque

Depuis `~/startupmed-soc-demo` :

| Script | Attaque | Alerte attendue | MITRE |
|---|---|---|---|
| `./scripts/01-bruteforce-api.sh` | 10 mauvais mots de passe sur un compte médecin | 100102 | T1110 |
| `./scripts/02-sqli-waf.sh` | Injection SQL bloquée par le WAF | 100110, 100112 | T1190 |
| `./scripts/03-persistence.sh` | Tâche planifiée déposée sur le bastion | 100200 | T1053.003 |
| `./scripts/04-segmentation.sh` | Test des flux autorisés et interdits | Tableau « conforme » | — |
| `./scripts/05-bruteforce-ssh.sh` | Énumération de comptes SSH sur le bastion | 5712, 100120 | T1110 |
| `./scripts/06-exfiltration.sh` | Un compte volé lit 30 dossiers patients | 100105 | T1213 |

Entre deux répétitions : `./scripts/reset.sh`, puis attendre 1 à 2 minutes (les règles de fréquence comptent sur 60 à 120 s).

---

## 5. Ce qui a été fait

### Préparation de la VM
1. Template Debian sans interface graphique, nettoyé avant clonage (`machine-id`, clés SSH, baux DHCP, historique).
2. Clone **complet** dans VMware, puis réinitialisation sur le clone : `ssh-keygen -A`, nouveau nom d'hôte, vérification du `machine-id`.
3. Installation de Docker depuis le dépôt officiel, et de `sudo` (absent de la VM, ce qui bloquait `setup.sh`).

### Corrections du projet d'origine
| Problème | Correction |
|---|---|
| Règles Wazuh jamais chargées : montées dans `/wazuh-mount-point`, ignoré par l'image du manager | Montage dans `/wazuh-config-mount/etc/rules/` |
| L'attaquant pouvait joindre l'API Wazuh (55000) et l'indexeur (9200) via `host.docker.internal` | Ports du SIEM non publiés, dashboard sur `127.0.0.1` uniquement (`!reset` / `!override` dans l'override Compose) |
| `vm.max_map_count` perdu au redémarrage | Rendu permanent dans `/etc/sysctl.d/99-wazuh.conf` |

### Problèmes de disque
1. **/var plein (2,2 Go)** : Docker y stockait ses images. Stockage déplacé dans `/home` (20 Go) et passage au stockage classique, une seule copie par image. Contenu de `/etc/docker/daemon.json` :
   ```json
   {
     "data-root": "/home/docker",
     "features": { "containerd-snapshotter": false }
   }
   ```
2. **/home plein (20 Go)** : la détection de vulnérabilités de Wazuh téléchargeait une base de plus de 15 Go. Désactivée (inutile pour ce lab) :
   ```bash
   cd ~/startupmed-soc-demo/wazuh-docker/single-node
   docker compose down -v
   sed -i '/<vulnerability-detection>/,/<\/vulnerability-detection>/ s#<enabled>yes</enabled>#<enabled>no</enabled>#' config/wazuh_cluster/wazuh_manager.conf
   ```

### Changement du mot de passe `admin` de Wazuh
Le compte `admin` est réservé : le dashboard ne peut pas changer son mot de passe (erreur `Resource 'admin' is reserved`). Procédure en ligne de commande, depuis `wazuh-docker/single-node` :

1. Se déconnecter du dashboard, puis `docker compose down`.
2. Générer l'empreinte du nouveau mot de passe :
   ```bash
   docker run --rm -ti wazuh/wazuh-indexer:4.14.11 bash /usr/share/wazuh-indexer/plugins/opensearch-security/tools/hash.sh
   ```
3. Remplacer le `hash:` du bloc `admin:` dans `config/wazuh_indexer/internal_users.yml`.
4. Remplacer `INDEXER_PASSWORD=SecretPassword` (2 occurrences) dans `docker-compose.yml`.
5. `docker compose up -d`, attendre 2 à 3 minutes, puis appliquer la configuration dans l'indexeur :
   ```bash
   docker exec -it single-node-wazuh.indexer-1 bash
   export INSTALLATION_DIR=/usr/share/wazuh-indexer
   export CONFIG_DIR=$INSTALLATION_DIR/config
   CACERT=$CONFIG_DIR/certs/root-ca.pem
   KEY=$CONFIG_DIR/certs/admin-key.pem
   CERT=$CONFIG_DIR/certs/admin.pem
   export JAVA_HOME=/usr/share/wazuh-indexer/jdk
   bash /usr/share/wazuh-indexer/plugins/opensearch-security/tools/securityadmin.sh -cd $CONFIG_DIR/opensearch-security/ -nhnv -cacert $CACERT -cert $CERT -key $KEY -p 9200 -icl
   exit
   ```
   Résultat attendu : `Done with success`.
6. Vérifier que le manager écrit toujours dans l'indexeur :
   ```bash
   docker exec single-node-wazuh.manager-1 filebeat test output   # tout en OK
   ```

> Éviter `"`, `'`, `$`, `\` et `&` dans le mot de passe.

---

## 6. Dépannage rapide

| Symptôme | Cause / solution |
|---|---|
| `no space left on device` | `df -h /home` ; nettoyer avec `docker builder prune -f` et `docker image prune -f` |
| L'indexeur redémarre en boucle | `sysctl vm.max_map_count` doit valoir 262144 |
| `network single-node_default not found` | Le SIEM n'est pas démarré : le lancer avant le lab |
| `docker compose down` : *Resource is still in use* | Normal, les agents du lab utilisent le réseau du SIEM |
| Agent absent du dashboard | Attendre 1 à 2 minutes après le démarrage |
| Une alerte ne se déclenche pas | Tester la ligne de journal avec `wazuh-logtest` |

---

## 7. À faire

- [ ] Changer le mot de passe de l'API Wazuh (`wazuh-wui`)
- [ ] Ajouter une sauvegarde chiffrée de la base, avec test de restauration
- [ ] Ajouter de la redondance (réplica PostgreSQL)
- [ ] Chiffrement : disque de la VM, TLS entre WAF, API et base
- [ ] Corriger le PDF de spécification (chemin des règles, vulnérabilités, ports)

---

## Secrets

Ne jamais versionner `lab/.env` ni `lab/secrets/` (déjà dans `.gitignore`). Aucun mot de passe ne doit apparaître dans ce dépôt.
