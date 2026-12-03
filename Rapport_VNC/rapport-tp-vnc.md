# Rapport de TP : Configuration et Utilisation de VNC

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

L'objectif de ce TP est de configurer un serveur VNC (Virtual Network Computing) sur une machine Linux (Ubuntu) afin de permettre une prise de contrôle distante depuis une machine cliente (Windows). Ce travail couvre l'installation, la configuration de l'environnement graphique, la connexion à distance et la sécurisation des échanges via un tunnel SSH.

---

## Partie 1 : Installation et Configuration du Serveur VNC

### 1. Mise à jour de la machine

La première étape a consisté à mettre à jour la liste des paquets et à appliquer les mises à jour système.

**Commande exécutée :**

```bash
sudo apt update && sudo apt upgrade -y
```

<img width="452" height="245" alt="1" src="https://github.com/user-attachments/assets/aa18c6a3-272c-4076-81bb-9a7916877a86" />

> **Note :** Lors de cette étape, un conflit de dépendances est apparu. Nous avons dû exécuter `sudo apt --fix-broken install` pour réparer le système avant de poursuivre.

### 2. Installation du Serveur VNC

Nous avons choisi d'installer **TigerVNC** comme serveur VNC, conformément aux instructions.

**Commande exécutée :**

```bash
sudo apt install tigervnc-standalone-server -y
```

<img width="393" height="20" alt="2" src="https://github.com/user-attachments/assets/1934d640-b620-4c72-978a-d3f69a46322b" />


### 3. Configuration de l'Environnement de Bureau

Afin d'avoir une interface graphique légère et stable pour la session VNC, nous avons installé l'environnement de bureau **XFCE** (le système étant de base sous Ubuntu 24.04 avec GNOME).

**Commande exécutée :**

```bash
sudo apt install xfce4 xfce4-goodies -y
```

<img width="373" height="29" alt="3" src="https://github.com/user-attachments/assets/ba5653d0-5a91-4a6e-ae88-7bee4b43ab7e" />


*(Lors de l'installation, le gestionnaire d'affichage `gdm3` a été conservé par défaut.)*

### 4. Initialisation du Serveur VNC

Lors de la première tentative de lancement sur le display `:1` (`vncserver :1`), le système a indiqué que le serveur X était déjà en cours d'utilisation sur cet affichage. Nous avons donc basculé sur le display **`:2`**.

**Commande exécutée :**

```bash
vncserver :2
```

<img width="328" height="112" alt="4" src="https://github.com/user-attachments/assets/8ec33050-f1f7-4a49-b59e-1c7258c6f2f0" />


Cette commande a généré la création du mot de passe VNC. Le serveur écoute désormais sur le **port 5902**.

### 5. Personnalisation du Fichier de Configuration (`xstartup`)

Pour que la session VNC lance correctement XFCE sur une version récente d'Ubuntu, le fichier `~/.vnc/xstartup` a dû être adapté. Le script par défaut ne suffisait pas en raison de conflits avec l'environnement Wayland/GNOME.

**Contenu final du fichier `~/.vnc/xstartup` :**

```sh
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
[ -r "$HOME/.Xresources" ] && xrdb "$HOME/.Xresources"
export XDG_RUNTIME_DIR="/run/user/$(id -u)"
install -d -m 700 "$XDG_RUNTIME_DIR"
exec dbus-launch --exit-with-session startxfce4
```
<img width="296" height="129" alt="6-1" src="https://github.com/user-attachments/assets/f0832e60-dc23-49ac-bc7b-be51157e95fc" />

```bash
chmod +x ~/.vnc/xstartup
```

<img width="221" height="24" alt="6-2" src="https://github.com/user-attachments/assets/4165a0c5-cb8b-4873-86c6-fb7f8f74fd27" />
Le script a ensuite été rendu exécutable :


### 6. Relance du Serveur VNC

Le serveur a été relancé pour appliquer la configuration, en autorisant les connexions externes (option `-localhost no`).

