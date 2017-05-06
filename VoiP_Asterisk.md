### **Introduction**

Un service de VoIP (Voix sur IP) sert à utiliser un service téléphonique via la connexion internet plutôt que de passer par une compagnie téléphonique. Nous avons implémenté ce genre de service dans notre infrastructure pour faciliter la téléphonie à travers l'entreprise fictive. 

### **Récupération de l'image docker**

Après de multiples tentatives différentes, nous avons décide d'opter pour une image assez simple avec une configuration plus libre. Le propriétaire de l'image explique également assez bien chaque étape du processus qu'on peut retrouver aux liens suivants : 

[image docker dougbtv](https://hub.docker.com/r/dougbtv/asterisk/)    
[repository github dougtv](https://github.com/dougbtv/docker-asterisk)

On peut donc récupérer cette image depuis dockerhub :  
 
    docker pull dougbtv/asterisk


### **Copie du github**  

Grâce aux fichiers de configurations déjà disponible sur le github, on peut lancer les container en montant des volumes sans devoir préalablement copier les fichiers de configurations. Pour ce faire, on doit cloner le repository github à l'aide de la commande suivante : 

    git clone https://github.com/dougbtv/docker-asterisk.git

### **Lancement du container**

On peut ensuite lancer le container avec les volumes. Attention, il y a ici une différence entre ce que nous allons faire et les instructions du wiki de dougbtv. Nous allons devoir configurer plus de fichiers donc monter plus de volumes. Voici la commande de lancement : 

    docker run \
    --name asterisk \
    -h asterisk \
    -p 4569:4569/udp \
    -p 5060:5060/udp \
    -p 10001:10001/udp \
    -v /home/steffi/asterisk/sip.conf:/etc/asterisk/sip.conf \
    -v /home/steffi/asterisk/rtp.conf:/etc/asterisk/rtp.conf \
    -v /home/steffi/asterisk/iax.conf:/etc/asterisk/iax.conf \
    -v /home/steffi/asterisk/extensions.conf:/etc/asterisk/extensions.conf \
    -v /home/steffi/asterisk/users.conf:/etc/asterisk/users.conf \
    -d dougbtv/asterisk

Les volumes existent donc sur les fichiers:
- sip.conf qui va nous permettre de configurer le protocole SIP
- rtp.conf pour configurer le protocole RTP
- iax.conf que nous n'allons pas configurer. Nous l'avons pris au cas ou nous décidons de travailler avec IAX
- extensions.conf va nous permettre de lier des extensions avec des utilisateurs et de décider ce qu'il se passe pour chaque extension
- users.conf que nous n'utilisons également pas dans ce cas précis

Les paramètres que nous avons utilisé lors de cette commande de lancement sont les suivants : 
- --name : permet de nommer le container
- -h : permet d'associer un hostname au container 
- -p : pour publier les ports du container sur l'hôte. Nous publions ici le port 4569 pour IAX, le port 5060 pour SIP et le port 10001 pour RTP
- -v : pour monter les volumes
- -d : pour le mode detached pour lancer le container en arrière plan (pour plus de sécurité)

### **Configuration**
**rtp.conf**

Celui-ci est un fichier de configuration assez simple. Nous ne devons configurer que les ports de début et de fin de RTP. Chaque communication RTP peut utiliser jusqu'à 4 port donc il faut quand même un certain range sans non plus laisser trop de ports disponibles. Le premier port du range doit être pair pour ne pas utiliser le port 10001. Le dernier doit être impair et asterisk utilisera quand même le suivant. 

    [general]
    rtpstart=10002
    rtpend=10029

C'est tout pour rtp.conf


**sip.conf**
**extensions.conf**



