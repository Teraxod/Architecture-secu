[README.md](https://github.com/user-attachments/files/35768283/README.md)
# Démo SOC StartupMed : architecture par zones

Une maquette de l'architecture StartupMed (plateforme de téléconsultation, données de santé fictives) : 5 zones de sécurité, un WAF, une API avec une base de patients, un bastion d'administration, un attaquant, et un SIEM Wazuh qui détecte 5 attaques mappées sur MITRE ATT&CK.

> **Ce qui a été testé et ce qui ne l'a pas été.**
> Testé : l'API et le script d'initialisation de la base, de bout en bout, avec PostgreSQL 16 (connexion, recherche, faille d'injection, droits en lecture seule, journal d'audit au format Wazuh), la logique du test de cloisonnement, et la validité du fichier Compose (`docker compose config`).
> **Non testé** : le lancement réel des conteneurs, le WAF, les règles et décodeurs Wazuh, le bastion et les agents. Suivez la section *Validation* avant la présentation.

## 1. Ce que la maquette représente

| Zone | Réseau Docker | Conteneurs | Rôle | Équivalent AWS (architecture cible) |
|---|---|---|---|---|
| Internet | `internet` | `attacker` | L'attaquant. N'atteint StartupMed que par les ports publiés | Internet |
| DMZ | `dmz` | `waf` (nginx + ModSecurity + OWASP CRS) | Seul point d'entrée web. Filtre et bloque | AWS WAF + API Gateway |
| APP | `app` | `api` (API StartupMed) | Téléconsultation, journal d'audit des accès | Sous-réseau privé applicatif |
| DATA | `data` (sans Internet) | `postgres` | 200 patients fictifs, compte applicatif en lecture seule | Base chiffrée en sous-réseau privé |
| ADMIN | `admin` | `bastion` (SSH par clé) | Seule voie d'administration | Bastion / Session Manager |
| SOC | `single-node_default` | Wazuh + 3 agents (`dmz-waf`, `app-api`, `admin-bastion`) | Détection et alertes | Sous-réseau SOC dédié |

**Comment le cloisonnement est réalisé.** Docker n'a pas de pare-feu entre ses réseaux, et deux réseaux différents ne communiquent pas. Un conteneur relié à deux réseaux matérialise donc un flux autorisé. Tout flux absent est impossible (*Default Deny*).

| Flux autorisé | Comment |
|---|---|
| Internet → DMZ (port 8080) | Port publié du WAF |
| DMZ → APP (port 5000) | `waf` est relié à `dmz` et `app` |
| APP → DATA (port 5432) | `api` est relié à `app` et `data` |
| Internet → ADMIN (port 2222, simule l'entrée VPN) | Port publié du bastion |
| ADMIN → APP et DATA | `bastion` est relié à `admin`, `app` et `data` |
| Zones → SOC | Les agents lisent les journaux dans des volumes partagés ; seuls les agents sont sur le réseau du SOC |

**Interdits et vérifiés par le scénario 4** : DMZ → DATA, Internet → APP en direct, DATA → Internet.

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

**Où regarder dans le dashboard** : menu *Threat Hunting* (ou *Security events*), filtrez avec `rule.groups:soc-demo` ou avec l'identifiant de règle indiqué à la fin de chaque script.

## 3. Prérequis

- Docker avec Docker Compose v2, au moins 8 Go de RAM pour Docker.
- Git et `ssh-keygen` (fournis par Git pour Windows).
- Connexion Internet pour télécharger les images et construire les conteneurs.
- Ports libres : 443 (dashboard), 8080 (WAF), 2222 (bastion), 1514, 1515, 514/udp, 9200, 55000 (Wazuh).

### Windows (Docker Desktop + Git Bash)

1. Lancez Docker Desktop et attendez que le moteur soit démarré.
2. Dans **PowerShell**, fixez le paramètre de l'indexeur (à refaire après un redémarrage du PC) :
   ```powershell
   wsl -d docker-desktop sysctl -w vm.max_map_count=262144
   ```
   Si la distribution n'existe pas, listez-les avec `wsl -l -v`.
3. Décompressez l'archive, ouvrez **Git Bash** dans le dossier `startupmed-soc-demo`, puis lancez `./setup.sh`.

Les scripts définissent `MSYS_NO_PATHCONV=1` : sans cela, Git Bash transforme les chemins Linux (`/var/log/...`) en chemins Windows. N'ouvrez pas les fichiers `.sh` dans un éditeur Windows qui convertirait les fins de ligne (le script d'initialisation de la base y est sensible).

## 4. Démarrage

```bash
chmod +x setup.sh scripts/*.sh
./setup.sh
```
Comptez 10 à 15 minutes la première fois (téléchargement des images, construction de l'API, du bastion et de l'attaquant).

`setup.sh` génère dans `lab/.env` des mots de passe aléatoires (base de données, compte applicatif, compte médecin de démo) et une clé SSH d'administrateur dans `lab/secrets/`. Ces fichiers ne doivent jamais être partagés ni versionnés (`.gitignore` fourni).

Ouvrez ensuite :
- **Dashboard Wazuh** : https://localhost (`admin` / `SecretPassword`). Acceptez le certificat auto-signé.
- **API via le WAF** : http://localhost:8080/

**Connexion légitime au bastion** (pour montrer la bonne pratique) :
```bash
ssh -i lab/secrets/admin_ed25519 -p 2222 admin-ops@localhost
```
La bannière d'avertissement s'affiche ; seule la clé est acceptée, jamais un mot de passe.

## 5. Avant la présentation

```bash
./scripts/00-check.sh
```
Uniquement des `[OK]` attendus, dont les trois agents actifs. Entre deux répétitions : `./scripts/reset.sh`, puis attendez une minute.

Pour afficher la carte des zones (réseaux, adresses, conteneurs de chaque zone et passages entre zones) : `./scripts/zones.sh`.

**Enregistrez une vidéo de secours** d'une exécution complète.

## 6. Dépannage

| Symptôme | Cause probable | Action |
|---|---|---|
| L'indexeur redémarre en boucle | `vm.max_map_count` trop bas | Voir la section Windows, ou `sudo sysctl -w vm.max_map_count=262144` sous Linux |
| `network single-node_default not found` | Le SIEM n'est pas démarré | Relancez `./setup.sh` ; vérifiez avec `docker network ls` |
| `Lancer setup.sh pour générer lab/.env` | Lab lancé sans `setup.sh` | Lancez `./setup.sh` |
| Le WAF redémarre en boucle | API pas encore prête, ou droits sur le volume de journaux | `docker compose -f lab/docker-compose.yml logs waf` |
| Les injections passent (HTTP 200) | WAF en mode `DetectionOnly` | `cd lab && docker compose up -d waf` |
| Agent absent du dashboard | Enrôlement non terminé | Attendez 2 minutes ; `docker compose -f lab/docker-compose.yml logs agent-app` |
| Pas d'alerte 100102 / 100105 | Journal d'audit non lu ou règles non chargées | `docker compose -f lab/docker-compose.yml exec api tail /var/log/startupmed/audit.log`, puis relancez `./setup.sh` (recharge les règles) |
| Pas d'alerte SSH | Format du journal du bastion | `docker compose -f lab/docker-compose.yml exec bastion tail /var/log/bastion/auth.log` : les lignes doivent contenir `sshd[...]: Invalid user` |
| Erreur de connexion de l'API à la base après un nouveau `.env` | Ancien volume de base, créé avec d'autres mots de passe | Réinitialisation complète (section 8) |

## 7. Limites assumées (à présenter comme évolutions)

- **Pas de chiffrement entre les services internes** (WAF → API, API → base). L'architecture cible prévoit TLS partout.
- **Pas de journal de pare-feu** : le cloisonnement est prouvé par le scénario 4, mais un flux refusé ne génère pas d'alerte. En production, les journaux du pare-feu (ou des *VPC Flow Logs*) iraient au SIEM.
- **Pas d'identité centralisée ni de MFA** (Keycloak), ni de **blocage automatique** des IP.
- **Mot de passe par défaut du dashboard Wazuh** : à changer avant toute mise en production.
- **Sessions de l'API en mémoire** et faille d'injection **volontaire** : code de démonstration uniquement.
- Toutes les données sont **fictives**.

## 8. Arrêt et réinitialisation complète

```bash
cd lab && docker compose down -v && cd ../wazuh-docker/single-node && docker compose down -v
```
Supprime toutes les données (alertes, base de patients). Supprimez aussi `lab/.env` pour régénérer les mots de passe au prochain `./setup.sh`.

## 9. Validation (à faire sur votre PC)

1. `./setup.sh` se termine sans erreur ; `./scripts/00-check.sh` n'affiche que des `[OK]`.
2. Scénario 4 : les quatre lignes sont « conforme ».
3. Scénario 2 : recherche normale 200, injections 403, alertes 100110 et 100112.
4. Scénarios 1, 5 et 6 : alertes 100102, 100120 et 100105.
5. Scénario 3 : alerte 100200 en quelques secondes.

Si une étape échoue, envoyez la sortie de la commande concernée.
