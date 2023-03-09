## **Schéma réseau** : 




![331593378_1269025130360272_854077276391366578_n](https://user-images.githubusercontent.com/64102236/224118665-381775c7-26c5-46ad-980d-aba75062c22d.png)

## **Justification du schéma** : 

Nous devons découper notre schéma réseau en 3 parties : Une trusted zone, une DMZ et une User Zone.

La trusted zone contient tous les éléments devant être protégé au maximum de l'extérieur. On y retrouve la base de données MySQL. Cette dernière doit être fort sécurisée ; elle contient toutes les informations de l'entreprise. Personne ne doit y avoir accès, à part le serveur web. C'est la raison pour laquelle elle se situe dans la trusted. MySQL écoute sur le port 3306.
Le DNS interne est également quelque chose d'important et qui demande un haut niveau de sécurité. Le fonctionnement interne de l'entreprise repose sur ce dernier, comme pour le résolver. 

La zone DMZ est la zone accessible depuis internet. C'est une zone dans laquelle on ne met donc pas d'élément important, afin d'éviter qu'on puisse facilement les attaquer.
On y retrouve donc un serveur web, un serveur mail ainsi que le DNS externe ; tous éléments dont les utilisateurs ont besoin afin de pouvoir accéder aux services de l'entreprise.

Pour finir, nous retrouvons une User Zone. Cette dernière est destinée aux employés de l'entreprise. Nous y retrouvons donc les différents services (Direction, Secrétariat, Compta, Commerciaux, Atelier et Hangar). Chaque service dispose de différents dispositifs (PC). Un switch est installé afin de gérer les flux (et éventuellement des Vlans).

Un firewall relie l'entreprise à internet afin de filtrer au maximum les requêtes provenant de l'extérieur, sécurisant déjà en partie l'entreprise. 