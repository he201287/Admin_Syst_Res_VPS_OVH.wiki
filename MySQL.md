**Introduction**

MySQL est un Système de Gestion de Bases de Données Relationnelles(SGBDR).

**Récupération de l'image docker**

Nous avons décider d'utiliser l'image suivante pour le projet: [centurylink/mysql](https://hub.docker.com/r/centurylink/mysql/).

C'est une image contenant mysql. Elle est optimisée pour être liée à une autre image ou à un autre conteneur, ce qui pourrait s'avérer très utile dans notre cas.

Pour récuper l'image de dockerhub, entrer la commande suivante:

    docker pull centurylink/mysql

Ensuite lancer le conteneur:

    docker run --name mysql -d -p 3306:3306 -e MYSQL_ROOT_PASSWORD=***** -e MYSQL_DATABASE=***** -e MYSQL_USER=***** -e MYSQL_PASSWORD=***** -v /srv/docker/mysql:/etc/mysql centurylink/mysql

*Veuillez noter qu'il faudra lancer un conteneur sans y monter de volume (s) au préalable pour copier les informations nécessaires.*

**Variables d'environnements**

La commande comprend plusieurs variables d'environnements:

  * MYSQL_ROOT_PASSWORD: Défini le mot de passe pour le compte root
  * MYSQL_DATABASE: Créer automatiquement la Db
  * MYSQL_USER: Créer un user, cet utilisateur aura accès à la db spécifiée dans MYSQL_DATABASE.
  * MYSQL_PASSWORD: Défini le mot de passe pour MYSQL_USER.

Pour rentrer dans le conteneur en mode shell:

    sudo docker exec -ti mysql bash

**Configuration**

La configuration de base est assez simple, il suffit de se rendre dans la directory /etc/mysql/ et d'y éditer le fichier  my.cnf. Il faudra trouver la ligne "bind-address", qui par défaut limite l'accès à la db au localhost 127.0.0.1. Il faudra donc remplacer cette valeur par l'ip du serveur à qui on voudra donner l'accès à la db.

**Application des modifications**

Nous avons encore les deux  mêmes options: 

Redémarrer mysql

    sudo /etc/init.d/mysql restart

Ou le Reload

    sudo /etc/init.d/mysql reload

**Sécurisation**

 *Attention, les étapes reprises ci-dessous sont spécifiques à iptables, voici un  [tutoriel](https://technique.arscenic.org/lamp-linux-apache-mysql-php/mysql-le-serveur-de-bases-de-donnees/article/acces-distant-a-un-serveur-mysql) expliquant un autre moyen de configuration, non repris dans nos explications.*

  *Ouverture des ports du firewall*
  
  Il faudra avoir accès au serveur mysql à travers le firewall. Le port par défaut du serveur étant le 3306, il faudra 
  entrer la commande suivante:

    sudo /sbin/iptables -A INPUT -i eth0 -p tcp --destination-port 3306 -j ACCEPT

  Elle aura pour effet d'ouvrir le port 3306 pour toutes les machines.
  Néanmoins, il sera préférable, pour la sécurité du serveur, de limiter l'accès à ce port à une addresse ip spécifique, 
  dans notre cas celle de notre serveur. 

  Cette commande autorisera la connection uniquement depuis l'adresse XXXX.XXXX.XXXX.XXXX:

    /sbin/iptables -A INPUT -i eth0 -s XXXX.XXXX.XXXX.XXXX -p tcp --destination-port 3306 -j ACCEPT

  Nous ne pourrons désormais nous connecter que depuis l'adresse XXXX.XXXX.XXXX.XXXX.

**Vérification de l'accès à la db**

Dans le conteneur, essayer de vous connecter à la db:

    mysql -h XXXX.XXXX.XXXX.XXXX -u User-p

Si votre configuration est correcte, vous devriez tomber sur l'application Mysql en ligne de commande sur le serveur.
Vous pouvez aussi vérifier la présence de db sur votre serveur, dans le cas où vous en auriez créé une.

    SHOW DATABASES; // Affiche les bases de données présentes sur le serveur
    USE db_name; // Utilise la base de données db_name

Voici un script minimaliste de création de table et d'insertion de données pour vérifier le bon fonctionnement de notre système:

    CREATE TABLE tbWoodenToys (
    toysId char(2) NOT NULL,
    toysName char(30) NOT NULL,
    toysPrice SMALLINT NOT NULL
    );

    INSERT INTO tbWoodenToys VALUES
    (01, "WoodenHorse", 75),
    (02, "WoodenBoat", 15),
    (03, "WoodenPlane", 19);

Pour vérifier la présence de la table et des données:

    SELECT * FROM TB_NAME; // Sélectionne toutes les données de la table TB_NAME