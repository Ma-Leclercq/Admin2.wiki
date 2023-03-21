Auteur : **Carlier Logan**


Classe : **2TM-MES-1**

--- 
# Analyse d'hébergement Cloud


Il existe différents types d’hébergement. Avant de choisir une solution parmis les fournisseurs, il faut bien choisir de quel type d'hébergement nous avons besoin. Cette première analyse ci dessous reprend les différentes solutions d'hébergement existant: 


## **1)	Le cloud public :**

Permet d’héberger ses données dans des data center industriels accessible simplement et administré par des société privées tels que microsoft, google, OVH .. Les serveurs sont accessible publiquement, en libre-service, dans n’importe quel terminal connecté à internet. L’ensemble des ressources sont mutualisé entre tous les utilisateurs
L’un des avantages du cloud public réside dans sa simplicité et la rapidité de sa mise en œuvre
Il sagit de la meilleure solution d’obtenir un système informatique très opérationnel et efficace.

## **2)	Le cloud privé :**


Permet d’héberger ses données sur des serveurs dédiées aux besoin d’une seule entreprise. L’un de
ses avantages et son haut niveau de sécurité. Cela convient particulièrement aux exigences des
entreprises ayant des contraintes de confidentialité ou de protection de données élevées et voulant
maitrise la chaine de sécurisation elles même.
Cette solution est souvent créer par les entreprise sur leurs propres data center, afin d’offrir à leurs collaborateurs/utilisateurs un accès à ce dernier.


## **3)	On premise :**


Consiste à héberger physiquement les serveurs dans ses propres locaux. Besoin de posséder l’ensemble du matériel serveur afin de réaliser ce type d’hébergement. L’un des avantages et d’avoir le contrôle total des données que l’entreprise possède. Un autre avantage est que les serveurs sont toujours disponible peut importe la connecte internet. Le niveau de sécurité de cette méthode est logiquement maximal.

## **4)	Hébergement externalisé :**

Consiste à faire héberger ses serveurs dans un data center professionnel, géré et managé par un prestataire de services numériques. Il consiste à faire fonctionnel un seul serveur physique en plusieurs serveurs virtuels. On arrive à ce résultat via l’intermédiaire d’un Hyperviseur, comme vu en cours.

[Source](https://www.exodata.fr/hebergement-cloud-entreprise) reprenant les différents types d'hébergement



Au vue de cette analyse, nous pouvons affirmer que, pour le cadre de notre projet, ce qu’il nous est demander, c’est de réaliser ceci :

 ![type d'hébergement](https://user-images.githubusercontent.com/64102236/221421121-38f73b70-1fae-4bfb-9a83-2caba3e7b661.png)

Les services hébergés doivent donc être accessible en interne qu’en externe, par n’importe quel client.
Nous ne pouvons donc pas être en cloud privé, car impossible de donner l’accès à tous les visiteurs du site. Nous ne pouvons également pas héberger les services sur notre propre cloud (On premise) car nous ne disposons pas de nos serveurs propres. Il est donc impossible de faire de l’hébergement externalisé, car nous n’avons pas de serveur sur lequel installer un hyperviseur.

De plus, la solution du cloud public correspond parfaitement à notre objectif. C’est donc sur ce type d’hébergement que nous partirons. Au niveau du cloud public, nous avons plusieurs fournisseurs


# **Les différents fournisseurs d'hébergement cloud public :**

Les sites [Iphon]( https://www.iphon.fr/hebergeur/vps), [presse-citron](https://www.presse-citron.net/hebergeur/vps/) et [clubic]( https://www.clubic.com/pro/it-business/hebergement-site-web/hebergement-dedie-internet/article-850338-1-selection-meilleur-hebergement-vps.html) nous présente les meilleurs vps, et [Hostinger]( https://www.hostinger.fr/?utm_medium=affiliate&utm_source=aff5735&utm_campaign=98&session=102b150113bf9fafba26e247e7d13e), [OVH]( https://www.ovhcloud.com/fr/) et [PlanetHoster](https://www.planethoster.com/fr/Hebergements-World)se battent pour obtenir la meilleur place : 

Ils sont tous deux en tête du classement, et une étude plus approfondie de ces deux concurrent doit être faite afin de déterminer quel est le meilleur fournisseur.

Dans un premier temps, le cout de PlanetHoster nous a permis de rapidement le retirer de la liste ; à [35,41€](https://www.planethoster.com/fr/Serveurs-HybridCloud) pour un serveur dédié, le prix était trop élevé afin que nous puissions nous permettre de le sélectionné

### OVH vs Hostinger : 

Hostinger | OVH
--- | ------------- 
Disponibilité :
Temps de chargement de 300-400ms | Temps de chargement 2/3x supérieur à Hostinger
DataCenter minimum tier 3
Fonctionnalités et outils mis à disposition : 
Nom de domaine gratuit | Nom de domaine gratuit pendant 1 année
Certificats SSL offert | Protection anti DDOS
Utilisation de LiteSpeed 
Sauvegarde automatique
Stockage SSD
Support client :
Chat disponible 24h/24 et 7j/7 en français | service par téléphone, mais très lent
De nombreux guides | support client de meilleur qualité contre paiement mensuel supérieur
Tarif d’hébergement :
VPS apd de 3.95€/mois | VPS apd de 5.52€/mois


 ---
=> Au vue de cette comparaison, tout laisserait à croire qu'Hostinger est le choix parfait. Hélas, malgré les nombreux articles mettant en avant ses avantages, nous n'avons trouvé aucune offre "rentable" chez ce fournisseur. 

En effet, toute les offres proposées par les sites n'ont pas été trouvées. Au prix des tarifs, nous sommes partit chez OVH. 

Hostinger propose des offres au mois ou à l'année, mais pas par tanche de mois. Nous avons besoin d'un VPS pour une durée de 3mois.

OVH lui, nous proposes de louer un VPS pour des durées que l'on peut choisir. Nous avons donc pris pour une durée de 3mois, pour un prix plus avantageux (12.51€ pour la location d'un VPS pour une durée de 3mois, contre 8.99€ pour la location au mois chez Hostinger (sinon location pour une année, ne correspond pas à notre besoin).

Nous avons donc opter pour l'option de l'hébergeur chez OVH. 


Afin de récupérer le produit, les identifiants seront envoyés par mail à l'adresse email lié aux comptes ayant effectué l'achat.

Ils seront composé d'une adresse IP, un nom d'utilisateur et d'un mot de passe. Une fois disponible, nous devrons configurer l'authentification par clé SSH afin de sécuriser l'accès. Nous allons également ajouter ```fail2ban``` afin de lui ajouter une couche de sécurité supplémentaire.

--- 
[SOURCE](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#analyse-dhébergement-cloud-)