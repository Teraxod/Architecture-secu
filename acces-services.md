[ACCES_SERVICES.md](https://github.com/user-attachments/files/35878945/ACCES_SERVICES.md)
# Accès aux services – Lab SOC StartupMed

Comment se connecter à chaque composant du lab, avec quelques exemples d'utilisation.

- `<IP_VM>` : adresse de la VM (`ip -br a` dans la VM).
- Les commandes `docker compose` se lancent dans la VM, en root, depuis `~/startupmed-soc-demo/lab`.
- `exit` pour sortir d'un conteneur.

Deux façons de « se connecter » :

| Façon | Commande | Usage |
|---|---|---|
| Utiliser le service | navigateur, `curl`, `ssh` | Ce que ferait un utilisateur |
| Entrer dans le conteneur | `docker compose exec <service> bash` | Regarder à l'intérieur (fichiers, journaux, configuration) |

---

## Sommaire

| Service | Zone | Accès utilisateur | Entrer dans le conteneur |
|---|---|---|---|
| [VM](#vm-soc-lab) | — | `ssh user@<IP_VM>` | — |
| [Dashboard Wazuh](#dashboard-wazuh) | SOC | Tunnel SSH + https://localhost:8443 | — |
| [Manager Wazuh](#manager-wazuh) | SOC | — | `docker exec -it single-node-wazuh.manager-1 bash` |
| [Indexeur Wazuh](#indexeur-wazuh) | SOC | — | `docker exec -it single-node-wazuh.indexer-1 bash` |
| [WAF](#waf) | DMZ | http://<IP_VM>:8080 | `docker compose exec waf bash` |
| [API](#api) | APP | Via le WAF uniquement | `docker compose exec api bash` |
| [PostgreSQL](#postgresql) | DATA | — | `docker compose exec postgres psql -U startupmed_admin -d startupmed` |
| [Bastion](#bastion) | ADMIN | `ssh -i admin_ed25519 -p 2222 admin-ops@<IP_VM>` | `docker compose exec bastion bash` |
| [Attaquant](#attaquant) | Internet | — | `docker compose exec attacker bash` |
| [Agents Wazuh](#agents-wazuh) | SOC | — | `docker compose exec agent-app bash` (ou `agent-dmz`, `agent-admin`) |

---

## VM soc-lab

```powershell
ssh user@<IP_VM>      # depuis PowerShell, puis « su - » pour passer root
```
```bash
cd ~/startupmed-soc-demo
./scripts/00-check.sh       # tout doit être [OK]
./scripts/zones.sh          # carte des zones
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

---

## Dashboard Wazuh

L'interface web des alertes. Elle n'écoute que dans la VM, d'où le tunnel.

```powershell
ssh -L 8443:127.0.0.1:443 user@<IP_VM>    # fenêtre à laisser ouverte
```
Puis https://localhost:8443, compte `admin`.

**Exemples**
- *Threat Hunting → Events*, filtre `rule.groups:soc-demo` : toutes les alertes du lab.
- *MITRE ATT&CK* : les alertes classées par technique d'attaque.
- *Agents management* : l'état des 3 agents.
- Liste des filtres : voir `REGLES_WAZUH.md`.

---

## Manager Wazuh

Le moteur qui applique les règles. Pas d'interface : on l'interroge en ligne de commande.

```bash
docker exec single-node-wazuh.manager-1 /var/ossec/bin/agent_control -l     # agents et leur état
docker exec single-node-wazuh.manager-1 tail -f /var/ossec/logs/alerts/alerts.json   # alertes en direct
docker exec -it single-node-wazuh.manager-1 /var/ossec/bin/wazuh-logtest    # tester une ligne de journal
docker exec single-node-wazuh.manager-1 filebeat test output                 # liaison avec l'indexeur
```

---

## Indexeur Wazuh

La base qui stocke les alertes. Rarement utile, sauf pour changer un mot de passe (voir `RECAP_LAB.md`).

```bash
docker exec -it single-node-wazuh.indexer-1 bash
```

---

## WAF

Le pare-feu web (nginx + ModSecurity + OWASP CRS). Seule porte d'entrée web, sans interface d'administration.

**L'utiliser** : http://<IP_VM>:8080 dans le navigateur, ou `curl` depuis la VM :
```bash
curl -s http://localhost:8080/health; echo                     # requête normale : 200
curl -s -o /dev/null -w "%{http_code}\n" \
  "http://localhost:8080/?id=1%27%20or%20%271%27%3D%271"       # injection SQL : 403
```

**Ses journaux**
```bash
docker compose exec waf tail -f /var/log/waf/access.log        # toutes les requêtes et leur code
docker compose exec waf tail -1 /var/log/waf/modsec_audit.log | jq .   # détail de la dernière attaque
```

| Fichier | Contenu |
|---|---|
| `access.log` | Une ligne par requête : IP, URL, code (200, 401, 403…) |
| `modsec_audit.log` | Un bloc JSON par requête suspecte : règles déclenchées, motif, gravité |
| `error.log` | Erreurs de nginx |

**Mode détection seule** (le WAF voit mais ne bloque plus) :
```bash
WAF_MODE=DetectionOnly docker compose up -d waf
docker compose up -d waf        # retour au mode bloquant
```

---

## API

L'application de téléconsultation. Son port 5000 n'est pas publié : on passe toujours par le WAF.

**Se connecter comme médecin**
```bash
set -a; . ./.env; set +a
API="http://localhost:8080"
EMAIL="dr.martin@startupmed.example"
MDP="$DEMO_DOCTOR_PASSWORD"

TOKEN=$(curl -s -X POST "$API/api/login" -H 'Content-Type: application/json' \
  -d "{\"email\":\"$EMAIL\",\"password\":\"$MDP\"}" | sed 's/.*"token":"\([^"]*\)".*/\1/')
echo "$TOKEN"
```

**Les routes**

| Route | Exemple |
|---|---|
| `GET /health` | `curl -s $API/health` |
| `POST /api/login` | Voir ci-dessus |
| `GET /api/patients/<id>` | `curl -s $API/api/patients/1 -H "Authorization: Bearer $TOKEN"` |
| `GET /api/patients/search?nom=…` | `curl -s "$API/api/patients/search?nom=Durand" -H "Authorization: Bearer $TOKEN"` |

**Entrer dedans**
```bash
docker compose exec api bash
whoami                                       # « app » : pas root
grep -n "VULNÉRABILITÉ" -A3 /app/app.py      # la faille volontaire
tail -f /var/log/startupmed/audit.log        # journal d'audit (traçabilité HDS)
```

---

## PostgreSQL

La base des patients. Aucun accès Internet, aucun port publié.

```bash
docker compose exec postgres psql -U startupmed_admin -d startupmed    # compte administrateur
docker compose exec postgres psql -U startupmed_app -d startupmed      # compte de l'API (lecture seule)
```

**Exemples** (à l'invite `startupmed=#`, `\q` pour quitter)
```sql
\dt                                               -- les tables
SELECT id, nom, prenom, pathologie FROM patients LIMIT 5;
SELECT nom, count(*) FROM patients GROUP BY nom;  -- noms disponibles pour la recherche
SELECT email, nom FROM medecins;

-- Ajouter un médecin (mot de passe chiffré en bcrypt)
INSERT INTO medecins (email, nom, password_hash)
VALUES ('dr.dupont@startupmed.example', 'Dr Dupont', crypt('MotDePasse2026', gen_salt('bf')));

-- Ajouter un patient
INSERT INTO patients (nom, prenom, date_naissance, numero_secu_fictif, pathologie)
VALUES ('Lambert', 'Nina', '1988-06-14', 'FICTIF-900001', 'Asthme');
```

**Tester le moindre privilège**
```bash
docker compose exec postgres psql -U startupmed_app -d startupmed -c "DELETE FROM patients WHERE id = 1;"
# → permission denied : l'API ne peut que lire
```

---

## Bastion

Seule porte d'administration : SSH par clé uniquement, root interdit.

**Connexion légitime** (depuis PowerShell, avec la clé récupérée de `lab/secrets/admin_ed25519`)
```powershell
ssh -i admin_ed25519 -p 2222 admin-ops@<IP_VM>
```
Une fois connecté :
```bash
getent hosts api postgres waf                                        # les machines qu'il voit
timeout 2 bash -c '</dev/tcp/postgres/5432' && echo "base joignable"
```

**Tentatives refusées**
```powershell
ssh -p 2222 root@<IP_VM>                                             # root interdit
ssh -o PubkeyAuthentication=no -p 2222 admin-ops@<IP_VM>             # mot de passe refusé
```

**Ses journaux**
```bash
docker compose exec bastion tail -f /var/log/bastion/auth.log
```

---

## Attaquant

Simule un attaquant sur Internet. Il n'atteint StartupMed que par les ports publics (8080 et 2222).

```bash
docker compose exec attacker bash
env | grep -E "TARGET|STOLEN"                         # cibles et compte « volé »
ls /scenarios                                          # attaques des scripts 01 à 06
curl -s $TARGET_WEB/health; echo                       # atteint le WAF
curl -s --max-time 3 http://api:5000/health || echo "API injoignable"   # pas l'API en direct
```

Les scénarios se lancent depuis la VM : `~/startupmed-soc-demo/scripts/01-…sh` à `06-…sh`.

---

## Agents Wazuh

Trois capteurs, un par zone. Aucun service : ils lisent des journaux et les envoient au manager.

| Conteneur | Nom dans Wazuh | Lit |
|---|---|---|
| `agent-dmz` | `dmz-waf` | Journaux du WAF |
| `agent-app` | `app-api` | Journal d'audit de l'API |
| `agent-admin` | `admin-bastion` | Journal SSH du bastion + `/etc/cron.d` |

```bash
docker compose exec agent-app bash
/var/ossec/bin/wazuh-control status                    # processus de l'agent
grep -A2 "<localfile>" /var/ossec/etc/ossec.conf       # fichiers surveillés
tail -5 /var/ossec/logs/ossec.log                      # son journal
touch /var/log/startupmed/test                         # refusé : lecture seule
```

Après une réinitialisation du lab, l'agent `app-api` peut ignorer le journal d'audit, qui n'existe qu'après la première connexion à l'API. Dans ce cas : `docker compose restart agent-app`.

**Volumes partagés** (comment les journaux arrivent aux agents)

| Volume | Écrit par | Lu par (lecture seule) |
|---|---|---|
| `waf-logs` | `waf` | `agent-dmz` |
| `app-logs` | `api` | `agent-app` |
| `bastion-logs` | `bastion` | `agent-admin` |
| `bastion-cron` | `bastion` | `agent-admin` |

---

## Interfaces réseau d'un conteneur

Un conteneur branché sur plusieurs réseaux a une interface (et une IP) par réseau : c'est un pont entre zones.

```bash
docker inspect -f '{{range $net, $conf := .NetworkSettings.Networks}}{{$net}} -> {{$conf.IPAddress}}{{"\n"}}{{end}}' startupmed-lab-bastion-1
```

| Conteneur | Réseaux |
|---|---|
| `bastion` | ADMIN, APP, DATA |
| `waf` | DMZ, APP |
| `api` | APP, DATA |
| `postgres` | DATA |
| `attacker` | Internet |
| Agents | SOC |
