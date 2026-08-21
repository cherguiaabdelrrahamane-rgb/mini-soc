# 🛡️ Mini-SOC — Détection & Réponse aux Incidents

> **Projet de Cybersécurité — Déploiement d'un environnement SOC complet avec Wazuh (SIEM/XDR), simulation d'attaques réelles et analyse des alertes.**

[![Wazuh](https://img.shields.io/badge/SIEM-Wazuh%204.7.4-blue)](https://wazuh.com/)
[![Docker](https://img.shields.io/badge/Infrastructure-Docker-blue)](https://www.docker.com/)
[![MITRE](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-red)](https://attack.mitre.org/)

---

## 👤 Auteur

**Abdelrrahmane Cherguia**  
*Futur Expert en Cybersécurité*

---

## 📐 Architecture du Projet

L'environnement est entièrement virtualisé sur une architecture **Apple Silicon (M2)**.

```text
[ Mac Hôte (macOS) ]
     │
     └── [ Docker Desktop ] ──► Wazuh Manager + Indexer + Dashboard
     │
[ UTM Virtual Network (192.168.64.0/24) ]
     │
     ├── [ VM Cible ] ──────► Ubuntu Server 22.04 (Agent Wazuh) - 192.168.64.2
     └── [ VM Attaquant ] ──► Kali Linux (Nmap, Hydra, SQLmap) - 192.168.64.3
```

---

## ⚔️ Scénarios d'Attaques & Couverture MITRE

J'ai simulé trois vecteurs d'attaques pour tester les capacités de détection du SIEM et la pertinence des alertes.

| **Attaque**         | **Outil** | **Technique MITRE**               | **Niveau d'Alerte** | **État** |
| ------------------- | --------- | --------------------------------- | ------------------- | -------- |
| **Scan de ports**   | Nmap      | T1046 (Network Service Discovery) | 🟠 Niveau 8         | Détecté  |
| **Brute Force SSH** | Hydra     | T1110.001 (Password Guessing)     | 🔴 Niveau 12        | Bloqué   |
| **Injection SQL**   | SQLmap    | T1190 (Exploit Public-Facing App) | 🔴 Niveau 10        | Détecté  |
| **Modif. Fichiers** | Terminal  | T1098 (Account Manipulation)      | 🔴 Niveau 11        | Détecté  |

---

## 📊 Preuve de Détection (Dashboard)

Voici le résultat final sur le Dashboard Wazuh après les attaques. On observe les alertes critiques (Niveau 10+) déclenchées par mes règles personnalisées.

![Preuve de détection](alerts/evidence_rouge.png)

---

## ⚙️ Configuration & Customisation

Pour améliorer la détection native, j'ai développé des règles XML spécifiques dans `local_rules.xml` :

- **Règle 100001** : Détection de Brute Force SSH avec corrélation d'IP (Niveau 12).
- **Règle 100004** : Surveillance d'intégrité (FIM) sur les fichiers sensibles `/etc/passwd`.
- **Règle 100005** : Analyse des logs Apache pour détecter les patterns d'injection SQL.

---

## 📈 Indicateurs de Performance (KPIs)

- **MTTD (Temps moyen de détection)** : < 3 secondes.
- **Taux de détection** : 100% sur les vecteurs testés.
- **Faux Positifs** : < 10% après affinage des règles.

---

## 🗂️ Structure du Dépôt

- `infrastructure/` : Configuration Docker Compose pour la stack Wazuh.
- `rules/` : Règles de détection personnalisées (XML).
- `alerts/` : Captures d'écran des preuves d'attaques.
- `report/` : [**Rapport d'incident détaillé**](report/incident_report.md).
