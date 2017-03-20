**Introduction**

Le service DNS(Domain Name Service) est un service permettant la traduction de noms d'hôtes/noms de domaines(FQDN fully Qualified Domain Name) en adresses IPv4. Par exemple, www.wt1.ephec-ti.be aura l'ip 193.168.0.1 . Cela nous permet donc de ne devoir se souvenir des adresses ip.

**Récupération de l'image docker**

Pour la partie DNS, nous avons choisis de nous basé sur l'image suivante:

[sameersbn/bind](https://hub.docker.com/r/sameersbn/bind/)

Nous pouvons récupérer l'image depuis dockerhub à l'aide de la commande suivante:

    docker pull sameersbn/bind:latest

Nous pouvons aussi la créer nous-même:

    docker build -t sameersbn/bind github.com/sameersbn/docker-bind

Le lancement du conteneur bind s'effectue à l'aide de la commande suivante:

    docker run --name bind -d --restart=always \
    --publish 53:53/tcp --publish 53:53/udp --publish 10000:10000/tcp \
    --volume /srv/docker/bind:/data \
    --env ROOT_PASSWORD=*****\
    sameersbn/bind:latest

Pour les options, préciser le port 53(tcp eet udp) et 10000(pour l'interface webmin) afin d'assurer de bon fonctionnement du conteneur.
Monter un volume pour assurer les fichiers de configurations.
ROOT_PASSWORD permet de définir un mot de passe root pour l'interface webmin.

Pour rentrer dans le conteneur:

    sudo docker exec -ti bind bash

**Configuration**

Le [Tutoriel de Samir Naik](www.damagehead.com/blog/2015/04/28/deploying-a-dns-server-using-docker/) peut s'avérer utile pour la configuration de bind.

Pour le fichier de zone, éditer le fichier named.conf.local

    zone "wt1.ephec-ti.be" IN {
        type master;
        file "/etc/bind/db.wt1.ephec-ti.be";
    };

Cette modification aura pour effet de faire de Bind un serveur maître.

Dans le fichier named.conf.options ==> rajouter l'ip du dns google, c'est une solution assez simple et rapide pour mettre en place notre système.

Dans /srv/docker/bind/bind/lib# créer le fichier wt1.ephec-ti.be.hosts:

     nano wt1.ephec-ti.be.hosts

        $ttl 43200
	wt1.ephec-ti.be.	IN	SOA	ns.wt1.ephec-ti.be. j.bonhomme.students.ephec.be. (
				2017031201			; Serial
				10800				; Refresh
				3600				; Retry
				604800				; Expire
				43200 )				; Negative Cache TTL
	@       IN      NS      ns.wt1.ephec-ti.be.
        NS      IN      A       ipAddr	
        www     IN      A       ipAddr

*Attention ce fichier de zone n'est qu'un exemple, il faudra biensur l'adapter à votre configuration*

Le numéro de série est par convention nommé de la manière suivant: AAAA/MM/JJ/NUM(l'année, le jour, le mois et un nombre à 2 chiffres représentant le nombre de fois que le fichier aura été modifier). Il sera incrémenté à chaque changement du fichier de zone, si plusieurs changements successifs surviennent, une seule incrémentation suffira. Il permet au NS(name server) de savoir si le fichier de zone a été modifier ou non.

On retrouve la liste des NS de la zone dans la partie inférieur du fichier de configuration. Leur nombre, adresse ip et nom dépendront de vous et de votre propre configuration.

**Validations et Reload de bind**

Pour vérifier la validité des fichiers de zones:

Rentrer dans le conteneur et introduiser la commande suivante,

    named-checkzone wt1.ephec-ti.be /var/lib/bind/wt1.ephec-ti.be.hosts

Cette dernière devrait renvoyer si votre configuration est valide: 

    zone wt1.ephec-ti.be/IN: loaded serial 2017031201
    OK

N'oublier pas de relancer le service pour que les modifications soient prisent en compte:

    sudo /etc/init.d/bind9 restart

ou simplement reload:

    sudo /etc/init.d/bind9 reload

Ces deux commandes se font à l'intérieur du conteneur.