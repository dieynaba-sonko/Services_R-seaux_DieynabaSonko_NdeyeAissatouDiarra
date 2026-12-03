# Rapport de TP : Mise en Place d'un Accès noVNC

**Université Cheikh Anta Diop**
**École Supérieure Polytechnique**
**Département Génie informatique**
Année Universitaire 2026-2027
Licence 3 en Génie Logiciel et Système d'Information (L3 GLSI-A)

**Étudiantes :**
- Ndèye Aïssatou DIARRA
- Dieynaba SONKO

---

## Introduction

Cette seconde partie du TP a pour objectif de configurer un accès distant au serveur VNC via un simple navigateur web, en utilisant la solution **noVNC**. Cela permet de prendre le contrôle d'une machine sans avoir à installer de logiciel client natif sur la machine distante.

---

## Étape 1 : Installation du Serveur VNC et de noVNC

*(Note : Le serveur VNC TigerVNC et l'environnement XFCE étant déjà installés et configurés lors de la première partie, nous avons directement procédé à l'installation de noVNC.)*

### 1. Installation de noVNC

Nous avons commencé par installer `git` pour pouvoir cloner le dépôt officiel de noVNC.

**Commandes exécutées :**

```bash
sudo apt install git -y
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
cd /opt/NoVNC
```

<img width="514" height="311" alt="1" src="https://github.com/user-attachments/assets/b3b105a0-543a-4e9a-826a-4a0b0c46c4fa" />


<img width="518" height="169" alt="2" src="https://github.com/user-attachments/assets/995b2c9d-8ddf-4811-971e-b9fa5de4dcef" />


> **Note :** Le dépôt a été cloné dans le dossier `/opt/NoVNC` avec une majuscule, ce qui est important pour la suite des commandes (Linux est sensible à la casse).

### 2. Installation de Websockify

Websockify est le proxy indispensable qui traduit le protocole WebSocket (utilisé par le navigateur) en protocole VNC (utilisé par le serveur). Il a été installé via `pip3`.

**Commandes exécutées :**

```bash
sudo apt install python3-pip -y
sudo pip3 install websockify --break-system-packages
```

<img width="514" height="279" alt="3-1" src="https://github.com/user-attachments/assets/e20ba4bf-d363-4cf3-877b-bc06d760982f" />


<img width="515" height="315" alt="3-2" src="https://github.com/user-attachments/assets/5bf34fcd-0ab2-4b32-ba8f-f505150d7177" />


*(L'option `--break-system-packages` a été nécessaire car Ubuntu 24.04 restreint l'installation globale de paquets Python par défaut.)*

---

## Étape 2 : Configuration du Serveur VNC

### 1. Lancement de la session VNC

Avant de lancer noVNC, nous avons vérifié que le serveur VNC était bien actif sur le display `:2` (port 5902), avec l'autorisation de connexions externes.

**Commande exécutée :**

```bash
vncserver :2 -localhost no
```

---

## Étape 3 : Lancement de noVNC et Configuration du Service Web

### 1. Lancement de Websockify

Le script `novnc_proxy` a été utilisé pour démarrer le serveur web et le proxy WebSocket en une seule commande, en le liant au port 5902 de notre serveur VNC.

**Commande exécutée :**

```bash
./utils/novnc_proxy --vnc localhost:5902
```

<img width="500" height="260" alt="4" src="https://github.com/user-attachments/assets/d2f7eca6-7e4b-4ccf-a4f4-b905b5fe1dc0" />


Le terminal a affiché que le serveur web est en écoute sur le port **6080**.

### 2. Accès à noVNC via le Navigateur

Depuis la machine cliente Windows, nous avons ouvert un navigateur web et accédé à l'interface noVNC en entrant l'adresse IP du serveur Ubuntu suivie du port 6080.

**Adresse testée :** `http://192.168.1.11:6080/vnc.html`

<img width="959" height="503" alt="5-1" src="https://github.com/user-attachments/assets/728e9d8f-c94e-429e-8399-7ec2c1b24969" />


Après avoir cliqué sur « Connecter » et saisi le mot de passe VNC, le bureau XFCE est apparu directement dans l'onglet du navigateur.

<img width="959" height="404" alt="5-2" src="https://github.com/user-attachments/assets/7b980557-f93e-4546-9052-9918c78aa29b" />


<img width="959" height="504" alt="5-3" src="https://github.com/user-attachments/assets/26abf7aa-b05a-4ccb-87f8-02a97c3fcf94" />


---

## Étape 5 : Sécuriser la Connexion avec un Tunnel SSH

Pour éviter que les données ne circulent en clair sur le réseau local, nous avons sécurisé l'accès à noVNC en créant un tunnel SSH redirigeant le port 6080.

**Commande exécutée sur Windows (CMD) :**

```bash
ssh -L 6080:localhost:6080 diarra@192.168.1.11
```

<img width="856" height="455" alt="6-1" src="https://github.com/user-attachments/assets/012010c6-16ed-457e-b3a5-a8ce5841f580" />


Une fois le tunnel établi, l'accès se fait via l'adresse locale : `http://localhost:6080/vnc.html`.

<img width="959" height="499" alt="6-2" src="https://github.com/user-attachments/assets/019a8776-8e86-4d12-aa32-69802d04cb72" />


<img width="959" height="505" alt="6-3" src="https://github.com/user-attachments/assets/69e21b83-43f4-4318-bd0e-30d4ca320a8a" />


---

## Étape 6 : Questions de Réflexion

### 1. Quelle est l'utilité de Websockify dans l'architecture de noVNC ?

Websockify agit comme un traducteur (proxy). Les navigateurs web ne comprennent que le protocole WebSocket, tandis que le serveur VNC utilise le protocole RFB. Websockify reçoit les données du navigateur, les convertit en requêtes compréhensibles par le serveur VNC, et fait l'inverse pour les réponses. Sans lui, le navigateur ne pourrait pas communiquer avec le serveur VNC.

### 2. Quelles sont les différences entre noVNC et les autres clients VNC standards ?

La principale différence réside dans l'exécution : noVNC est une application web (HTML5/JavaScript) qui s'exécute dans un navigateur et ne nécessite aucune installation sur la machine cliente. Les clients standards (comme TigerVNC ou RealVNC) sont des applications natives qui doivent être installées sur le système d'exploitation et utilisent directement le protocole VNC.

### 3. Quels sont les avantages et inconvénients de l'utilisation de noVNC par rapport à une application VNC native ?

- **Avantages :** Zéro installation pour le client (accessible depuis n'importe quel appareil équipé d'un navigateur), multiplateforme (Windows, Mac, Linux, tablettes), et facilité de déploiement pour les administrateurs système.
- **Inconvénients :** Les performances peuvent être légèrement inférieures (latence, rendu graphique moins fluide pour la 3D/vidéo) par rapport à un client natif. De plus, par défaut, noVNC utilise HTTP (non chiffré), ce qui nécessite l'ajout d'un tunnel SSH pour être réellement sécurisé.

---

## Conclusion Générale

Ce TP a permis de déployer deux méthodes de contrôle à distance complémentaires. D'abord avec un client natif (TigerVNC) sécurisé par un tunnel SSH, puis avec une solution web (noVNC) offrant une flexibilité maximale sans installation. Les défis techniques rencontrés (conflits de dépendances, variables d'environnement Wayland, casse des noms de dossiers sous Linux) ont permis de développer des compétences réelles en résolution de problèmes sur un système Linux moderne.
