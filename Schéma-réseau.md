## **Schéma réseau** : 



![333310805_6248833878470720_5071133956593272641_n](https://user-images.githubusercontent.com/64102236/224108891-bf2dddf6-f843-493a-b1c1-2bba0ffa58a1.png)

## # **Justification du schéma** : 

Nous devons découper notre schéma réseau en 3 parties : Une trusted zone, une DMZ et une User Zone.

La trusted zone contient tout les élements devant être protéger au maximum de l'extérieur. On y retrouve la base de données MySQL. Cette dernière doit être fort sécurisée ; elle contient toute les informations de l'entreprise. Personne ne doit y avoir accès, à part le serveur web. C'est la raison pour laquelle elle se situe dans la trusted. MySQL écoute sur le port 3306.
Le DNS interne est également quelque chose d'important, et qui demande un haut niveau de sécurité. Le fonctionnement interne de l'entreprise repose sur ce dernier, comme pour le résolver. 

La zone DMZ est la zone accessible depuis internet. C'est une zone dans laquelle on ne met donc pas d'éléments importants, afin d'éviter qu'on puisse facilement les attaquer.
On y retrouve donc un serveur web, un serveur mail ainsi que le DNS externe ; tous élements dont les utilisateurs ont besoin afin de pouvoir accéder aux services de l'entreprise.

Pour finir, nous retrouvons une User Zone. Cette dernière est destiné aux employés de l'entreprise. Nous y retrouvons donc les différents services (Direction, Secrétariat, Compta, Commerciaux, Atelier et Hangar). Chaque services disposent de différents dispositifs (PC). Un switch est installer afin de gérer les flux (et éventuellement des Vlans).

Un firewall relie l'entreprise à internet afin de filter aux maximums les requêtes provenant de l'extérieur, sécurisant déja en partie l'entreprise. 