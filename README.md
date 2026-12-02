# 🌐 Projet Réseaux : routage IP et commutation Ethernet

Mini-projet réalisé sous **Cisco Packet Tracer** : routage statique, routage dynamique (**RIP v2** puis **OSPF**), commutation Ethernet avec **Spanning Tree (STP)**, et services **DHCP** et **DNS**. Le tout est réuni dans un modèle simplifié d'Internet.

**Auteure :** Ibtissam EDDADSI, élève ingénieure à l'ENSEM (Ingénierie des Systèmes Numériques), 2026-2027

---

## 📄 Compte-rendu

Le compte-rendu complet, rédigé en LaTeX avec schémas, tableaux et captures, se trouve ici :
**[Compte-rendu_EDDADSI_Ibtissam.pdf](Compte-rendu_EDDADSI_Ibtissam.pdf)**

---

## 🗂️ Contenu du dépôt

| Fichier | Partie | Description |
|---|---|---|
| `tp5.pkt` | TP5 | Topologie de base : 4 PC, 3 routeurs, 2 hubs |
| `TP5FINAL.pkt` | TP5 | Version finale du TP5 : routage statique puis RIP v2 |
| `tp6ex1.pkt` | TP6 | STP, exercice 1 : deux commutateurs redondants |
| `tp6ex2.pkt` | TP6 | STP, exercice 2 : réseau commuté maillé |
| `projrct_static.pkt` | Synthèse | Architecture de synthèse en routage statique (première version) |
| `projrct_staticfinal.pkt` | Synthèse | Routage statique corrigé |
| `prostaticfinal.pkt` | Synthèse | Routage statique, version finale avec routeurs Cisco 2911 |
| `projret_rip.pkt` | Synthèse | Routage dynamique RIP v2 |
| `project_ospf.pkt` | Synthèse | Routage dynamique OSPF (area 0) |
| `PROJET_FIN.pkt` | Synthèse | Architecture finale avec services DHCP et DNS |
| `Compte-rendu_EDDADSI_Ibtissam.pdf` | Toutes | Compte-rendu du projet |

---

## 🧩 Contenu du projet

### TP5 : routage IP
- Plan d'adressage de 4 réseaux `10.0.x.0/24`
- Configuration des interfaces des routeurs
- **Routage statique** avec indication du prochain saut (next-hop)
- **RIP v2** avec `no auto-summary`, puis observation des messages RIP en mode simulation

### TP6 : commutation Ethernet (STP)
- Élection du **root bridge** et blocage des ports redondants
- Modification de la priorité STP (`spanning-tree vlan 1 priority 4096`)
- Analyse des trames **BPDU** (Hello Time 2 s, Root Identifier)
- Coupure d'un lien et **recalcul automatique** de l'arbre couvrant

### Synthèse : modèle simplifié d'Internet
- Réseaux locaux `192.168.x.0/24` reliés par des commutateurs Cisco 2960
- Liaisons entre routeurs en `10.0.x.0/24`
- Routage **statique**, puis **RIP v2**, puis **OSPF**
- Passage des routeurs **Cisco 1941** (2 interfaces) aux **Cisco 2911** (3 interfaces) pour créer des chemins de retour alternatifs
- Service **DHCP** (pool `192.168.4.0/24`) et service **DNS** (enregistrements de type A)

---

## ⚙️ Exemples de configuration

```bash
# RIP v2
router rip
 version 2
 no auto-summary
 network 10.0.0.0

# OSPF
router ospf 1
 network 10.0.0.0 0.255.255.255 area 0
 network 192.168.0.0 0.0.255.255 area 0

# DHCP
ip dhcp excluded-address 192.168.4.1 192.168.4.10
ip dhcp pool LAN_192.168.4
 network 192.168.4.0 255.255.255.0
 default-router 192.168.4.1
 dns-server 192.168.4.2
```

---

## ▶️ Ouvrir les fichiers

1. Installer **Cisco Packet Tracer** (disponible gratuitement sur [Cisco Networking Academy](https://www.netacad.com/)).
2. Cloner le dépôt :
   ```bash
   git clone https://github.com/Ibtissam567/projet-reseaux.git
   ```
3. Ouvrir le fichier `.pkt` voulu dans Packet Tracer.
4. Tester la connectivité avec `ping` depuis l'invite de commandes d'un PC, ou utiliser le **mode Simulation** pour suivre les paquets (RIP, OSPF, BPDU, DHCP).

---

## 🛠️ Technologies

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?logo=cisco&logoColor=white)
![LaTeX](https://img.shields.io/badge/Rapport-LaTeX-008080?logo=latex&logoColor=white)
![Réseaux](https://img.shields.io/badge/Protocoles-RIP%20%7C%20OSPF%20%7C%20STP%20%7C%20DHCP%20%7C%20DNS-1F3A5F)
