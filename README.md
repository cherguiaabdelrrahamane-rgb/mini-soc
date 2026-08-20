# 🛡️ Mini-SOC — Détection et Réponse aux Incidents
Projet personnel de cybersécurité — Déploiement d'un environnement SOC complet avec Wazuh (SIEM open source), simulation d'attaques réelles et analyse des alertes.

**Auteur :** Abdelrrahmane Cherguia

## 📐 Architecture
- **Mac Hôte (Puce M2)** : Docker Desktop (Wazuh Manager + Indexer + Dashboard)
- **UTM (Réseau isolé 192.168.64.0/24)**
  - **VM Cible** : Ubuntu Server 22.04 (IP: 192.168.64.2) avec Agent Wazuh 4.7.4
  - **VM Attacker** : Kali Linux (IP: 192.168.64.3)

## 🎯 Objectifs
- Déployer une infrastructure SOC réaliste via Docker.
- Simuler des attaques de reconnaissance et d'accès initial.
- Créer des règles de détection personnalisées (XML).
- Analyser les alertes et rédiger un rapport d'incident.

## ⚔️ Attaques simulées
| Attaque | Outil | Technique MITRE | Détectée |
| :--- | :--- | :--- | :--- |
| Scan réseau | Nmap | T1046 | ✅ |
| Brute force SSH | Hydra | T1110.001 | ✅ (Niveau 10/12) |

## 📊 Résultats
- **Alertes générées** : Détection en temps réel de scans agressifs et de tentatives de brute force.
- **Expertise technique** : Résolution de conflits de versions d'agents (4.9.0 vs 4.7.4) et configuration réseau sur architecture Apple Silicon (M2).
- **MTTD (Mean Time to Detect)** : ~3 secondes.

## 🗂️ Structure du dépôt
- `infrastructure/` : Fichiers Docker Compose pour la stack Wazuh.
- `rules/` : Règles de détection personnalisées (local_rules.xml).
- `alerts/` : Captures d'écran des alertes générées.
- `report/` : Rapport d'incident détaillé.

## 🧰 Stack technique
Wazuh 4.7.4 · Docker Desktop · Ubuntu Server 22.04 · Kali Linux · UTM (Virtualisation) · MITRE ATT&CK · Nmap · Hydra

---
Projet réalisé dans le cadre d'une montée en compétences en cybersécurité - Abdelrrahmane Cherguia, 2026.
