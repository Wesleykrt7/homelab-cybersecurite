# 🛡️ Homelab cybersécurité : Blue Team & Red Team

Mon laboratoire personnel pour pratiquer la **cybersécurité défensive (Blue Team)** et **offensive éthique (Red Team)** avec des **outils gratuits et open source**, utilisés en entreprise.

> **Objectif :** comprendre une attaque pour mieux la détecter, l'analyser et y répondre. La Red Team sert ici à alimenter la Blue Team (SOC) et la GRC, mes spécialités visées.

> 📌 **Statut :** ces labs ont été pratiqués en laboratoire personnel. Je les **refais et les documente** un par un (captures, configurations, résultats). Chaque lab passe en ✅ quand sa documentation complète est publiée.

---

## 🗺️ Architecture du lab

```mermaid
flowchart LR
    subgraph Hyperviseur["Hyperviseur (VirtualBox / VMware)"]
        direction LR
        FW["pfSense<br/>pare-feu / routeur"]
        subgraph LAN["Réseau interne isolé"]
            KALI["Kali Linux<br/>attaquant"]
            WIN["Windows<br/>poste + Sysmon"]
            META["Metasploitable 2 / DVWA<br/>cibles vulnérables"]
            SIEM["Wazuh<br/>SIEM / XDR"]
        end
    end
    FW --- LAN
    KALI -- attaque --> META
    KALI -- attaque --> WIN
    WIN -- journaux --> SIEM
    META -- journaux --> SIEM
```

⚠️ Toutes les attaques sont réalisées **uniquement dans ce réseau isolé**, sur mes propres machines. Attaquer un système sans autorisation est illégal (art. 323-1 du Code pénal).

---

## 🔵 Blue Team : détecter et répondre

| Outil | Rôle | Gratuit |
|---|---|---|
| **Wazuh** | SIEM / XDR : collecte des journaux, alertes, conformité | ✅ open source |
| **Sysmon** | Journalisation détaillée sous Windows | ✅ Microsoft |
| **Suricata** | Détection d'intrusion réseau (IDS) | ✅ open source |
| **Wireshark** | Analyse de trafic réseau | ✅ open source |
| **pfSense** | Pare-feu et segmentation réseau | ✅ open source |
| **TheHive** | Gestion des incidents (réponse SOC) | ✅ édition communautaire |
| **CyberChef** | Décodage et analyse de données suspectes | ✅ GCHQ |
| **VirusTotal / AbuseIPDB** | Réputation de fichiers et d'adresses IP | ✅ offre gratuite |

### Labs Blue Team

| # | Lab | Compétences | Statut |
|---|---|---|---|
| B1 | Déployer Wazuh et y connecter un poste Windows et un serveur Linux | SIEM, agents, journaux | 🔄 à documenter |
| B2 | Détecter une attaque par force brute SSH | règles de détection, alertes | 🔄 à documenter |
| B3 | Analyser une capture réseau suspecte avec Wireshark | protocoles, analyse de trafic | 🔄 à documenter |
| B4 | Segmenter le réseau avec pfSense (VLAN, règles de pare-feu) | réseau, filtrage | 🔄 à documenter |
| B5 | Traiter une alerte de bout en bout dans TheHive | réponse à incident | 🔄 à documenter |

---

## 🔴 Red Team : comprendre l'attaquant (dans le lab uniquement)

| Outil | Rôle | Gratuit |
|---|---|---|
| **Kali Linux** | Distribution d'outils de test d'intrusion | ✅ open source |
| **Nmap** | Découverte du réseau et scan de ports | ✅ open source |
| **Metasploit Framework** | Exploitation de vulnérabilités connues | ✅ open source |
| **Burp Suite Community** | Test de sécurité d'applications web | ✅ édition gratuite |
| **Hydra** | Test de robustesse des mots de passe | ✅ open source |
| **Gobuster** | Découverte de pages et dossiers web cachés | ✅ open source |
| **Metasploitable 2 / DVWA** | Cibles volontairement vulnérables | ✅ open source |

### Labs Red Team

| # | Lab | Compétences | Statut |
|---|---|---|---|
| R1 | Cartographier le réseau du lab avec Nmap | reconnaissance | 🔄 à documenter |
| R2 | Exploiter une faille connue de Metasploitable 2 avec Metasploit | exploitation, CVE | 🔄 à documenter |
| R3 | Tester les failles web de DVWA (injection SQL, XSS) avec Burp Suite | OWASP Top 10 | 🔄 à documenter |
| R4 | Attaque par force brute avec Hydra, **puis sa détection dans Wazuh (lien avec B2)** | attaque → détection | 🔄 à documenter |

---

## ⚖️ Lien avec la GRC

Chaque lab se termine par une courte analyse **risque → mesure de sécurité**, reliée aux référentiels :
- **ISO/IEC 27001** (mesures de sécurité de l'annexe A)
- **Guide d'hygiène informatique de l'ANSSI**
- **MITRE ATT&CK** (techniques d'attaque observées)

---

## 🎯 Entraînement continu

- [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) : commandes Linux en mode jeu
- [TryHackMe](https://tryhackme.com) : parcours SOC Level 1 et Pre-Security
- [Simulation Cyber Deloitte (Forage)](https://www.theforage.com/simulations/deloitte-au/cyber-c1e3) : analyse d'une fuite de données
- [CyberClash](https://cyberclash.io) : compétitions cyber en ligne

## 📚 Ressources qui ont inspiré ce lab

- [CarterPerez-dev/Cybersecurity-Projects](https://github.com/CarterPerez-dev/Cybersecurity-Projects)
- [Hamed233/Cybersecurity-Mastery-Roadmap](https://github.com/Hamed233/Cybersecurity-Mastery-Roadmap)
- [beenuar/AiSOC](https://github.com/beenuar/AiSOC) : SOC open source assisté par l'IA
- [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) : l'IA au service de la cybersécurité
- [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) : sécurité des outils d'IA

---

👤 **Auteur :** [Wesley](https://github.com/Wesleykrt7), étudiant en Mastère Cybersécurité Réseau & Cloud (Efrei Paris), en recherche d'alternance GRC / SOC / Cloud.
