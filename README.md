#  Modern SOC Stack : Monitoring, Detection & Response

Ce projet déploie une infrastructure complète de **SOC (Security Operations Center)** conteneurisée. Il intègre des outils de détection d'intrusion (IDS), de gestion des journaux (SIEM), de réponse aux incidents (IRP) et une cible vulnérable (DVWA) pour les tests d'attaque.

---

##  Architecture de la Solution

L'infrastructure repose sur une segmentation réseau stricte et une orchestration Docker pour garantir la résilience des services.

* **Détection (Suricata) :** Analyse du trafic réseau en temps réel (mode `host` pour l'interface physique).
* **Analyse & SIEM (Wazuh Stack) :** * **Indexer (OpenSearch) :** Stockage et indexation haute performance des alertes.
    * **Manager :** Moteur de corrélation, décodage des logs et gestion des agents.
    * **Dashboard :** Interface de visualisation centralisée (Wazuh UI).
* **Réponse aux Incidents (TheHive & Cassandra) :** Plateforme de Case Management pour l'investigation.
* **Visualisation (Grafana) :** Monitoring de l'état de santé de la stack et métriques système.
* **Cible de test (DVWA) :** Application web vulnérable pour générer et valider les flux d'alertes.

---

##  Services Déployés

| Service | Image | Rôle | Port |
| :--- | :--- | :--- | :--- |
| **Wazuh Indexer** | `wazuh/wazuh-indexer` | Stockage des données | 9200 |
| **Wazuh Manager** | `wazuh/wazuh-manager` | Serveur central SIEM | 1514, 55000 |
| **Wazuh Dashboard**| `wazuh/wazuh-dashboard`| Interface utilisateur | 443 |
| **Suricata** | `jasonish/suricata` | IDS réseau (NIDS) | Host Mode |
| **TheHive** | `strangebee/thehive` | Gestionnaire d'incidents (IRP) | 9000 |
| **Grafana** | `grafana/grafana` | Tableaux de bord | 3000 |
| **DVWA** | `vulnerables/web-dvwa`| Cible pour tests d'intrusion | 8080 |

---

## Installation et Déploiement

### 1. Prérequis Système
* **Système :** Linux (Ubuntu/Debian recommandé).
* **RAM :** 8 Go minimum (16 Go conseillés).
* **Configuration Kernel :** Indispensable pour le bon fonctionnement de l'Indexer :
    ```bash
    sudo sysctl -w vm.max_map_count=262144
    ```

### 2. Lancement
```bash
# Cloner le dépôt
git clone https://github.com/MarshallDTeach06/soc-lab.git
cd soc-lab

# Lancer l'ensemble de la stack
docker compose up -d
````
## Remerciements
Ce projet a été réalisé dans le cadre d'un travail de groupe collaboratif. Un merci tout particulier à
``Mohamed Moustapha Sabaly`` Pour son implication précieuse, son expertise technique et sa contribution essentielle à la mise en place de cette infrastructure SOC.
