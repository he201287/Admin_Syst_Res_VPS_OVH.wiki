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

**Variables d'environnements**

L'image que nous utilisons dispose de nombreuses variables d'environnements, nous détaillerons dans ce point les plus intéressantes et celles utilisées dans notre configuration de l'image.

Les variables utilisées dans notre cas sont:

* -e ENABLE_FETCHMAIL=1 //obligatoire pour activer fetchmail, c'est un MRA(Mail Retrieval Agent) permettant de transférer les mails depuis un MDA(Mail Delivery Agent) distant vers la machine locale en utilisant l'un des protocoles suivant(IMAP/POP). Nous utiliserons POP.
* -e ENABLE_POP3=1     //Pour activer pop3, nécessaire pour pouvoir utiliser fetchmail dans notre cas. Ce protocol permet de récupérer les mails en téléchargeant les messages.
* -e DMS_DEBUG=1       //Permet d'activer 

*Les variables d'environnements sont désactivées par défaut, pour les activer, il suffit de les mettres à 1 de la même manière que dans l'example de la commande run*

**Configuration**

**Application des modifications**

**Vérifications**