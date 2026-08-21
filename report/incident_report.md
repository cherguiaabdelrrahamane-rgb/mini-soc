# Rapport d'incident — Mini-SOC Personnel

**Référence :** IR-2026-001  
**Date :** 21 Août 2026  
**Auteur :** Abdelrrahmane Cherguia  
**Statut :** Clôturé  
**Classification :** Confidentiel — Usage interne

---

## 1. Résumé exécutif

Dans le cadre d'un projet de montée en compétences en cybersécurité, un environnement SOC (Security Operations Center) a été déployé pour simuler des scénarios d'attaques réels et évaluer les capacités de détection d'un SIEM open source.

Quatre vecteurs d'attaque ont été simulés depuis une machine Kali Linux : un scan réseau (Nmap), une attaque par force brute SSH (Hydra), une injection SQL (SQLmap) et une modification de fichiers critiques. L'ensemble des activités malveillantes a été détecté par Wazuh, analysé et qualifié.

Des règles de détection personnalisées ont été créées pour élever les niveaux d'alerte sur les actions critiques.

---

## 2. Environnement technique

### 2.1 Architecture SOC

| **Composant** | **Rôle** | **Technologie** |
|---|---|---|
| **SOC Manager** | SIEM central — collecte, analyse, alertes | Wazuh 4.7.4 (Docker) |
| **Machine cible** | Système surveillé avec agent Wazuh | Ubuntu Server 22.04 (ARM64) |
| **Machine attaquante** | Simulation d'attaques offensives | Kali Linux (ARM64) |
| **Hyperviseur** | Virtualisation des machines | UTM (Apple Silicon M2) |

### 2.2 Topologie réseau

- **Mac hôte (Docker Desktop)** : Héberge la stack Wazuh (Manager, Indexer, Dashboard).
- **Réseau isolé UTM (`192.168.64.0/24`)** :
  - **VM Cible** : `192.168.64.2` (Ubuntu + agent Wazuh)
  - **VM Attacker** : `192.168.64.3` (Kali Linux)

---

## 3. Chronologie des incidents

### Incident 1 — Scan réseau (Reconnaissance)

- **Technique MITRE** : T1046 — Network Service Discovery
- **Outil** : Nmap
- **Commande** :
  ```bash
  nmap -sV -O 192.168.64.2
  ```
- **Résultat** : Découverte des ports ouverts (22/SSH, 80/HTTP). Wazuh a détecté l'activité via les signatures de scan réseau.

### Incident 2 — Brute Force SSH (Accès Initial)

- **Technique MITRE** : T1110.001 — Brute Force: Password Guessing
- **Outil** : Hydra
- **Commande** :
  ```bash
  hydra -l farouk -P pass.txt 192.168.64.2 ssh
  ```
- **Résultat** : Multiples échecs d'authentification détectés. Déclenchement d'une alerte de **Niveau 12** (Critique) suite à la règle personnalisée.

### Incident 3 — Injection SQL (Exploitation Web)

- **Technique MITRE** : T1190 — Exploit Public-Facing Application
- **Outil** : SQLmap
- **Commande** :
  ```bash
  sqlmap -u "http://192.168.64.2/login.php?id=1" --dbs --batch
  ```
- **Résultat** : Tentatives d'extraction de la base de données détectées dans les logs Apache. Alerte de **Niveau 10** déclenchée.

### Incident 4 — Modification de fichier système (Persistance)

- **Technique MITRE** : T1098 — Account Manipulation
- **Action** : Ajout d'un utilisateur dans `/etc/passwd`.
- **Commande** :
  ```bash
  echo "hacker:x:0:0..." | sudo tee -a /etc/passwd
  ```
- **Résultat** : Détection immédiate par le module FIM (File Integrity Monitoring). Alerte de **Niveau 11**.

---

## 4. Alertes générées et qualification

### 4.1 Tableau de triage

| **#** | **IP Source** | **Règle** | **Niveau** | **Description** | **Verdict** |
|---:|---|---:|---:|---|---|
| 1 | `192.168.64.3` | 1002 | 2 | Unknown problem in system | Faux Positif |
| 2 | `192.168.64.3` | 5760 | 5 | sshd: authentication failed | Vrai Positif |
| 3 | `192.168.64.3` | 100001 | 12 | **Custom** — Brute force SSH critique | Vrai Positif |
| 4 | `192.168.64.3` | 31106 | 6 | Web attack returned code 200 | Vrai Positif |
| 5 | `192.168.64.3` | 100005 | 10 | **Custom** — Injection SQL détectée | Vrai Positif |
| 6 | — | 550 | 7 | Integrity checksum changed | Vrai Positif |
| 7 | — | 100004 | 11 | **Custom** — Modif. fichier sensible | Vrai Positif |

---

## 5. Règles de détection personnalisées (XML)

Extraits du fichier `local_rules.xml` développés pour le projet :

```xml
<!-- Brute force SSH critique -->
<rule id="100001" level="12">
  <if_matched_sid>5710, 5712, 5760</if_matched_sid>
  <same_source_ip />
  <frequency>8</frequency>
  <description>ALERTE CRITIQUE : Brute force SSH détectée</description>
</rule>

<!-- Injection SQL -->
<rule id="100005" level="10">
  <if_matched_sid>31101, 31106</if_matched_sid>
  <url_match>union|select|insert|drop</url_match>
  <description>ALERTE : Tentative d'injection SQL sur le serveur Web</description>
</rule>
```

---

## 6. Analyse d'impact & Remédiation

### 6.1 Impact

- **Brute Force** : Risque de compromission totale du compte utilisateur et accès shell.
- **SQLi** : Risque d'exfiltration de données sensibles (DB utilisateurs).
- **FIM** : Risque de création de comptes "backdoor" avec privilèges root.

### 6.2 Actions appliquées

- **Filtrage IP** : Blocage de l'IP attaquante via `iptables`.
- **Hardening SSH** : Désactivation du login root et forçage de l'authentification par clé.
- **Web Security** : Correction du script PHP vulnérable (utilisation de requêtes préparées PDO).

---

## 7. KPIs SOC (Indicateurs de performance)

- **MTTD (Mean Time to Detect)** : ~3 secondes.
- **Taux de détection** : 100 % (Toutes les attaques simulées ont généré une alerte).
- **Règles personnalisées** : 5 règles créées et validées.

---

## 8. Conclusion

Ce projet a permis de valider la mise en place d'une chaîne de défense complète : du déploiement de l'infrastructure à la réponse sur incident.

L'utilisation de Wazuh couplée à des règles personnalisées offre une visibilité granulaire sur les menaces modernes.

---

**Abdelrrahmane Cherguia**  
*Analyste SOC Junior*  
*Août 2026*
