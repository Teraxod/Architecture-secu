[DEMO_SCENARIO.md](https://github.com/user-attachments/files/35908894/DEMO_SCENARIO.md)
# Scénario de démonstration – « Une journée chez StartupMed »

Démonstration d'environ **10 minutes**, racontée comme une histoire en 4 actes, avec 4 acteurs placés là où ils seraient en vrai.

> **Le message à faire passer :** personne ne touche directement aux serveurs. Les médecins passent par le WAF, les administrateurs par le bastion, et le SOC voit tout.

Remplacer `<IP_VM>` par l'adresse de la VM (`ip -br a`).

---

## Les acteurs et leurs fenêtres

| Fenêtre | Acteur | Où | En vrai |
|---|---|---|---|
| **Navigateur** : dashboard Wazuh | **L'analyste SOC** | Windows, par le tunnel SSH | Son poste au SOC |
| **PowerShell 1** | **Le médecin** (Dr Marc) | Windows, par le WAF (port 8080) | Son PC, par Internet |
| **PowerShell 2** : session SSH sur le bastion | **L'administrateur** | Windows, par le bastion (port 2222) | Son PC, par le VPN puis le bastion |
| **Terminal SSH sur la VM** | **La régie** | `~/startupmed-soc-demo` | N'existe pas : c'est l'outil de démo |

La régie sert uniquement à lancer les scénarios. Présentez-la comme telle : « je déclenche l'attaque depuis la régie ».

Disposition conseillée : le dashboard en grand, les trois terminaux empilés à côté. Police agrandie partout (Ctrl + molette).

---

## Préparation

### Une seule fois : Marc remplace le Dr Martin

Le médecin de la démo est **Marc** (`marcd@startupmed.com`), à la place du compte d'origine `dr.martin@startupmed.example`. Dans la VM, en root :

```bash
cd ~/startupmed-soc-demo/lab

# 1. Le compte de Marc doit exister en base (erreur de doublon sans conséquence s'il existe déjà)
docker compose exec postgres psql -U startupmed_admin -d startupmed -c \
"INSERT INTO medecins (email, nom, password_hash) VALUES ('marcd@startupmed.com', 'Dr Marc', crypt('<mot de passe de Marc>', gen_salt('bf')));"

# 2. L'attaquant « vole » le compte de Marc (scénarios 1, 2 et 6)
cat > docker-compose.override.yml <<'EOF2'
services:
  attacker:
    environment:
      STOLEN_EMAIL: marcd@startupmed.com
      STOLEN_PASSWORD: '<mot de passe de Marc>'
EOF2
docker compose up -d attacker
docker compose exec attacker env | grep STOLEN
```

À refaire après une réinitialisation complète (`down -v`) ou une réinstallation : le compte de Marc disparaît alors de la base.

### La veille
- [ ] Répétition complète, chronométrée.
- [ ] **Vidéo de secours** de cette répétition.
- [ ] Vérifier que la clé `admin_ed25519` est sur le PC de démo, et que la connexion au bastion fonctionne.

### 30 minutes avant

**1. Régie** (terminal SSH sur la VM, en root) :
```bash
cd ~/startupmed-soc-demo
./scripts/00-check.sh          # uniquement des [OK]
./scripts/reset.sh             # remet la démo à zéro
grep POSTGRES_PASSWORD lab/.env       # noter le mot de passe administrateur de la base
clear
```
Attendre 2 minutes après le reset.

**2. Tunnel du dashboard** (une fenêtre PowerShell à part, réduite) :
```powershell
ssh -L 8443:127.0.0.1:443 user@<IP_VM>
```

**3. Dashboard** : https://localhost:8443 → *Threat Hunting* → onglet *Events*, période **Last 15 minutes**. Ajouter les colonnes `rule.id`, `rule.level`, `rule.description`, `agent.name`.

**4. Le médecin** (PowerShell 1), préparer les variables :
```powershell
$IP  = "<IP_VM>"
$mdp = "<mot de passe de Marc>"
clear
```

**5. L'administrateur** (PowerShell 2), dans le dossier de la clé :
```powershell
ssh -i admin_ed25519 -p 2222 admin-ops@<IP_VM>
```
Vérifier que la connexion marche, puis `exit` et `clear` : on se reconnectera pendant la démo.

---

## Acte 1 – Une journée normale (3 min)

> *« StartupMed héberge des données de santé. Voici comment on y accède normalement. »*

### Le médecin consulte un dossier — PowerShell 1

> *« Le Dr Marc se connecte depuis son cabinet. Il passe par le seul point d'entrée web : le WAF. »*

```powershell
$body  = @{ email = "marcd@startupmed.com"; password = $mdp } | ConvertTo-Json
$login = Invoke-RestMethod -Method Post -Uri "http://$($IP):8080/api/login" -ContentType "application/json" -Body $body
$h     = @{ Authorization = "Bearer $($login.token)" }

Invoke-RestMethod -Uri "http://$($IP):8080/api/patients/12" -Headers $h
```
Le dossier du patient s'affiche.

### L'administrateur vérifie la base — PowerShell 2

> *« L'administrateur, en télétravail, ne peut pas joindre la base directement. Il passe par le bastion, avec sa clé. »*

```powershell
ssh -i admin_ed25519 -p 2222 admin-ops@<IP_VM>
```
La bannière d'avertissement s'affiche. Puis, sur le bastion :
```bash
psql -h postgres -U startupmed_admin -d startupmed -c "SELECT count(*) AS patients FROM patients;"
```
(saisir le mot de passe `POSTGRES_PASSWORD`)

> *« Deux authentifications : la clé pour le bastion, le mot de passe pour la base. »*

Rester connecté au bastion pour l'acte 2.

### L'analyste montre la traçabilité — dashboard

> *« Côté SOC, chaque accès est tracé, nominativement. »*

Filtre :
```
rule.id:(100103 or 100104 or 5715)
```
**Refresh**. Montrer :
- **100103** : la connexion du Dr Marc ;
- **100104** : la consultation, avec `data.srcuser` (qui) et `data.patient_id` (quel dossier) ;
- **5715** (agent `admin-bastion`) : la connexion de l'administrateur au bastion.

> *« C'est l'exigence HDS de traçabilité : qui a consulté quelle donnée de santé, quand, et depuis où. »*

---

## Acte 2 – Le cloisonnement (2 min)

> *« L'infrastructure est découpée en zones. Seuls les flux prévus passent. »*

### La preuve automatique — régie

```bash
./scripts/04-segmentation.sh
```
Les 4 lignes sont « conforme ».

> *« Le WAF, exposé sur Internet, ne peut pas joindre la base. Internet ne peut pas joindre l'API sans passer par le WAF. »*

### Ce que voit l'administrateur — PowerShell 2 (sur le bastion)

```bash
for cible in postgres:5432 api:5000 waf:8080 wazuh.manager:1514 wazuh.indexer:9200 wazuh.dashboard:5601; do
  h=${cible%:*}; p=${cible#*:}
  if timeout 2 bash -c "</dev/tcp/$h/$p" 2>/dev/null; then echo "OUVERT  $cible"; else echo "BLOQUÉ  $cible"; fi
done
exit
```

> *« Le bastion atteint ce qu'il doit administrer : la base, l'API, le WAF. Mais pas le SOC. Même un administrateur compromis ne peut pas effacer ses traces. »*

---

## Acte 3 – Les attaques (4 min)

> *« Un attaquant a volé les identifiants du Dr Marc, par hameçonnage par exemple. »*

### L'injection SQL — régie

```bash
./scripts/02-sqli-waf.sh
```
La recherche normale répond 200, les injections répondent **403** : bloquées.

**Dashboard**, filtre :
```
rule.id:(100110 or 100112)
```
Ouvrir une alerte **100110** (loupe à gauche) et montrer :
- `rule.level` : 10 ;
- `rule.mitre.technique` : *Exploit Public-Facing Application* (T1190) ;
- `full_log` : la requête avec l'injection, et le code 403.

> *« L'API contient une faille volontaire. Le WAF la neutralise, et le SOC voit la tentative. »*

### L'exfiltration — régie

> *« L'attaquant change de tactique : avec le compte volé, il n'a pas besoin de faille. Il lit simplement les dossiers, un par un. »*

```bash
./scripts/06-exfiltration.sh
```
30 dossiers lus en quelques secondes.

**Dashboard**, filtre :
```
rule.id:100105
```
Ouvrir l'alerte et montrer :
- `rule.level` : 12 ;
- `data.srcuser` : le **même compte** que le Dr Marc à l'acte 1 ;
- `rule.description` : 20 dossiers en moins de 60 secondes ;
- `rule.mitre.technique` : *Data from Information Repositories* (T1213).

> *« Le WAF ne peut rien faire : les requêtes sont légitimes. C'est le comportement qui est anormal. Le Dr Marc a consulté un dossier ce matin ; ce compte vient d'en lire trente en dix secondes. C'est la menace la plus sérieuse pour des données de santé, et elle déclenche l'obligation de notifier la CNIL sous 72 heures. »*

---

## Acte 4 – La conclusion (1 min)

**Dashboard** → menu *MITRE ATT&CK* : les attaques de la démo classées par technique.

> *« Récapitulons :*
> - *chaque accès légitime est tracé, nominativement : c'est la traçabilité HDS ;*
> - *chaque attaque est détectée et classée MITRE ATT&CK ;*
> - *le cloisonnement limite ce qu'un attaquant peut atteindre ;*
> - *personne ne touche directement aux serveurs : les médecins passent par le WAF, les administrateurs par le bastion, et le SOC voit tout. »*

---

## Options si vous avez du temps

| Option | Commande (régie) | Ce qu'elle montre |
|---|---|---|
| **Le WAF désactivé** | `cd lab && WAF_MODE=DetectionOnly docker compose up -d waf && cd ..`, puis `./scripts/02-sqli-waf.sh`, puis `cd lab && docker compose up -d waf && cd ..` | Les injections passent (200) : alerte **100111, niveau 14**. Défense en profondeur |
| **Force brute SSH** | `./scripts/05-bruteforce-ssh.sh` | Le bastion est attaqué : **100120** |
| **Persistance** | `./scripts/03-persistence.sh` | Une tâche planifiée est déposée sur le bastion : **100200** en quelques secondes, visible dans *File Integrity Monitoring* |

---

## Si quelque chose ne marche pas

| Problème | Réaction |
|---|---|
| Une alerte n'apparaît pas | **Refresh**, vérifier la période. Attendre 30 secondes : l'agent envoie par lots |
| Le dashboard est lent | Régie : `docker exec single-node-wazuh.manager-1 tail -f /var/ossec/logs/alerts/alerts.json` |
| La connexion du médecin échoue | Vérifier `$mdp` et `$IP` ; un `reset.sh` après la connexion invalide le jeton : se reconnecter |
| Le bastion refuse la connexion | `ssh-keygen -R "[<IP_VM>]:2222"` si l'empreinte a changé |
| Rien ne marche | Passer la **vidéo de secours** |

---

## Questions probables du jury

| Question | Réponse courte |
|---|---|
| *Pourquoi ne pas bloquer l'attaquant automatiquement ?* | C'est l'évolution suivante : la réponse active de Wazuh peut bloquer une IP. Ici, on démontre la détection |
| *La connexion de l'administrateur à la base est-elle tracée ?* | Sa connexion au bastion, oui. Ses requêtes SQL, pas encore : en production, on activerait l'audit de PostgreSQL (pgAudit) et on l'enverrait au SOC |
| *Que manque-t-il pour être conforme HDS ?* | Chiffrement des flux internes (TLS), MFA, sauvegardes chiffrées testées, redondance, contrôle d'accès par patient |
| *Pourquoi le bastion voit-il tous les ports de la base ?* | Limite du lab : Docker isole par réseau, pas par port. En production, un pare-feu ne laisserait passer que le 5432 |
| *Comment avez-vous lancé les attaques ?* | Depuis la régie, qui pilote un conteneur placé dans la zone Internet : il n'atteint StartupMed que par les ports publics, comme un vrai attaquant |
| *Pourquoi un WAF si le code peut être corrigé ?* | Défense en profondeur : le code peut avoir des failles inconnues. Le WAF est une barrière de plus, et le SOC surveille les deux |
| *Les données sont-elles réelles ?* | Non, entièrement fictives (préfixe `FICTIF-` sur les numéros de sécurité sociale) |

---

## Après la démo

```bash
./scripts/reset.sh
```
