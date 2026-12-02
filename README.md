[README.md](https://github.com/user-attachments/files/35769524/README.md)
# Démo SOC StartupMed : architecture par zones

Une maquette de l'architecture StartupMed (plateforme de téléconsultation, données de santé fictives) : 5 zones de sécurité, un WAF, une API avec une base de patients, un bastion d'administration, un attaquant, et un SIEM Wazuh qui détecte 5 attaques mappées sur MITRE ATT&CK.

> Déployé et testé sur une VM **Debian 12** (VMware Workstation), avec Docker Engine.
> Documents complémentaires : [RECAP_LAB.md](RECAP_LAB.md) (installation, accès, historique) et [GUIDE_DEMO.md](GUIDE_DEMO.md) (chaque composant en détail, déroulé de démo).

## 1. Ce que la maquette représente

| Zone | Réseau Docker | Conteneurs | Rôle | Équivalent AWS (architecture cible) |
|---|---|---|---|---|
| Internet | `internet` | `attacker` | L'attaquant. N'atteint StartupMed que par les ports publiés | Internet |
| DMZ | `dmz` | `waf` (nginx + ModSecurity + OWASP CRS) | Seul point d'entrée web. Filtre et bloque | AWS WAF + API Gateway |
| APP | `app` | `api` (API StartupMed) | Téléconsultation, journal d'audit des accès | Sous-réseau privé applicatif |
| DATA | `data` (sans Internet) | `postgres` | 200 patients fictifs, compte applicatif en lecture seule | Base chiffrée en sous-réseau privé |
| ADMIN | `admin` | `bastion` (SSH par clé) | Seule voie d'administration | Bastion / Session Manager |
| SOC | `single-node_default` | Wazuh + 3 agents (`dmz-waf`, `app-api`, `admin-bastion`) | Détection et alertes | Sous-réseau SOC dédié |

**Comment le cloisonnement est réalisé.** Deux réseaux Docker différents ne communiquent pas. Un conteneur relié à deux réseaux matérialise donc un flux autorisé. Tout flux absent est impossible (*Default Deny*).

| Flux autorisé | Comment |
|---|---|
| Internet → DMZ (port 8080) | Port publié du WAF |
| DMZ → APP (port 5000) | `waf` est relié à `dmz` et `app` |
| APP → DATA (port 5432) | `api` est relié à `app` et `data` |
| Internet → ADMIN (port 2222, simule l'entrée VPN) | Port publié du bastion |
| ADMIN → APP et DATA | `bastion` est relié à `admin`, `app` et `data` |
| Zones → SOC | Les agents lisent les journaux dans des volumes partagés ; seuls les agents sont sur le réseau du SOC |

**Interdits et vérifiés par le scénario 4** : DMZ → DATA, Internet → APP en direct, DATA → Internet.

**Le SOC est isolé** : aucun port de Wazuh n'est publié sur l'hôte, sauf le dashboard, et uniquement sur `127.0.0.1`.

## 2. Les scénarios

| # | Script | Attaque | Zone touchée | Alerte attendue | ATT&CK |
|---|---|---|---|---|---|
| 1 | `01-bruteforce-api.sh` | 10 mauvais mots de passe sur un compte médecin | APP (via le WAF) | 100102, niveau 12 | T1110 |
| 2 | `02-sqli-waf.sh` | Injection SQL avec un compte volé, **bloquée par le WAF** (403) | DMZ | 100110 (niveau 10) et 100112 | T1190 |
| 3 | `03-persistence.sh` | Tâche planifiée déposée sur le bastion | ADMIN | 100200, niveau 12 | T1053.003 |
| 4 | `04-segmentation.sh` | Test des flux autorisés et interdits | Toutes | Tableau « conforme / non conforme » (pas d'alerte) | — |
| 5 | `05-bruteforce-ssh.sh` | Énumération de comptes SSH sur le bastion | ADMIN | Natives 5710 et 5712, puis 100120 | T1110 |
| 6 | `06-exfiltration.sh` | Un compte médecin compromis lit 30 dossiers en quelques secondes | APP | 100105, niveau 12 | T1213 |

**Sélection conseillée pour 10 minutes** (environ 5 minutes de démo) :
1. Scénario 4 : le cloisonnement fonctionne (30 s).
2. Scénario 2 : l'injection est bloquée par le WAF et détectée (1 min 30).
3. Scénario 6 : l'exfiltration par un compte légitime est détectée. C'est la menace la plus parlante pour des données de santé, et le lien avec la notification CNIL sous 72 h (1 min 30).
4. Scénario 1 ou 5, selon le temps restant.

**Option forte : montrer la faille sans le WAF.** L'API contient une faille d'injection volontaire. Pour prouver que le WAF la bloque vraiment :
```bash
cd lab
WAF_MODE=DetectionOnly docker compose up -d waf   # le WAF détecte mais ne bloque plus
../scripts/02-sqli-waf.sh                          # injections -> 200 ; alerte 100111 niveau 14
docker compose up -d waf                           # retour au mode bloquant
```
Message pour le jury : l'application a une faille, le WAF la neutralise, et le SOC voit les deux cas. C'est la défense en profondeur.

**Où regarder dans le dashboard** : menu *Threat Hunting*, filtrez avec `rule.groups:soc-demo` ou avec l'identifiant de règle indiqué à la fin de chaque script.

## 3. Prérequis

- VM Linux (Debian 12 utilisée) : 4 vCPU, 12 Go de RAM, 30 Go de disque.
- Docker Engine avec Docker Compose **2.24 ou plus récent**, Git, `ssh-keygen`, `sudo`.
- Connexion Internet pour télécharger les images et construire les conteneurs.
- Ports libres sur la VM : 443 (dashboard, local uniquement), 8080 (WAF), 2222 (bastion).

**Espace disque** : Docker a besoin d'environ 7 Go une fois le lab en place. Si `/var` est une petite partition, déplacez le stockage de Docker dans `/etc/docker/daemon.json` :
```json
{
  "data-root": "/home/docker",
  "features": { "containerd-snapshotter": false }
}
```

**Détection de vulnérabilités de Wazuh** : désactivée dans `wazuh-docker/single-node/config/wazuh_cluster/wazuh_manager.conf`. Elle n'est pas utilisée par la démo et télécharge plus de 15 Go.

## 4. Démarrage

```bash
chmod +x setup.sh scripts/*.sh
./setup.sh
```
Comptez 10 à 15 minutes la première fois (téléchargement des images, construction de l'API, du bastion et de l'attaquant).

`setup.sh` génère dans `lab/.env` des mots de passe aléatoires (base de données, compte applicatif, compte médecin de démo) et une clé SSH d'administrateur dans `lab/secrets/`. Ces fichiers ne doivent jamais être partagés.

Ensuite, depuis le poste de travail :
- **Dashboard Wazuh** : ouvrez un tunnel `ssh -L 8443:127.0.0.1:443 user@<IP_VM>`, puis https://localhost:8443 (compte `admin`). Acceptez le certificat auto-signé.
- **API via le WAF** : http://<IP_VM>:8080/

**Connexion légitime au bastion** (pour montrer la bonne pratique), depuis la VM :
```bash
ssh -i lab/secrets/admin_ed25519 -p 2222 admin-ops@localhost
```
La bannière d'avertissement s'affiche ; seule la clé est acceptée, jamais un mot de passe.

**Redémarrage** : les conteneurs repartent seuls au démarrage de la VM. Après un arrêt manuel, démarrez toujours le SIEM avant le lab (voir [RECAP_LAB.md](RECAP_LAB.md)).

## 5. Avant la présentation

```bash
./scripts/00-check.sh
```
Uniquement des `[OK]` attendus, dont les trois agents actifs. Entre deux répétitions : `./scripts/reset.sh`, puis attendez une à deux minutes.

Pour afficher la carte des zones (réseaux, adresses, conteneurs de chaque zone et passages entre zones) : `./scripts/zones.sh`.

**Enregistrez une vidéo de secours** d'une exécution complète.

## 6. Dépannage

| Symptôme | Cause probable | Action |
|---|---|---|
| L'indexeur redémarre en boucle | `vm.max_map_count` trop bas | `sysctl vm.max_map_count` doit valoir 262144 (rendu permanent par `setup.sh`) |
| `no space left on device` | Partition pleine | `df -h` ; voir « Espace disque » en section 3 ; `docker builder prune -f` |
| `network single-node_default not found` | Le SIEM n'est pas démarré | Relancez `./setup.sh` ; vérifiez avec `docker network ls` |
| `docker compose down` du SIEM : *Resource is still in use* | Les agents du lab utilisent le réseau du SIEM | Normal, sans conséquence |
| `Lancer setup.sh pour générer lab/.env` | Lab lancé sans `setup.sh` | Lancez `./setup.sh` |
| Le WAF redémarre en boucle | API pas encore prête, ou droits sur le volume de journaux | `docker compose -f lab/docker-compose.yml logs waf` |
| Les injections passent (HTTP 200) | WAF en mode `DetectionOnly` | `cd lab && docker compose up -d waf` |
| Agent absent du dashboard | Enrôlement non terminé | Attendez 2 minutes ; `docker compose -f lab/docker-compose.yml logs agent-app` |
| Pas d'alerte 100102 / 100105 | Journal d'audit non lu ou règles non chargées | `docker compose -f lab/docker-compose.yml exec api tail /var/log/startupmed/audit.log`, puis relancez `./setup.sh` (recharge les règles) |
| Pas d'alerte SSH | Format du journal du bastion | `docker compose -f lab/docker-compose.yml exec bastion tail /var/log/bastion/auth.log` : les lignes doivent contenir `sshd[...]: Invalid user` |
| Une alerte ne se déclenche pas | Règle ou décodage | Testez la ligne de journal avec `docker exec -it single-node-wazuh.manager-1 /var/ossec/bin/wazuh-logtest` |
| Erreur de connexion de l'API à la base après un nouveau `.env` | Ancien volume de base, créé avec d'autres mots de passe | Réinitialisation complète (section 8) |

## 7. Limites assumées (à présenter comme évolutions)

- **Pas de chiffrement entre les services internes** (WAF → API, API → base). L'architecture cible prévoit TLS partout.
- **Pas de journal de pare-feu** : le cloisonnement est prouvé par le scénario 4, mais un flux refusé ne génère pas d'alerte. En production, les journaux du pare-feu (ou des *VPC Flow Logs*) iraient au SIEM.
- **Pas d'identité centralisée ni de MFA** (Keycloak), ni de **blocage automatique** des IP.
- **Pas de sauvegarde ni de redondance** : SIEM en nœud unique, base sans réplica.
- **Mot de passe de l'API Wazuh** (`wazuh-wui`) encore par défaut. Celui du compte `admin` du dashboard a été changé.
- **Sessions de l'API en mémoire** et faille d'injection **volontaire** : code de démonstration uniquement.
- Toutes les données sont **fictives**.

## 8. Arrêt et réinitialisation complète

Arrêt simple (les données sont conservées) :
```bash
cd lab && docker compose stop && cd ../wazuh-docker/single-node && docker compose stop
```

Réinitialisation complète :
```bash
cd lab && docker compose down -v && cd ../wazuh-docker/single-node && docker compose down -v
```
Supprime toutes les données (alertes, base de patients). Supprimez aussi `lab/.env` pour régénérer les mots de passe au prochain `./setup.sh`.

## 9. Validation

1. `./setup.sh` se termine sans erreur ; `./scripts/00-check.sh` n'affiche que des `[OK]`.
2. Scénario 4 : les quatre lignes sont « conforme ».
3. Scénario 2 : recherche normale 200, injections 403, alertes 100110 et 100112.
4. Scénarios 1, 5 et 6 : alertes 100102, 100120 et 100105.
5. Scénario 3 : alerte 100200 en quelques secondes.

## 10. Corrections apportées au projet d'origine

- **Règles StartupMed réellement chargées** : `local_rules.xml` est monté dans `/wazuh-config-mount/etc/rules/`. L'ancien chemin (`/wazuh-mount-point/...`) n'est pas lu par l'image du manager Wazuh 4.14.11.
- **SOC isolé pour de vrai** : les ports 1514, 1515, 514/udp, 9200 et 55000 ne sont plus publiés, et le dashboard n'écoute que sur `127.0.0.1`. Avant, le conteneur `attacker` pouvait joindre l'API Wazuh et l'indexeur via `host.docker.internal`.
- **`vm.max_map_count`** rendu permanent (`/etc/sysctl.d/99-wazuh.conf`).
- **Détection de vulnérabilités** désactivée, et **mot de passe `admin`** de Wazuh changé.
