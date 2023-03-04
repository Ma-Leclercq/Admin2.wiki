# Besoin Techniques
Mr Cooper aimerait : 
* Que l'entreprise fournisse une adresse mail à tous ses employés au format "nom.prenom@woodytoys.be"
* Disposer de 2 adresse mails génériques contact@woodytoys.be, redirigée chez la secrétaire et b2b@woodytoys.be, redirigée sur les commerciaux
* Que les employés puissent envoyer et consulter leurs mails à l'aide d'un client mail classique de type lourd et qu'ils puissent aussi le faire à distance

# Identification et comparaison des solutions possibles

## SMTP (Simple Mail Transfer Protocol)

### SendMail 
SendLail est très flexible supportant un large éventail de moyens de transfert de mail. Cependant, ses plus gros défauts sont sa lenteur, sa complexité et sa capacité à gérer les erreurs difficiles.

* Fiabilité sur l'envoi de mail
* Peu de bande passante requise
* Capacités de transfert d'e-mails personnalisées
* Utilisation des fichiers de configuration pour contrôler la configuration de la messagerie


### Citadel
Il est très simple d'utilisation, possède une très haute flexibilité et a de bonnes performances

* Calendrier partagé
* Messagerie instantanée
* Un livre d'adresse pratique
* Planificateur
* Stockage de fichiers
* SSL/TLS
* OpenSSL
* POP/IMAP, SMTP

### Exim
Exim est l'un des agent SMTP les plus flexible, il a été conçu pour envoyer les messages le plus rapidement possibles. Ce qui en fait son plus gros défaut car il a une mauvaise gestion de file d'attente donc, ne supporte pas l'envoi de grande quantité de mail

* Authentification externe
* Prend en charge plusieurs DB
* SSL/TLS
* Straightforward configuration, customization, and task management
* Fonction de scan local
* Filtrage des messages à l'échelle du système
* Traitement des messages

### Postfix
C'est l'agent le plus puissant et est par défaut sur Ubuntu, MacOs et CentOS.

* Contrôle des courriers indésirables
* Prend en charge plusieurs DB
* Rapide et sécurisé
* L'administration est flexible
* Management des logs pratiques
* Défense contre les bots de spam
* Filtreur
* Configuration des notifications de status

### QMail
C'est l'un des plus utilisés, une des meilleures alternatives à Sendmail. Il est centré sur la sécurité des utilisateurs.

* Prend en charge QMT
* Tourne sur plusieurs OS tels que Linux et MacOS
* Gestion des listes de diffusion personnalisées et prise en charge de la prévention automatique des boucles de diffusion

# Comparatif

Programme | Prix | Doc | OS 
--- | --- | --- | ---
SendMail | OpenSource | Très complète | Linux - Windows
Citadel | OpenSource | Complète | Unix
Exim | OpenSource | Très complète | Unix
Postfix | OpenSource | Très complète | Unix - MacOs
QMail | Logiciel Libre | Complète | Unix

# Source
Titre | Lien
--- | ---
1. 14 Best Mail Servers for Linux | https://cloudzy.com/best-linux-mail-servers/
2. 12 Best Self-Hosted Email Server Platforms to Use | https://geekflare.com/self-hosted-email-server/
3. 19 Free open-source email servers for enterprise and individuals | https://medevel.com/list-os-mail-server/
4. Sendmail Wikipedia | https://fr.wikipedia.org/wiki/Sendmail
5. Exim - Wikipédia | https://fr.wikipedia.org/wiki/Exim
6. Postfix - Wikipédia | https://fr.wikipedia.org/wiki/Postfix
7. QMail - Wikipédia | https://fr.wikipedia.org/wiki/Qmail