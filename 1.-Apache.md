**Introduction**

Nous avons choisis un serveur Apache qui contiendra les 3 sites requis:
  * L'[acceuil](http://www.wt1.ephec-ti.be/) reprenant la présentation de l'entreprise
  * Un site de [vente](http://b2b.wt1.ephec-ti.be/)
  * Un [intranet](http://intranet.wt1.ephec-ti.be/) à la disposition des emloyés

**Récupération de l'image docker**

Notre conteneur apache est basé sur le conteneur suivant: 

  [eboraas/apache-php](https://hub.docker.com/r/eboraas/apache-php/)

Cette image est disponible sur dockerhub et peut être récupérée en effectuant un docker pull:
    
    docker pull eboraas/apache-php

Pour lancer le conteneur, il faudra utiliser la commande docker run:

    docker run -ti --name apache -p 80:80 -p 443:443 \
    -v /home/jbbonhomme/apache/www/:/var/www/ \
    -v /home/jbbonhomme/apache/log/apache2/:/var/log/apache2/ \
    -v /home/jbbonhomme/apache/etc/apache2/:/etc/apache2/ \
    -d eboraas/apache-php

Cette commande à plusieurs paramètre : 
  --name pour spécifier le nom du conteneur

  -p pour publier le port sur lequel tournera le conteneur

  -v pour monter des volumes de la machine hôte sur le conteneur (Attention vu que ces volumes seront vides au lancement du 
conteneur, il faudra au préalable lancer le conteneur sans volume pour copier les fichiers de configs du conteneur vers la 
machine hôte puis relancer le conteneur en montant les volumes) Les volumes permettent d'assurer une certaine persistence des données et facilitent le maintient et la modification des fichiers de configurations et la récupération des logs.

Pour rentrer dans le conteneur en mode shell, taper la commande suivante:
    
    sudo docker exec -ti apache bash

Cette commande est bien entendu réutilisable pour n'importequel conteneur, il suffira de remplacer le nom, dans ce cas-ci apache par le nom ou l'id du conteneur ciblé.

**Configuration**

## Apache Virtual Hosting

Nous avons choisi le virtual hosting par nom : L'association de plusieurs noms DNS à une seule addresse IP.

Dans /var/www, créer le dossier suivant:

    mkdir -p /var/www/wt1.ephec-ti.be/public_html/

Ce dossier comprendra un fichier index.html.

Il faut par la suite changer ses permissions:

    chown -R $USER:$USER /var/www/wt1.ephec-ti.be/public_html/

Nous pouvons maintenant passer à la création des virtuals host, pour cela
Dans **/etc/apache2/sites-available** et y créer le fichier wtx.ephec-ti.be.conf (ce sera le fichier dans lequel nous viendrons configurer le virtual host):

    nano wt1.ephec-ti.be.conf

Il y a plusieurs points important à relever:

  * <VirtualHost *:80> Via le port 80
  * ServerAdmin: adresse mail du webmaster
  * ServerName: <url du site>
  * ServerAlias: <autre possible du site>
  * DocumentRoot: pointe vers le site(données à afficher), dans notre cas index.html

    <VirtualHost *:80>

        # The ServerName directive sets the request scheme, hostname and port that
        # the server uses to identify itself. This is used when creating
        # redirection URLs. In the context of virtual hosts, the ServerName
        # specifies what hostname must appear in the request's Host: header to
        # match this virtual host. For the default virtual host (this file) this
        # value is not decisive as it is used as a last resort host regardless.
        # However, you must set it for any further virtual host explicitly.
        #ServerName www.example.com

        ServerAdmin webmaster@mail.com
        ServerName <url du site>
        ServerAlias <autre possible du site>
        DocumentRoot /var/www/<url du site>/public_html

        # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
        # error, crit, alert, emerg.
        # It is also possible to configure the loglevel for particular
        # modules, e.g.
        #LogLevel info ssl:warn

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

        # For most configuration files from conf-available/, which are
        # enabled or disabled at a global level, it is possible to
        # include a line for only one particular virtual host. For example the
        # following line enables the CGI configuration for this host only
        # after it has been globally disabled with "a2disconf".
        #Include conf-available/serve-cgi-bin.conf

    </VirtualHost>

Dans /etc/apache2/sites-available, créer un lien avec le fichier récemment crée grace à la commande suivante:

    a2ensite wt1.ephec-ti.be

Nous pouvons enfin placer notre site dans son répertoire.

Attention il faudra réittérer ces étapes pour les trois sites.

Il est important de noter qu'il faudra relancer le service apache pour que les modifications soient prises en comptes.
Pour se faire, rentrer dans le conteneur en shell et utiliser la commande suivante:

    service apache2 reload    