Auteur : **Carlier Logan**


Classe : **2TM-MES-1**

--------

# Configuration du mail: 

Afin d'initialiser notre serveur mail, nous avons créé un Dockerfile sur base d'une image debian, à laquelle nous avons demandé d'installer postfix.

Vous pouvez consulter le Dockerfile [ici](https://github.com/Ma-Leclercq/Admin2/blob/main/mail/Dockerfile).

Pour créer un container docker, voici les étapes à suivre: 

1) Nous devons nous rendre dans le répertoire ou nous avons créé le fichier Dockerfile

2) Une fois dedans, nous exécutons la commande suivante : 

```
docker build -t mail .
```

Cette dernière crée une image docker dans le répertoire dans lequel nous sommes (à l'aide du ., précisant que nous voulons créer l'image docker sur base du Dockerfile présent dans le répertoire dans lequel nous nous trouvons).

L'option -t précise le nom que nous voulons donner à notre image docker, dans ce cas-ci, mail.

3) Lancer notre image docker dans un container docker : 

```
docker run -d --name=mail -p 110:110 -p 143:143 -p 25:25 -p 587:587 -p 993:993 mail
``` 

Cette commande crée un container docker appelé mail (--name=mail) sur base de l'image docker mail (le "mail" à la fin de la commande précise l'image sur laquelle nous nous basons afin de réaliser le container docker)

L'option -p port:port permet de forwarder les ports du VPS vers les ports du container docker. Ainsi, le trafic arrivant sur un port spécifique (ici 110, 143, 25, 587 ou 993) est redirigé vers les ports du container docker afin qu'il puisse exécuter ce qu'on lui demande.

Une fois la commande exécutée, nous avons un container docker tourant sur notre machine sur base d'une image docker elle-même sur base d'un Dockerfile. 


## Configuration de postfix

La configuration de postfix est assez simple. Nous avons implémenté ce service grâce aux nombreux tutoriels disponibles sur internet. 

Etapes : 

1) Installation de postfix: 

Étant donné que nous avons installé postfix à l'aide du Dockerfile, il nous a juste fallu configurer les fichiers postfix nécessaires pour faire fonctionner le service.

Le seul fichier de configuration de postfix est [ici](https://github.com/Ma-Leclercq/Admin2/blob/main/mail/postfix/main.cf). En effet, pour ce service, nous n'avons dû configurer qu'un seul fichier (main.cf) avec les informations propres à notre domaine.

2) Vérification

2.1) Afin de vérifier le service postfix nouvellement configurer, nous allons commencer par créer un user et un mot de passe qui lui est associé.

```
adduser louis
```

Nous suivons les étapes d'ajout d'un user en sélectionnant un mot de passe et les options que l'on désire.

2.2) Nous pouvons ensuite essayer d'envoyer un mail à notre nouvel utilisateur: 

```telnet mail.mmes-1.ephec-ti.be 25```

exemple: 

![image](https://github.com/Ma-Leclercq/Admin2/assets/64102236/997f3fda-13ab-4658-83b7-194171e7add8)

Dans cet exemple, nous avons envoyé un email de _logan@mmes-1.ephec-ti.be_ à _louis@mmes-1.ephec-ti.be_.

2.3) Récupération du mail

Afin d'aller récupérer le mail sur le compte de Louis, nous nous connexion à son utilisateur Unix.

Nous nous rendons ensuite dans: 

```
/home/louis/Maildir/new
```

- Nous possédons tous les nouveaux mails dans ce dossier. En faisant un ls, nous pouvons consulter qu'un fichier est présent, et quand on le lit (à l'aide de cat), nous obtenons le contenu du mail que nous avons envoyé.

**Vérification:**


![image](https://github.com/Ma-Leclercq/Admin2/assets/64102236/26fac7af-c195-4c9d-a485-87ea33ab845a)


-----

Voici la configuration de notre service postfix. Voici les sources utilisées pour la réalisation de ce service (postfix) : [1](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-1)

## Configuration de dovecot

Pour la configuration de dovecot, nous avons eu plus de mail. 

Nous avons suivi bon nombre de tutoriels avant d'y arriver. Nous avons tous de même su déployer ce service. 

Vous retrouverez la configuration [ici](https://github.com/Ma-Leclercq/Admin2/tree/main/mail/dovecot). 

Etapes: 

1) Installation de Dovecot: 

Pour commencer, rendez-vous dans le container mail de notre projet:

```
docker exec -ti mail /bin/bash
```

Une fois dedans, installer dovecot: 

```
apt install dovecot-core dovecot-imapd dovecot-pop3d dovecot-lmtpd
```

2) Configuration de dovecot

Afin de commencer la configuration de dovecot, nous suivons les étapes suivantes:

2.1) [dovecot.conf](https://github.com/Ma-Leclercq/Admin2/blob/main/mail/dovecot/dovecot.conf)

Dans ce fichier (/etc/dovecot/dovecot.conf), nous précisons uniquement les protocoles que nous autorisons: 

```
protocols = pop3 imap smtp
```
2.2) 10-mail.conf

Nous allons ensuite configurer les fichiers se trouvant dans le dossier conf.d. Nous commençons par le fichier 10-mail.conf.

Dedans, nous précisons l'emplacement des boîtes mail ainsi que d'autres informations supplémentaires nécessaires liées aux mails eux-mêmes.

Le fichier de configuration est disponible [ici](https://github.com/Ma-Leclercq/Admin2/blob/main/mail/dovecot/10-mail.conf).

2.3) 10-auth.conf

Ce fichier contient les autorisations de connexion à notre service mail. On peut retrouver son contenu [ici](https://github.com/Ma-Leclercq/Admin2/blob/main/mail/dovecot/10-auth.conf)

2.4) 10-master.conf

Ce fichier contient des informations globales sur le service mail, comme les ports à l'écoute par exemple. Ce fichier est retrouvable [ici](https://github.com/Ma-Leclercq/Admin2/blob/main/mail/dovecot/10-auth.conf)

3) Vérification

Une fois tout ceci configuré, nous pouvons redémarrer notre service et le tester:

```
service dovecot reload
```

Pour le tester, nous pouvons nous connecter sur le port 110 de notre serveur mail:

![image](https://github.com/Ma-Leclercq/Admin2/assets/64102236/56ddf694-a103-422c-9799-e27d9a29a776)

Dans cet exemple, on se connecte bien au port 110 de notre service mail afin de se connecter à notre boîte mail à l'aide de nos identifiants (utilisateur et mot de passe de l'utilisateur) afin d'y accéder, et de les lire.

Nous pouvons également vérifier que nous pouvons nous connecter à une application de messagerie mail à l'aide de notre compte, afin de vérifier que l'on reçoit bien les emails.

Dans l'exemple ci-dessous, nous avons utilisé l'application ThunderBird afin d'aller consulter nos mails:

![image](https://github.com/Ma-Leclercq/Admin2/assets/64102236/fe8d6efa-bda1-4f44-9ce4-95bf18f0b699)


--------
Voici les sources utilisées pour la réalisation de ce service (dovecot) : [1](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-1)

Analyse réalisée par Logan Carlier


