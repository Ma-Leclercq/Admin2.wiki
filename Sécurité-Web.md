# Identification des risques

* Injection SQL
* Attaques XSS 
* Un mauvais contrôle d'accès

# Contre mesure des risques identifiés 

Nous avons configuré nos sites web publiques en HTTPS en générant un certificat SSL avec Certbot.

Pour ce faire nous avons suivis les étapes suivantes : 
* apt install python3-certbot-apache : cette commande permet d'installer certbot
* certbot --apache : cette commande permet à certbot de configurer les sites web en HTTPS et de générer un certificat SSL

Afin de sécuriser les manipulations que le serveur web peut faire sur la base de données, les droits du serveur web sur la base de données sont limités. En effet, la connexion à la base de données se fait via un user dont les droits lui permettent juste de lire les données. De plus la connexion à la base de données via ce user n'est possible que depuis l'ip du serveur web. La base de données n'est donc accessible que par le serveur web.

