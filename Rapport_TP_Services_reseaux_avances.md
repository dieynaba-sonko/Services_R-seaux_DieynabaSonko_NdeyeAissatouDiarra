# Rapport TP : Mise en place du protocole SSH

**Université Cheikh Anta Diop de Dakar**
Ecole Supérieure Polytechnique
Département Génie Informatique
2025-2026

**Participantes :**

- Ndèye Aïssatou Diarra
- Dieynaba Sonko

---

## 1. Installation du serveur SSH

Dans un premier temps, nous avons installé le serveur OpenSSH sur la machine Linux faisant office de serveur à l'aide de la commande `sudo apt install openssh-server`. Nous avons ensuite activé et démarré le service SSH avec `sudo systemctl enable ssh` et `sudo systemctl start ssh`, afin qu'il soit opérationnel et qu'il démarre automatiquement à chaque boot. La capture suivante montre l'état du service après son démarrage.

> 📷 *[Capture : `sudo apt update`, `sudo apt install openssh-server`, `apt policy openssh-server`]*
>
> 📷 *[Capture : `sudo systemctl start ssh` et `sudo systemctl status ssh` — service `active (running)`, `enabled`]*

Pour vérifier que le serveur SSH était bien en écoute, nous avons exécuté la commande `netstat -anp | grep -w 22`. Le résultat affiché confirme que le port 22 est en état LISTEN en IPv4 (`0.0.0.0:22`) et en IPv6 (`:::22`), et que le processus `sshd` est bien le service qui écoute sur ce port. Cela atteste que le serveur est prêt à accepter des connexions SSH.

> 📷 *[Capture : installation de `net-tools` puis `netstat -anp | grep -w 22`]*

---

## 2. Connexion SSH depuis le client

La machine serveur disposait de l'adresse IP `192.168.1.17`, comme le montre la sortie de la commande `ip a` sur l'interface `enp0s3`. Depuis le client Windows, nous nous sommes connectés au serveur avec la commande `ssh sonko@192.168.1.17`.

> 📷 *[Capture : sortie de `ip a` sur le serveur]*
>
> 📷 *[Capture : connexion `ssh sonko@192.168.1.17` depuis le client Windows]*

---

## 3. Configuration des clés SSH (authentification par clé)

Afin de sécuriser et d'automatiser les connexions, nous avons généré une paire de clés SSH avec la commande `ssh-keygen -t ed25519`. Cette commande crée une clé privée et une clé publique dans le répertoire `~/.ssh/`. La capture montre la présence du fichier `id_ed25519.pub`, qui correspond à la clé publique.

> 📷 *[Capture : exécution de `ssh-keygen -t ed25519`]*
>
> 📷 *[Capture : liste des dossiers montrant le répertoire `.ssh`]*

La capture suivante montre la présence du répertoire caché `.ssh` dans le dossier de l'utilisateur sur la machine cliente, qui est l'emplacement par défaut des clés SSH.

> 📷 *[Capture : contenu de `C:\Users\hp\.ssh` (`id_ed25519`, `id_ed25519.pub`, `id_rsa`, `id_rsa.pub`, `known_hosts`, …)]*

La capture suivante montre le transfert de la clé publique depuis le serveur Linux vers le client Windows. À l'aide de la commande `scp` (secure copy), nous avons récupéré le fichier `id_ed25519.pub` situé dans le répertoire `.ssh` de l'utilisateur `sonko` sur le serveur (`192.168.1.17`) pour le copier dans le dossier local `C:\Users\hp\` du client. La barre de progression indique que le transfert a été effectué avec succès à 100%.

```
scp sonko@192.168.1.17:/home/sonko/.ssh/id_ed25519.pub C:\Users\hp\
```

> 📷 *[Capture : transfert `scp` à 100 %]*

La capture suivante illustre la mise en place du serveur Web Apache sur la machine Linux. Nous avons démarré le service avec la commande `sudo systemctl start apache2`, puis vérifié son état avec `systemctl status apache2`. Le terminal affiche que le service est bien `active (running)` et `enabled`, confirmant que le serveur Apache fonctionne correctement.

> 📷 *[Capture : `systemctl status apache2` — service actif]*

Enfin, la commande `curl -I http://127.0.0.1` a été utilisée pour tester le serveur localement. La réponse `HTTP/1.1 200 OK` (avec l'en-tête `Server: Apache/2.4.58 (Ubuntu)`) prouve que le serveur Web répond correctement aux requêtes HTTP sur le port 80.

> 📷 *[Capture : résultat de `curl -I http://127.0.0.1`]*

Cette capture illustre le test du tunnel SSH depuis la machine cliente via un navigateur web. En accédant à l'adresse `http://localhost:1024`, nous atteignons la page d'accueil par défaut du serveur Apache (« It works! »). Cela prouve que le trafic HTTP est correctement redirigé à travers le tunnel SSH chiffré vers le port 80 du serveur distant, sans avoir à exposer directement le serveur web sur le réseau.

