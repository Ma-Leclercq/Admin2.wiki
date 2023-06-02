# 1. Identification des fonctionnalités depuis le CdC 
Il y a trois sites web à héberger : 
* un portail Web public présentant ses produits (www.woodytoys.be)
* un site de vente en ligne réservé aux revendeurs (b2b.woodytoys.be)
* un site de gestion interne (ERP)

Le site vitrine est un site web statique en HTML et CSS tandis que les deux autres sites sont des sites web dynamiques en PHP/MySQL. Les deux derniers sites ont une base de données commune.

# 2. Identification des besoins techniques

Afin de réaliser les demandes du client, nous avons besoin d'un serveur web permettant l'hébergement de site web statique et dynamique.
Le serveur web doit être suffisamment performant pour supporter le trafic de chaque site. Le serveur web doit pouvoir être hébergé sur un OS linux.

# 3. Sélection du logiciel serveur WEB
## 3.1. Identification des critères de sélection 

Les critères de sélection du serveur WEB sont les suivants : 
* Adapter pour un site web dynamique
* Compatible avec PHP et MySQL
* Disponible sur Linux
* Performant 
* Sécurité

## 3.2. Identification de candidats
Les principaux logiciel de serveur WEB sont : 
* Apache
* Nginx
* IIS

## 3.3. Comparatif des logiciels serveurs DNS

Logiciel | Apache | Nginx | IIS
--- | --- | --- | ---
Disponible sur Linux | Oui | Oui | Non
Performance pour des requêtes statiques | 10000\s | 20000\s | \
Performance pour des requêtes dynamique | 108\s | Pas possible sur le web serveur | \ 
Hébergement d'un site dynamique | Possible |Pas possible | Possible 
Prix | Gratuit | Gratuit | Gratuit si on a Windows server
Open source | Oui | Oui | Non
Sécurité | Des correctifs de sécurité sont régulièrement publiés | Bien sécurisé et très bonne gestion des attaques DDOS | Bonne sécurité si bien configuré

## 3.4. Choix du logiciel répondant au besoin client

Nous avons choisi d'utiliser Apache comme Web serveur pour les raisons suivantes : 
* Apache permet comme IIS l'hébergement de site web dynamique sur le serveur
* Malgré qu'il soit moins performant que Nginx pour gérer des requêtes statiques, il permet l'hébergement de site web statique et dynamique sur le serveur Web
* Apache est disponible sur Linux contrairement à IIS qui n'est disponible que sur Windows
* Apache et Nginx sont gratuits
* Les trois serveurs web ont de bonnes caractéristiques concernant la sécurité
* Nginx ne permet pas l'hébergement de site web dynamique directement. En effet, nginx fonctionne comme un proxy pour les requêtes dynamiques. 

#Bibliographie

Titre | Lien 
--- | --- 
Wikipédia Serveur web | [lien](https://fr.wikipedia.org/wiki/Serveur_web)
NGINX vs. Apache : comparaison des architectures et des possibilités de configuration et d’extension | [lien](https://www.ionos.fr/digitalguide/serveur/know-how/nginx-vs-apache/#:~:text=Les%20serveurs%20Web%20open%20source,traitement%20basé%20sur%20les%20évènements.)
Nginx vs Apache : La comparaison des serveurs Web | [lien](https://kinsta.com/fr/blog/nginx-vs-apache/)
NGINX vs Apache – Choisir le Meilleur Serveur Web en 2023 | [lien](https://www.hostinger.fr/tutoriels/apache-vs-nginx)
How to setup PHP on Nginx with fastCGI (PHP-FPM) example | [lien](https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/Nginx-PHP-FPM-config-example#:~:text=After%20the%20restart%2C%20PHP%20is,renders%20properly%20on%20the%20server.&text=This%20creates%20the%20most%20basic,World”%20example%20you%20could%20create.)
Comparatif Apache vs Nginx: Lequel est meilleur ? | [lien](https://www.tophebergeur.com/blog/comparatif-apache-vs-nginx/#:~:text=Comme%20l%27architecture%20de%20NGINX,plus%20de%201000%20connexions%20simultanément.)
IIS vs Apache – which server platform is best for you? | [lien](https://www.comparitech.com/net-admin/iis-vs-apache/)


Louis Guiot

