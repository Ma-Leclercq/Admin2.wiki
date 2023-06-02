

# Identification des risques

* Injection SQL
* Attaques XSS 
* Un mauvais contrôle d'accès
* DDOS
* Defacing
* Man in the middle

# Identification des biens à protéger

* La disponibilité des sites web
* Les informations de la base de données
* La connexion avec les utilisateurs

# Tableau récapitulatif des risques

|Menace|Probabilité|Impact|Estimation du risque|Contre-mesure|
|-|-|-|-|-|
|Injection SQL|++|+++|+++|WAF, vérification données, limiter droits|
|Attaques XSS|+++|++|+++|WAF, vérification données, limiter droits|
|Un mauvais contrôle d'accès|++|++|++|moindre privilège, authentification solide, restreindre l'accès aux ressources|
|DDOS|+++|+++|+++|parefeu, mitigation DDOS, reverse proxy|
|Defacing|+|++|+|mise à jour, backup, authentification solide|
|Man in the middle|+|+++|++|HTTPS|


# Contre mesures pour les menaces définies ci-dessus 

* ## Injection SQL : 

L'injection SQL consiste à insérer des instructions SQL malveillantes dans des champs de saisie ou des paramètres d'une requête, dans le but de manipuler ou de compromettre la base de données.

Pour se protéger des injections SQL, il y a plusieurs solutions : 
* Il faut vérifier les données entrées par l'utilisateur dans un formulaire
* Limiter les utilisateurs et leurs droits
* Utiliser un WAF (Web Application Firewall) pour bloquer les activités suspectes et les bots

* ## Attaques XSS : 

Une attaque XSS consiste à insérer du code malveillant, généralement du code JavaScript, dans des champs de saisie ou des zones de texte accessibles aux utilisateurs.

Les attaques XSS étant des attaques similaires aux injections SQL, les contre mesures appliquées pour se prémunir des injections SQL protègent aussi des attaques XSS

* ## Un mauvais contrôle d'accès : 

Un mauvais contrôle d'accès est une faille de sécurité dans un système ou une application qui permet à un utilisateur non autorisé d'accéder à des ressources ou à des fonctionnalités qui lui sont normalement restreintes. Cela peut se produire lorsque les mécanismes de contrôle d'accès, tels que les permissions, les rôles ou les niveaux d'accès sont mal implémentés ou mal configurés.

Pour protéger une infrastructure web, il faut avoir un bon contrôle d'accès. Pour ce faire, il y a plusieurs principes à respecter : 
* Appliquer le principe de moindre privilège
* Utilisez une authentification solide
* Restreindre l'accès aux ressources sensibles (Trusted zone)

* ## DDOS : 

DDOS est une attaque informatique visant à perturber le fonctionnement normal d'un réseau, d'un service en ligne ou d'un site web en submergeant ses ressources avec un trafic excessif.

Une attaque DDOS peut affecter un site web en le rendant indisponible ou en ralentissant ses performances. 
Pour se protéger des attaques DDOS les mesures suivantes peuvent être mise en place : 
* Installer un pare-feu en amont des serveurs
* Installer un service de mitigation DDoS
* Installer un reverse proxy pour filtrer le trafic et répartir la charge

* ## Defacing : 

Le defacing est une forme de cyberattaque qui consiste à altérer le contenu d'un site web sans autorisation. Cela se produit généralement lorsque des individus malveillants parviennent à pénétrer dans le système d'administration du site ou à exploiter des vulnérabilités de sécurité. Il n'y a pas de solution dédiée à se prémunir du defacing mais des bonnes pratiques permettent de s'en protéger. 

* Mises à jour régulières du site web
* Garder des backups du site web
* Un système d'authentification solide 

* ## Man in the middle : 
Man in the middle est une technique utilisée par des acteurs malveillants pour intercepter et altérer les communications entre un utilisateur et un site web auquel il tente d'accéder.
Une attaque Man in the middle peut se produire lorsque un attaquant intercepte les échanges web en se plaçant entre le client et le serveur. Pour se protéger de cette attaque, on peut mettre en place un chiffrement des données, par exemple via HTTPS.

# Contre mesures mises en en place 

* ## HTTPS : 

Nous avons configuré nos sites web publiques en HTTPS en générant un certificat SSL avec Certbot.

Pour ce faire nous avons suivis les étapes suivantes : 
* apt install python3-certbot-apache : cette commande permet d'installer certbot
* certbot --apache : cette commande permet à certbot de configurer les sites web en HTTPS et de générer un certificat SSL

* ## Droits sur la DB réduits : 

Afin de sécuriser les manipulations que le serveur web peut faire sur la base de données, les droits du serveur web sur la base de données sont limités. En effet, la connexion à la base de données se fait via un user dont les droits lui permettent juste de lire les données. De plus la connexion à la base de données via ce user n'est possible que depuis l'ip du serveur web. La base de données n'est donc accessible que par le serveur web.

# Sources : 

* https://www.vincentliefooghe.net/content/activer-un-accès-https-sur-apache
* https://www.oracle.com/fr/security/defacement-attaque-site.html
* https://en.wikipedia.org/wiki/SQL_injection
