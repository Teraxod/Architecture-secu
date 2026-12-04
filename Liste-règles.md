[REGLES_WAZUH.md](https://github.com/user-attachments/files/35877792/REGLES_WAZUH.md)
# Règles Wazuh – Lab SOC StartupMed

Filtres à taper dans la barre de recherche de **Threat Hunting → Events** (période : *Last 15 minutes* ou plus).

Les règles personnalisées sont définies dans `~/startupmed-soc-demo/wazuh/local_rules.xml`.

## Règles StartupMed (personnalisées)

| Filtre | Niveau | Ce qu'elle détecte | MITRE | Comment la déclencher |
|---|---|---|---|---|
| `rule.id:100100` | 0 | Tout événement de l'API (règle de base, n'apparaît jamais : niveau 0) | — | — |
| `rule.id:100101` | 5 | Échec de connexion d'un médecin | — | Un mauvais mot de passe |
| `rule.id:100102` | 12 | **Force brute** : 5 échecs en 60 s depuis la même IP | T1110 | 5 mauvais mots de passe d'affilée, ou scénario 1 |
| `rule.id:100103` | 3 | Connexion réussie d'un médecin | — | Un login correct |
| `rule.id:100104` | 3 | Consultation d'un dossier patient (traçabilité HDS) | — | `GET /api/patients/<id>` |
| `rule.id:100105` | 12 | **Exfiltration** : 20 dossiers en 60 s par le même compte | T1213 | Lecture de 25 dossiers d'affilée, ou scénario 6 |
| `rule.id:100106` | 5 | Recherche de patient en erreur SQL (injection possible) | — | Une injection qui atteint l'API mais casse la requête |
| `rule.id:100110` | 10 | **Injection SQL bloquée** par le WAF (code 403) | T1190 | Scénario 2 |
| `rule.id:100111` | 14 | **Injection SQL réussie** (WAF désactivé ou contourné) | T1190 | Scénario 2 avec le WAF en `DetectionOnly` |
| `rule.id:100112` | 8 | Le WAF a identifié une injection SQL (règles OWASP CRS 942xxx) | T1190 | Scénario 2 |
| `rule.id:100120` | 12 | **Force brute SSH** sur le bastion | T1110 | Scénario 5 |
| `rule.id:100200` | 12 | **Persistance** : tâche planifiée ajoutée ou modifiée sur le bastion | T1053.003 | Scénario 3 |

Le niveau va de 0 à 15 : plus il est élevé, plus l'alerte est grave. Une règle de fréquence (100102, 100105) remplace l'événement qui atteint le seuil : sur 6 échecs, on voit 5 alertes 100101 et une alerte 100102.

## Règles natives de Wazuh utilisées

| Filtre | Ce qu'elle détecte | Utilisée par |
|---|---|---|
| `rule.id:5710` | SSH : tentative avec un utilisateur inexistant | 5712 |
| `rule.id:5712` | SSH : force brute avec des utilisateurs inexistants | 100120 |
| `rule.id:31103` | Web : motif d'injection SQL dans l'URL (`union select`…) | 100110, 100111 |
| `rule.id:31164` | Web : motif d'injection SQL dans l'URL (`'` encodé…) | 100110, 100111 |
| `rule.id:550` | Fichier surveillé modifié (intégrité des fichiers) | 100200 |
| `rule.id:554` | Fichier ajouté dans un dossier surveillé | 100200 |

## Filtres pratiques

| Pour voir… | Filtre |
|---|---|
| Toutes les alertes du lab | `rule.groups:soc-demo` |
| Seulement les attaques | `rule.groups:attack` |
| Seulement les alertes graves | `rule.level >= 10` |
| La traçabilité HDS (connexions et consultations) | `rule.id:100103 or rule.id:100104` |
| Tout ce qui concerne l'injection SQL | `rule.groups:sql_injection` |
| Les actions d'un médecin | `data.srcuser:"dr.martin@startupmed.example"` |
| Ce qui vient de la zone APP | `agent.name:app-api` |
| Ce qui vient de la zone DMZ | `agent.name:dmz-waf` |
| Ce qui vient de la zone ADMIN | `agent.name:admin-bastion` |
| Plusieurs règles à la fois | `rule.id:100102 or rule.id:100105` |

## Lire une alerte

Ouvrir une ligne avec l'icône loupe à gauche. Champs utiles :

| Champ | Contenu |
|---|---|
| `rule.description` | Ce qui a été détecté |
| `rule.level` | La gravité |
| `rule.mitre.id` / `rule.mitre.technique` | La technique d'attaque MITRE ATT&CK |
| `agent.name` | L'agent (donc la zone) qui a remonté l'événement |
| `data.srcuser` | Le compte concerné |
| `data.srcip` | L'adresse d'origine |
| `data.patient_id` | Le dossier consulté (règle 100104) |
| `full_log` | La ligne brute du journal d'origine |
| `previous_output` | Pour une règle de fréquence : les événements précédents comptés pour atteindre le seuil |
| `location` | Le fichier de journal d'où vient l'événement |

## Vérifier sans le dashboard

```bash
# Nombre d'alertes d'une règle
docker exec single-node-wazuh.manager-1 grep -c '"id":"100102"' /var/ossec/logs/alerts/alerts.json

# Alertes en direct
docker exec single-node-wazuh.manager-1 tail -f /var/ossec/logs/alerts/alerts.json

# Tester une ligne de journal contre les règles
docker exec -it single-node-wazuh.manager-1 /var/ossec/bin/wazuh-logtest
```
