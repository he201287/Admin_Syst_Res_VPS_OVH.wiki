# Groupe WT1
## WoodyToys Spécifications

**But du projet**

  Le but du projet est de mettre en place une infrastructure réseaux conformément aux spécifications d'une entreprise fictive. Pour ce faire, nous avons reçu l'accès à un VPS OVH que nous devons configurer pour mettre en place les différentes infrastructures. 

  Nous devons aussi utiliser docker pour la configuration des différentes infrastructures aux travers des images et conteneurs docker.
___

**Schéma logique**

![schema_Logique](https://github.com/he201287/Admin_Syst_Res_VPS_OVH/blob/master/Wiki_Files/schemaReseau.jpg)


Ceci est un schéma idéal de ce que devrait être le réseau de l'entreprise. Un firewall est mis en place pour filtrer tous le traffic entrant et sortant. Le serveur mail, la VoIP, le OwnCloud et le DNS sont isolés du reste des services pour assuré un certains niveau de sécurité. Côté serveur, un reverse proxy est mis en place, il redirigera les requêtes vers les serveurs internes et permet de ne pas les exposer directement. Côté client, un proxy est mis en place pour filtrer toutes les requêtes des employés.
___

**Schéma physique**

![Schema_Physique](https://github.com/he201287/Admin_Syst_Res_VPS_OVH/blob/master/Wiki_Files/SchemaPhysique.PNG)


___

Vous trouverez également notre rapport final ici : [rapport final](https://github.com/he201287/Admin_Syst_Res_VPS_OVH/blob/master/Wiki_Files/rapportFinalDocker.pdf)
