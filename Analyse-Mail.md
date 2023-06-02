Leclercq Mathieu

# Besoins Techniques
Mr Cooper aimerait : 
* Que l'entreprise fournisse une adresse mail à tous ses employés au format "nom.prenom@woodytoys.be"
* Disposer de 2 adresses mails génériques contact@woodytoys.be, redirigée chez la secrétaire et b2b@woodytoys.be, redirigée sur les commerciaux
* Que les employés puissent envoyer et consulter leurs mails à l'aide d'un client mail classique de type lourd et qu'ils puissent aussi le faire à distance

Pour ce faire, il nous faudra donc un serveur SMTP pour l'envoi des messages et un serveur POP3/IMAP pour les récupérer et les lire

# Identification et comparaison des solutions possibles

## SMTP (Simple Mail Transfer Protocol)

### SendMail 
SendMail est très flexible supportant un large éventail de moyens de transfert de mail. Cependant, ses plus gros défauts sont sa lenteur, sa complexité et sa capacité à gérer les erreurs difficiles.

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

## POP3 (Post Office Protocol) / IMAP (Internet Message Access Protocol)
### Dovecot 
Il est considéré comme l'un des meilleurs serveur POP3/IMAP avec ses hautes performances.

* Mode d'authentification flexible
* Indexe les mailbox en toutes transparence
* Offre une compatibilité avec les outils de gestion de mailbox actuels
* Prend en charge plusieurs DB
* Permet la migration des données d'un serveur POP3 à un serveur IMAP
* Centré sécurité
* Admin Friendly

### hMailServer
Serveur SMTP, POP3 et IMAP assez puissant. Centré uniquement sur Windows

* Serveur SMTP, POP3 et IMAP
* Prend en charge plusieurs DB
* Prend en charge plusieurs domaines/alias
* SSL
* Anti-Spam
* Filtreur

### CyrusMailServer
C'est un serveur assez populaire faisant uniquement du IMAP

* Rapide
* Sécurisé 
* Prend en charge beaucoup de protocoles et de méthodes d'authentification
* Server-side filtreur de mail
* Grande évolutivité

### Apache James
Serveur POP3, IMAP, SMTP assez robuste et connu

* SMTP, POP3 / IMAP
* Beaucoup de moyen d'administrer
* Possibilité de créer ses propres code de traitement des mails
* Filtreur de spam
* Possibilité de classer les mails en fonction de critère

# Comparatif

## SMTP

Programme | Prix | Doc | OS 
--- | --- | --- | ---
SendMail | OpenSource | Très complète | Linux - Windows
Citadel | OpenSource | Complète | Unix
Exim | OpenSource | Très complète | Unix
Postfix | OpenSource | Très complète | Unix - MacOs
QMail | Logiciel Libre | Complète | Unix

## POP3 / IMAP

Programme | Prix | Doc | OS
--- | --- | --- | ---
Dovecot | OpenSource | Très complète | Unix
hMailServer | OpenSource | Complète | Windows
CyrusMailServer | OpenSource | Complète | Unix
Apache James | OpenSource | Complète | Needs Java

# Choix et justificatif
Ayant bien analysé toutes les possibilités, nous allons partir sur Postfix pour le SMTP car il est très populaire donc possède une très grande documentation, il est opensource donc gratuit, il tourne sur Linux. Il est orienté sur la sécurité ce qui en fait un serveur de premier choix. Cependant il ne gère que le SMTP (l'envoi de mail), c'est pourquoi il nous faut un serveur IMAP/POP3 pour pouvoir les consulter.

Pour ce qui est du serveur POP3/IMAP, il n'y a pas photo, Dovecot est celui qui se démarque le plus des autres. Il est très complet avec une grande communauté donc encore une fois beaucoup de doc. De plus, il est opensource et aussi orienté sécurité. Au niveau administration, vu qu'il est admin friendly, c'est assez facile de le gérer.

# Source
Titre | Lien
--- | ---
14 Best Mail Servers for Linux | https://cloudzy.com/best-linux-mail-servers/
12 Best Self-Hosted Email Server Platforms to Use | https://geekflare.com/self-hosted-email-server/
19 Free open-source email servers for enterprise and individuals | https://medevel.com/list-os-mail-server/
Sendmail Wikipedia | https://fr.wikipedia.org/wiki/Sendmail
Exim - Wikipédia | https://fr.wikipedia.org/wiki/Exim
Postfix - Wikipédia | https://fr.wikipedia.org/wiki/Postfix
QMail - Wikipédia | https://fr.wikipedia.org/wiki/Qmail
Dovecot - Wikipédia | https://fr.wikipedia.org/wiki/Dovecot
hMailServer |https://fr.wikipedia.org/wiki/HMailServer
Comparison of mail Servers | https://en.wikipedia.org/wiki/Comparison_of_mail_servers
Cyrus IMAP Server - Wikipédia | https://en.wikipedia.org/wiki/Cyrus_IMAP_server
Apache James - Wikipédia | https://en.wikipedia.org/wiki/Apache_James