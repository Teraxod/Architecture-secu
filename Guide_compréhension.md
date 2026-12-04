[GUIDE_DEMO.md](https://github.com/user-attachments/files/35769199/GUIDE_DEMO.md)
# Guide des composants – Lab SOC StartupMed

Ce guide explique chaque élément du lab : à quoi il sert, ce qu'on peut en faire, et où trouver ce qu'on cherche pendant une démonstration.

Toutes les commandes se lancent **dans la VM, en root**. Les commandes `docker compose` du lab se lancent depuis `~/startupmed-soc-demo/lab`.

---

## 1. Le principe en une image

```
                    ATTAQUE                                   DÉTECTION
 attacker ──► waf ──► api ──► postgres
 (Internet)  (DMZ)   (APP)    (DATA)
               │       │
               ▼       ▼
          journaux du  journal d'audit       ┌──────────────────────────┐
          WAF          de l'API              │ SOC                      │
               │       │                     │                          │
               ▼       ▼                     │ agents ──► manager       │
          agent-dmz  agent-app  ───────────► │            │ (règles)    │
                                             │            ▼             │
 bastion ──► journal SSH + /etc/cron.d       │         indexer          │
 (ADMIN)          │                          │            │ (stockage)  │
                  ▼                          │            ▼             │
             agent-admin  ─────────────────► │        dashboard         │
                                             └──────────────────────────┘
```

1. Une attaque part de l'attaquant et traverse les zones.
2. Chaque composant écrit ce qu'il voit dans un **journal**.
3. Un **agent Wazuh** par zone lit ces journaux et les envoie au **manager**.
4. Le manager applique les **règles** : si un événement correspond, il crée une **alerte**.
5. L'alerte est stockée dans l'**indexeur** et affichée dans le **dashboard**.

Les agents lisent les journaux dans des dossiers partagés : ils ne sont branchés sur aucune zone, ce qui garde le SOC isolé.

---

## 2. Les conteneurs

12 conteneurs au total : 3 pour le SIEM, 9 pour le lab (dont un qui s'arrête tout seul).

### Le SIEM Wazuh (dossier `wazuh-docker/single-node`)

#### `wazuh.manager` : le cerveau

- **Rôle** : reçoit les journaux des agents, les décode, applique les règles et produit les alertes.
- **Accès** : `docker exec -it single-node-wazuh.manager-1 bash`
- **Ce qu'on peut faire** :
  ```bash
  # Liste des agents et leur état
  docker exec single-node-wazuh.manager-1 /var/ossec/bin/agent_control -l

  # Voir les alertes arriver en direct (utile en secours si le dashboard rame)
  docker exec single-node-wazuh.manager-1 tail -f /var/ossec/logs/alerts/alerts.json

  # Tester une ligne de journal contre les règles
  docker exec -it single-node-wazuh.manager-1 /var/ossec/bin/wazuh-logtest
  ```
- **Fichiers importants dans le conteneur** : `/var/ossec/etc/rules/local_rules.xml` (nos règles), `/var/ossec/etc/ossec.conf` (configuration), `/var/ossec/logs/alerts/` (alertes).

#### `wazuh.indexer` : la mémoire

- **Rôle** : base de données (OpenSearch) qui stocke toutes les alertes pour les rechercher.
- **Accès** : aucun besoin d'y aller, sauf pour changer un mot de passe (`securityadmin.sh`).

#### `wazuh.dashboard` : l'écran

- **Rôle** : l'interface web pour consulter les alertes.
- **Accès** : https://localhost:8443 via le tunnel SSH, compte `admin`.
- **Où regarder** (menu ☰ en haut à gauche) :

| Je veux voir… | Où |
|---|---|
| Les alertes | *Threat Hunting* → onglet *Events*, filtre `rule.groups:soc-demo` |
| Une alerte précise | Même endroit, filtre `rule.id:100105` |
| Les alertes classées par technique d'attaque | *MITRE ATT&CK* |
| Les agents et leur état | *Agents management* → *Summary* |
| Les modifications de fichiers (scénario 3) | *File Integrity Monitoring* |
| Le détail d'une alerte | Cliquer sur la flèche à gauche de la ligne : tous les champs (IP, utilisateur, ligne de journal d'origine) |

### Le lab (dossier `lab`)

#### `logs-init` : la préparation

- **Rôle** : donne les bons droits aux dossiers de journaux, puis s'arrête.
- Il apparaît « Exited (0) » : **c'est normal**.

#### `postgres` : la base patients (zone DATA)

- **Rôle** : contient 200 patients fictifs et le compte du médecin de démo.
- **Sécurité** : aucun accès Internet ; l'API utilise un compte **en lecture seule** ; les mots de passe des médecins sont stockés en empreinte bcrypt, jamais en clair.
- **Accès** :
  ```bash
  docker compose exec postgres psql -U startupmed_admin -d startupmed
  ```
  Puis par exemple :
  ```sql
  \dt                                        -- les tables : medecins, patients
  SELECT count(*) FROM patients;             -- 200
  SELECT * FROM patients LIMIT 5;            -- des données fictives
  SELECT email, password_hash FROM medecins; -- empreinte, pas de mot de passe en clair
  \du                                        -- les comptes et leurs droits
  \q
  ```

#### `api` : l'application de téléconsultation (zone APP)

- **Rôle** : l'API utilisée par les médecins. Elle n'est **jamais exposée** directement : on passe toujours par le WAF.
- **Les routes** :

| Route | Rôle |
|---|---|
| `GET /health` | Test de vie |
| `POST /api/login` | Connexion d'un médecin (requête paramétrée, sans faille) |
| `GET /api/patients/search?nom=…` | Recherche de patients (**contient la faille d'injection SQL volontaire**) |
| `GET /api/patients/<id>` | Lecture d'un dossier patient (chaque lecture est journalisée) |

- **Son journal d'audit** (traçabilité HDS : qui a consulté quel dossier, depuis quelle IP) :
  ```bash
  docker compose exec api tail -f /var/log/startupmed/audit.log
  ```
  Événements : `login_failed`, `login_success`, `patient_search`, `patient_search_error`, `patient_record_access`, `patient_record_not_found`, `unauthorized_access`.

#### `waf` : le pare-feu web (zone DMZ)

- **Rôle** : seul point d'entrée web (port 8080). Il filtre chaque requête avec ModSecurity et les règles OWASP CRS, et renvoie `403` en cas d'attaque.
- **Ses journaux** :
  ```bash
  docker compose exec waf tail -f /var/log/waf/access.log         # toutes les requêtes et leur code
  docker compose exec waf tail -f /var/log/waf/modsec_audit.log   # le détail des attaques détectées
  ```
- **Mode bloquant / détection seule** : voir la section 6 (démo forte).

#### `bastion` : l'entrée d'administration (zone ADMIN)

- **Rôle** : seule porte pour administrer (port 2222). Il est relié aux zones ADMIN, APP et DATA.
- **Sécurité** : clé SSH uniquement, `root` interdit, seul `admin-ops` autorisé, 3 essais maximum, bannière d'avertissement, journalisation détaillée.
- **Accès légitime** (depuis Windows) : `ssh -i admin_ed25519 -p 2222 admin-ops@<IP_VM>`
- **Ses journaux** :
  ```bash
  docker compose exec bastion tail -f /var/log/bastion/auth.log
  ```

#### `attacker` : l'attaquant (zone Internet)

- **Rôle** : simule un attaquant sur Internet. Il n'atteint StartupMed que par les ports publics (8080 et 2222), comme un vrai attaquant.
- **Accès** pour des attaques manuelles :
  ```bash
  docker compose exec attacker bash
  curl -s $TARGET_WEB/health
  curl -s "$TARGET_WEB/api/patients/search?nom=Durand"   # 401 : il faut être connecté
  ```
- Il connaît l'e-mail et le mot de passe du médecin de démo (variables `STOLEN_EMAIL` et `STOLEN_PASSWORD`) : il simule un **compte volé**.

#### `agent-dmz`, `agent-app`, `agent-admin` : les capteurs du SOC

| Conteneur | Nom dans Wazuh | Ce qu'il lit |
|---|---|---|
| `agent-dmz` | `dmz-waf` | `access.log` et `modsec_audit.log` du WAF |
| `agent-app` | `app-api` | `audit.log` de l'API |
| `agent-admin` | `admin-bastion` | `auth.log` du bastion + surveillance en temps réel de `/etc/cron.d` |

- Ils lisent les journaux **en lecture seule** et les envoient chiffrés au manager.
- **Vérifier** qu'ils sont actifs : `./scripts/00-check.sh` ou le dashboard (*Agents management*).

---

## 3. Les réseaux et les flux

| # | Flux | Statut | Pourquoi |
|---|---|---|---|
| 1 | Internet → WAF (8080) | Autorisé | Port public du site |
| 2 | WAF → API (5000) | Autorisé | Le WAF transmet les requêtes propres |
| 3 | API → PostgreSQL (5432) | Autorisé | L'application lit la base |
| 4 | Internet → Bastion (2222) | Autorisé | Simule l'entrée VPN d'administration |
| 5 | Bastion → APP et DATA | Autorisé | Administration |
| 6 | Agents → Manager | Autorisé | Envoi des journaux |
| 7 | DMZ → DATA | **Interdit** | Le WAF ne doit jamais toucher la base |
| 8 | Internet → API en direct | **Interdit** | Tout doit passer par le WAF |
| 9 | DATA → Internet | **Interdit** | Pas de fuite de données vers l'extérieur |

```bash
cd ~/startupmed-soc-demo
./scripts/zones.sh            # qui est branché où
./scripts/04-segmentation.sh  # preuve que les flux interdits sont bloqués
```

**Limite à connaître** : à l'intérieur d'un même réseau, tous les ports sont ouverts. En production, un pare-feu filtrerait port par port.

---

## 4. Les règles de détection

Fichier : `wazuh/local_rules.xml`. Elles s'appuient sur les règles natives de Wazuh.

| Règle | Niveau | Ce qu'elle détecte | MITRE |
|---|---|---|---|
| 100100 | 0 | Tout événement de l'API (règle de base, pas d'alerte) | — |
| 100101 | 5 | Un échec de connexion médecin | — |
| **100102** | 12 | **Brute force** : 5 échecs en 60 s depuis la même IP | T1110 |
| 100103 | 3 | Une connexion médecin réussie | — |
| 100104 | 3 | Une consultation de dossier patient (traçabilité HDS) | — |
| **100105** | 12 | **Exfiltration** : 20 dossiers en 60 s par le même compte | T1213 |
| 100106 | 5 | Une recherche en erreur SQL (injection possible) | — |
| **100110** | 10 | **Injection SQL bloquée** par le WAF (code 403) | T1190 |
| **100111** | 14 | **Injection SQL réussie** (WAF désactivé ou contourné) | T1190 |
| 100112 | 8 | Le WAF lui-même a identifié une injection SQL | T1190 |
| **100120** | 12 | **Brute force SSH** sur le bastion | T1110 |
| **100200** | 12 | **Persistance** : tâche planifiée ajoutée sur le bastion | T1053.003 |

Le **niveau** va de 0 à 15 : plus il est haut, plus l'alerte est grave.

---

## 5. Les fichiers du projet

```
startupmed-soc-demo/
├── setup.sh                      Installe et démarre tout (SIEM puis lab)
├── README.md                     Documentation d'origine du projet
├── wazuh/
│   └── local_rules.xml           Nos règles de détection
├── scripts/
│   ├── _common.sh                Fonctions partagées par les scripts (ne se lance pas seul)
│   ├── 00-check.sh               Contrôle que tout tourne
│   ├── 01 à 06-*.sh              Les scénarios d'attaque
│   ├── reset.sh                  Remet la démo à zéro entre deux passages
│   └── zones.sh                  Affiche la carte des zones
├── lab/
│   ├── docker-compose.yml        Définit les 9 services du lab, les zones et les flux
│   ├── .env                      Mots de passe générés (base, compte applicatif, médecin) – SECRET
│   ├── secrets/admin_ed25519     Clé SSH de l'administrateur du bastion – SECRET
│   ├── agents/ossec-*.conf       Configuration des 3 agents : quels journaux lire
│   ├── api/
│   │   ├── app.py                Code de l'API (faille volontaire dans la recherche)
│   │   ├── Dockerfile            Construction de l'image de l'API
│   │   └── requirements.txt      Dépendances Python
│   ├── attacker/
│   │   ├── Dockerfile            Image de l'attaquant (curl, jq, client SSH)
│   │   └── scenarios/*.sh        Les attaques exécutées dans le conteneur
│   ├── bastion/
│   │   ├── Dockerfile            Image du bastion
│   │   ├── sshd_config           Durcissement SSH
│   │   ├── rsyslog.conf          Format des journaux lu par Wazuh
│   │   ├── issue.net             Bannière d'avertissement
│   │   └── entrypoint.sh         Démarrage (installe la clé, lance SSH)
│   └── db/init/01-init.sh        Crée les tables, les 200 patients et le compte en lecture seule
└── wazuh-docker/single-node/     SIEM Wazuh officiel (téléchargé par setup.sh)
    ├── docker-compose.yml        Les 3 conteneurs Wazuh (contient INDEXER_PASSWORD)
    ├── docker-compose.override.yml   Nos ajouts : règles montées, ports fermés
    ├── soc-override/local_rules.xml  Copie de nos règles, montée dans le manager
    └── config/
        ├── wazuh_cluster/wazuh_manager.conf      Config du manager (vulnérabilités désactivées)
        ├── wazuh_indexer/internal_users.yml       Comptes de l'indexeur (empreinte du mot de passe admin)
        └── wazuh_indexer_ssl_certs/               Certificats TLS du SIEM
```

**Fichiers système de la VM** modifiés :

| Fichier | Rôle |
|---|---|
| `/etc/docker/daemon.json` | Stockage Docker dans `/home/docker` |
| `/etc/sysctl.d/99-wazuh.conf` | Réglage noyau exigé par l'indexeur |

**Retrouver un mot de passe du lab** : `cat ~/startupmed-soc-demo/lab/.env`. Le mot de passe du médecin de démo est `DEMO_DOCTOR_PASSWORD`, et son e-mail est `dr.martin@startupmed.example`.

---

## 6. Déroulé de démonstration (environ 10 minutes)

**Avant** : `./scripts/00-check.sh` (tout `[OK]`), dashboard ouvert sur *Threat Hunting* avec le filtre `rule.groups:soc-demo`, un terminal dans `~/startupmed-soc-demo`.

| Étape | Commande | Ce qu'on montre | Message clé |
|---|---|---|---|
| 1. Le cloisonnement | `./scripts/zones.sh` puis `./scripts/04-segmentation.sh` | Le tableau « conforme » | Chaque zone est isolée, seuls les flux prévus passent |
| 2. L'injection SQL | `./scripts/02-sqli-waf.sh` | Recherche normale 200, injections 403, alertes 100110 et 100112 | Le WAF bloque et le SOC voit |
| 3. Démo forte (option) | Voir ci-dessous | Injections 200, alerte 100111 niveau 14 | L'application a une faille, le WAF la neutralise : défense en profondeur |
| 4. L'exfiltration | `./scripts/06-exfiltration.sh` | 30 dossiers lus, alerte 100105 | Un compte légitime volé est le pire cas ; la traçabilité HDS le détecte. Lien RGPD : notification CNIL sous 72 h |
| 5. Brute force | `./scripts/01-bruteforce-api.sh` ou `05-bruteforce-ssh.sh` | Alertes 100102 ou 100120 | Détection par fréquence |
| 6. Persistance | `./scripts/03-persistence.sh` | Alerte 100200 en quelques secondes, et *File Integrity Monitoring* | Le SOC surveille aussi l'intérieur |

**Démo forte (étape 3)** :
```bash
cd ~/startupmed-soc-demo/lab
WAF_MODE=DetectionOnly docker compose up -d waf   # le WAF détecte sans bloquer
../scripts/02-sqli-waf.sh                          # les injections passent (200)
docker compose up -d waf                           # retour au mode bloquant
```

**Entre deux répétitions** : `./scripts/reset.sh`, puis attendre 2 minutes.

**Conseils** :
- Montrer une alerte en détail (flèche à gauche) : IP source, compte utilisé, technique MITRE, ligne de journal d'origine.
- En secours, si le dashboard est lent : `docker exec single-node-wazuh.manager-1 tail -f /var/ossec/logs/alerts/alerts.json`.
- Enregistrer une vidéo d'une démo complète en cas de problème le jour J.

---

## 7. Aide-mémoire « je veux… »

| Je veux… | Commande ou endroit |
|---|---|
| Savoir si tout tourne | `./scripts/00-check.sh` |
| Voir tous les conteneurs | `docker ps -a` |
| Voir les journaux d'un conteneur | `docker compose logs -f waf` (depuis `lab/`) |
| Redémarrer un composant | `docker compose restart api` (depuis `lab/`) |
| Entrer dans un conteneur | `docker compose exec bastion bash` (depuis `lab/`) |
| Voir les alertes | Dashboard → *Threat Hunting* |
| Voir les alertes sans dashboard | `docker exec single-node-wazuh.manager-1 tail -f /var/ossec/logs/alerts/alerts.json` |
| Tester une règle | `wazuh-logtest` dans le manager |
| Modifier une règle | Éditer `wazuh/local_rules.xml`, puis `./setup.sh` |
| Voir les données patients | `docker compose exec postgres psql -U startupmed_admin -d startupmed` |
| Voir qui a consulté quel dossier | `docker compose exec api tail -f /var/log/startupmed/audit.log` |
| Voir les requêtes bloquées | `docker compose exec waf tail -f /var/log/waf/access.log` |
| Retrouver un mot de passe du lab | `cat lab/.env` |
| Vérifier l'espace disque | `df -h /home` et `docker system df` |