**Commande exécutée :**

```bash
vncserver :2
```

<img width="451" height="55" alt="7" src="https://github.com/user-attachments/assets/1ed82df9-0450-4b31-a101-578b8ef0497e" />

---

## Partie 2 : Connexion depuis une Machine Cliente

### 1. Installation du Client VNC

Sur la machine cliente sous **Windows**, nous avons téléchargé le client **TigerVNC Viewer** (version stand-alone).

### 2. Connexion au Serveur VNC

La machine virtuelle Ubuntu a été configurée avec un accès réseau par pont (Bridged), lui attribuant l'adresse IP `192.168.1.11`. La connexion a été initiée vers le port 5902 (correspondant au display `:2`).

**Adresse saisie dans TigerVNC Viewer :** `192.168.1.11:5902`

<img width="474" height="188" alt="8-1" src="https://github.com/user-attachments/assets/eb0d97c4-7f17-4a66-8047-62aff05a594e" />


<img width="338" height="176" alt="8-2" src="https://github.com/user-attachments/assets/1cb2c24b-d4cd-4fe7-8f10-df19eb01da3a" />


### 3. Test de la Connexion

Une fois le mot de passe saisi, l'environnement de bureau XFCE est apparu avec succès sur la machine Windows. Les interactions (ouverture du terminal, clics) fonctionnent parfaitement.

<img width="959" height="502" alt="8-3" src="https://github.com/user-attachments/assets/21c35d37-1515-4b3b-a3c5-42f1c90c3833" />


<img width="535" height="449" alt="8-4" src="https://github.com/user-attachments/assets/4250387c-e925-4506-b102-24ff2176f62c" />


---

## Partie 3 : Sécurisation de la Connexion VNC avec un Tunnel SSH

### 1. Configuration du Tunnel SSH

Pour chiffrer le trafic VNC, un tunnel SSH a été créé depuis l'invite de commande Windows. La commande redirige le port local 5902 de Windows vers le port 5902 de la machine Ubuntu.

**Commande exécutée sur Windows (CMD) :**

```bash
ssh -L 5902:localhost:5902 diarra@192.168.1.11
```

<img width="718" height="457" alt="9" src="https://github.com/user-attachments/assets/97cb5c09-0558-4dd3-90c7-83f3528b5452" />


Après saisie du mot de passe Ubuntu, le tunnel a été établi.

### 2. Connexion au Serveur VNC via le Tunnel

Le client TigerVNC a été configuré pour se connecter à l'adresse locale (localhost) sur le port 5902.

**Adresse saisie :** `localhost:5902`

La connexion a réussi. Bien que l'interface soit identique, toutes les données transitent désormais de manière chiffrée par le tunnel SSH.

<img width="347" height="137" alt="10-1" src="https://github.com/user-attachments/assets/369b9cea-9d74-4437-b5f2-a9283da95d5d" />


<img width="958" height="506" alt="10-2" src="https://github.com/user-attachments/assets/9576cfba-67a7-4682-ad71-299b29dc3aec" />


### 3. Vérification du Chiffrement

Pour prouver que la connexion passe bien par SSH, la commande `who` a été exécutée dans le terminal Ubuntu. Celle-ci affiche une connexion active provenant de l'adresse IP de la machine Windows (`192.168.1.13`), confirmant le passage par le tunnel.


<img width="401" height="74" alt="11" src="https://github.com/user-attachments/assets/02eb11ba-d4df-4671-a840-9c39cdcac53b" />



-

## Conclusion

Ce TP a permis de mettre en place une solution complète de contrôle à distance. Nous avons non seulement configuré un serveur TigerVNC avec un environnement XFCE, mais également surmonté des problématiques liées aux versions récentes d'Ubuntu (conflits Wayland/DBus). Enfin, l'utilisation d'un tunnel SSH a permis de s'assurer que la connexion distante est sécurisée et chiffrée, répondant ainsi aux exigences de sécurité d'un accès administrateur à distance.
