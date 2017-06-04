## POSTFIX

*Attention, les configurations reprises dans cette page ne sont qu'un exemple, il faudra donc l'adapter à votre cas.*

**Introduction**

Postfix est un serveur mail développé par Wietse Venema et est une alternative au programme sendmail.
Il se veut rapide, facile à configurer et administrer mais aussi sécuriser.

**Récupération de l'image docker**

Nous avons décider d'utiliser l'image suivant pour le projet disponible sur dockerhub au lien suivant: [tvial/docker-mailserver](https://hub.docker.com/r/tvial/docker-mailserver/). Vous pourrez trouvez plus d'information au lien suivant: [tomav/docker-mailserver](https://github.com/tomav/docker-mailserver) dans la partie wiki.

L'image contient un serveur mail postfix, elle dispose de plusieurs options et inclu un antivirus, un antispam, fail2ban et de nombreuses autres options que vous retrouverez sur le dockerhub de l'image disponible au lien repris ci-dessus.

Pour récupérer l'image de dockerhub, il suffit de rentrer la comande suivante:

    docker pull tvial/docker-mailserver:latest

Il faudra ensuite lancer le conteneur:

    docker run --name mail  -d --restart=always \
    -v /srv/docker/mail/maildata:/var/mail/ \
    -v /srv/docker/mail/mailstate:/var/mail-state/ \
    -v /srv/docker/mail/config/:/tmp/docker-mailserver/ \
    -h mail.com \
    -p 25:25 -p 143:143 -p 465:465 -p 587:587 -p 993:993 -p 110:110 -p 995:995 \
    -e ENVIRONMENT_VARIABLES=1 \
    tvial/docker-mailserver:latest

* -v monter un volume de la machine hôte sur le conteneur
* -h (container hostname), ici nous donnerons le nom du serveur mail
* -p ouvrir les ports nécessaires au bon fonctionnement de l'image
* -e utiliser pour activer les variables d'environnements disponibles pour le conteneur, nous listerons et expliquerons les plus importantes dans le points suivant

Pour rentrer dans le conteneur en mode console:

    sudo docker exec -ti nom/id_du_conteneur bash

**Variables d'environnements**

L'image que nous utilisons dispose de nombreuses variables d'environnements, nous détaillerons dans ce point les plus intéressantes et celles utilisées dans notre configuration de l'image.

Les variables utilisées dans notre cas sont:

* -e ENABLE_FETCHMAIL=1 //obligatoire pour activer fetchmail, c'est un MRA(Mail Retrieval Agent) permettant de transférer les mails depuis un MDA(Mail Delivery Agent) distant vers la machine locale en utilisant l'un des protocoles suivant(IMAP/POP). Nous utiliserons POP.
* -e ENABLE_POP3=1     //Pour activer pop3, nécessaire pour pouvoir utiliser fetchmail dans notre cas. Ce protocol permet de récupérer les mails en téléchargeant les messages.
* -e DMS_DEBUG=1       //Permet d'activer 

Il y a plusieurs variables assez intéressantes disponibles pour cette image:

* -e ENABLE_FAIL2BAN=1      //
* -e ENABLE_SPAMASSASSIN=1  //
* -e ENABLE_CLAMAV=1        //
* -e ENABLE_POSTGREY=1      //

*Les variables d'environnements sont désactivées par défaut, pour les activer, il suffit de les mettres à 1 de la même manière que dans l'exemple de la commande run*

**Configuration**

Un script existe pour vous aidez dans vos configurations, pour avoir la dernière version rentrer la commande suivante dans votre console:

    wget -q -O setup.sh https://raw.githubusercontent.com/tomav/docker-mailserver/master/setup.sh; chmod a+x ./setup.sh

Ce script vous permet par exemple d'ajouter, de retirer, d'afficher ou de modifier des utilisateurs pour votre mail ainsi que diverses options de configuration ou de débugage.

Pour obtenir de l'aide sur les options de commandes, exécuter le script sans options, vous devriez avoir la liste des options disponibles:

    ./setup.sh

Ce qui devrait vous renvoyer ceci:

    Usage: ./setup.sh [-i IMAGE_NAME] [-c CONTAINER_NAME] <subcommand> <subcommand> [args]
    
    OPTIONS:
    
      -i IMAGE_NAME     The name of the docker-mailserver image, by default
                    'tvial/docker-mailserver:latest'.
      -c CONTAINER_NAME The name of the running container.

    SUBCOMMANDS:

      email:
    
        ./setup.sh email add <email> <password>
        ./setup.sh email del <email>
        ./setup.sh email list

      config:

        ./setup.sh config dkim
        ./setup.sh config ssl
    
      debug:

        ./setup.sh debug fetchmail
        ./setup.sh debug show-mail-logs
        ./setup.sh debug inspect
        ./setup.sh debug login <commands>

L'image a besoin de 3 fichiers de configs pour avoir un fonctionnement basique sans erreur, ces fichiers seront monter en volume au chemin suivant /tmp/docker-mailserver/ dans un directory config.

Dans un premier temps, configurer deux utilisateurs pour pouvoir tester le mail par la suite, vous pouvez le faire à l'aide du script au dessus. A la suite de cette opération, un fichier postifx-accounts.cf reprenant les informations sur vos comptes mail devrait s'être généré.

Un fois vos utilisateurs créés, vous pourrez configurer votre DKIM(Domain Keys Indentified Mail), c'est une méthode d'authentification par cryptage pour déterminer si l'email entrant provient d'un système autorise et pour prévenir les spammers du vols d'identités d'entités légitimes(dans notre cas de compte mail).

Pour ce faire, utiliser le script setup.sh décris ci-dessus pour générer les clefs(Attention il vous faut impérativement avoir créer vos comptes mail au préalable). Une fois l'opération terminée, copier le contenu du fichier config/opendkim/keys/domain.tld/mail.txt présent dans votre fichier fraichement généré à la fin de votre fichier de zone (domain.tld.hosts). Vous devrez également rajouter un record MX dans ce fichier de zone reprenant les informations de votre serveur mail(pour cette partie, retournez voir la partie sur Bind).

Le troisième fichier est le fichier de configuration de fetchmail, fecthmail.cf. Il aura le schéma suivant pour une configuration avec le protocole POP3:

    poll 'pop3.example.com' proto pop3
    	    user 'username'
	    password 'secret'
	    is 'user@domain.tld'
	    ssl

*Il faudra répliquer cette configuration pour chaque utilisateur*

**Application des modifications**

N'oublier pas de relancer le service pour que les modifications de configuration soient prisent en compte:

    sudo /etc/init.d/postfix reload
    ou
    sudo /etc/init.d/postfix restart

*Ces deux commandes se font à l'intérieur du conteneur*

**Vérifications**

Vous pouvez vérifier le bon fonctionnement en testant l'envoi de mail avec la commande sendmail dans le conteneur ou avec telnet en dehors du conteneur.

Pour tout autres problèmes de configuration, je vous conseille de démarrer le conteneur avec la variable d'environnement DMS_DEBUG mise à 1 et d'effectuer la commande suivante: 

    docker logs nom/id_du_conteneur 