> 📷 *[Capture : navigateur sur `localhost:1024` affichant « Apache2 Default Page »]*

Cette capture illustre la préparation de la base de données MariaDB sur le serveur Linux. Dans un premier temps, nous avons vérifié l'installation du paquet `mariadb-server` via la commande `apt install`, qui indique que la version la plus récente est déjà installée. Nous avons ensuite démarré et activé le service avec `sudo systemctl enable --now mariadb`.

Nous avons tenté de créer un utilisateur de test (`test` avec le mot de passe `pass123`) et de lui accorder tous les privilèges à l'aide d'une commande `mysql -e`. Cependant, comme le montre le terminal, cette commande a retourné une erreur (`ERROR 1396 (HY000)`).

Enfin, nous avons vérifié que le serveur de base de données était bien opérationnel. La commande `systemctl status mariadb` confirme que le service est `active (running)`. Nous avons également vérifié l'écoute du port par défaut de MariaDB (3306) en arrière-plan pour nous assurer qu'il était prêt à recevoir des connexions.

> 📷 *[Capture : installation de MariaDB, erreur 1396 et statut du service]*

Cette capture montre la création et l'initialisation de la base de données sur le serveur. À l'aide d'un bloc de commandes SQL exécuté via `sudo mysql`, nous avons créé une base de données nommée `tp_ssh`, ainsi qu'une table `etudiants` contenant deux colonnes (`id` et `nom`). Nous y avons inséré deux enregistrements (« Sonko » et « Bousso »). Nous avons ensuite accordé les privilèges sur cette base spécifique à l'utilisateur `test` (créé précédemment). Enfin, la commande `mysql -u test -ppass123 -e "SELECT * FROM tp_ssh.etudiants;"` permet de vérifier que l'utilisateur `test` peut se connecter et interroger la base avec succès : le terminal affiche bien les deux lignes insérées, confirmant que la base est prête à être utilisée à travers le tunnel SSH.

```sql
CREATE DATABASE IF NOT EXISTS tp_ssh;
USE tp_ssh;
CREATE TABLE IF NOT EXISTS etudiants (id INT PRIMARY KEY AUTO_INCREMENT, nom VARCHAR(50));
INSERT INTO etudiants (nom) VALUES ('Sonko'), ('Bousso');
GRANT ALL ON tp_ssh.* TO 'test'@'localhost';
FLUSH PRIVILEGES;
```

```
mysql -u test -ppass123 -e "SELECT * FROM tp_ssh.etudiants;"
```

| id | nom    |
|----|--------|
| 1  | Sonko  |
| 2  | Bousso |

> 📷 *[Capture : création de la base `tp_ssh` et résultat du `SELECT`]*

---

## 4. Tunnel SSH en ligne de commande

Cette capture illustre l'établissement du tunnel SSH depuis le client Windows vers le serveur Linux. Nous avons utilisé la commande :

```
ssh -L 1024:127.0.0.1:80 sonko@192.168.1.17
```

Le paramètre `-L` indique la création d'un tunnel local : le port `1024` de la machine cliente sera redirigé vers l'adresse `127.0.0.1` (le serveur lui-même) sur le port `80` (le serveur web Apache). Après authentification, le message d'accueil d'Ubuntu s'affiche et le prompt `sonko@sonko-VirtualBox:~$` confirme que la session SSH est ouverte et que le tunnel est actif. Tant que cette fenêtre de terminal reste ouverte, le tunnel reste opérationnel.

> 📷 *[Capture : commande `ssh -L 1024:127.0.0.1:80 sonko@192.168.1.17` et session ouverte]*

Cette capture illustre le test du tunnel SSH pour le protocole de base de données. Depuis le client Windows, nous avons utilisé le client MySQL en ligne de commande pour nous connecter à la base de données distante en spécifiant l'adresse locale `127.0.0.1` et le port `3307` (qui correspond au port local redirigé vers le port 3306 de MariaDB sur le serveur via un tunnel SSH). Après avoir saisi le mot de passe de l'utilisateur `test`, la connexion est établie avec succès : le message de bienvenue de MariaDB s'affiche et indique la version du serveur Ubuntu.

```
mysql -h 127.0.0.1 -P 3307 -u test -p
```

Nous avons ensuite exécuté la commande `USE tp_ssh;` pour sélectionner la base de données, puis `SELECT * FROM etudiants;`. Le résultat affiché (les lignes « Sonko » et « Bousso ») confirme que nous accédons aux données distantes de manière totalement transparente et sécurisée, comme si la base de données était installée localement sur la machine Windows. Le trafic MySQL a bien transité à travers le tunnel SSH chiffré.

```
mysql> USE tp_ssh;
Database changed
mysql> SELECT * FROM etudiants;
+----+--------+
| id | nom    |
+----+--------+
|  1 | Sonko  |
|  2 | Bousso |
+----+--------+
2 rows in set (0.048 sec)
```

> 📷 *[Capture : connexion `mysql` via `127.0.0.1:3307` et résultat du `SELECT`]*
