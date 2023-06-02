Auteur : **Carlier Logan**


Classe : **2TM-MES-1**



-----------
# Identification des risques


Une fois déployé, notre service mail peut être sujet à plusieurs attaques, dont celles ci : 

* SPAM : Envoi de courriers non sollicités, ce qui ralentit les serveurs mails et engendre la saturation des boîtes mails. Il peut aussi être source de phishing.

* (D)DoS : Denis of Services. Il se peut que notre serveur mail ne puisse répondre à une trop grosse quantité de mail. C'est de cette manière qu'on parvient à faire du Dos, en envoyant une quantité suffisamment grande de données pour que le serveur ne parvienne pas à suivre et plante.

* Phishing : Il s'agit d'envoi de mail malveillant visant à tromper les utilisateurs afin de récupérer des informations personnelles sur lui. Ces informations peuvent être par exemple son nom d'utilisateur ou encore son mot de passe. Ces emails de phishing peuvent sembler de confiance provenant d'entreprise d'apparence légitime, diminuant de la sorte la vigilance des victimes pensant avoir à faire à un mail officiel. Un autre moyen de faire du phishing consiste en l'envoi de lien cliquable malveillant ou encore de pièces jointes frauduleuses.

* Spoofing : ceci consiste à se faire passer pour quelqu'un d'autre en usurpant l'adresse email d'autres utilisateurs. Cette attaque peut mener à d'autres attaques, comme par exemple des attaques de phishing en utilisant l'adresse email d'apparence inoffensive.

* Man in the middle : cette attaque consiste à se positionner entre deux communications. L'attaquant récupère tous les paquets échangés et les usurpe afin de récolter toutes les données que les deux personnes s'envoient sans se faire prendre. Il falsifie les paquets afin que les serveurs mail ne remarquent rien.

* Attaque par brut force : cette attaque consiste, à l'aide d'un logiciel, à tester tous les mots de passe possible pour une adresse email afin de parvenir à trouver le mot de passe correspondant à celui de l'adresse email. 

# Identification des biens à protéger

Nous devons protéger les éléments suivants: 

- Le service de mail en lui même
- Les comptes des utilisateurs 
- Les mails des utilisateurs dans leurs boites mails
- La confidentialité du contenu des mails

# Contre-mesure des risques identifiés ci-dessus

Pour nous protéger des attaques citées auparavant, nous pouvons mettre en place différentes choses:

* (D)DoS :

Pour nous protéger contre les attaques DDoS, nous pouvons installer fail2ban afin de bloquer les utilisateurs après un nombre de tentatives ratés lors de la connexion. Fail2ban banni l'adresse ip de l'utilisateur si le nombre de tentatives autorisées est atteint, l'empêchant le fait de surcharger le trafic arrivant sur notre serveur.

* SPAM :

Afin de nous protéger contre le spam, nous pouvons installer **[spamassassin](https://fr.wikipedia.org/wiki/SpamAssassin)**. Il s'agit d'une logiciel permettant de lutter contre le spam. Il est à installer et configurer sur notre machine. Spamassassin se base sur des tests sur le contenu et les objets de chaque mail. A la fin des tests, le mail obtient un certain nombre de point. Plus ce nombre est élevé, plus le mail à des chances d'être du spam ([7](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-7)).

* Chiffrement :

Afin d'éviter qu'un attaquant puisse comprendre le contenu d'un message si ce dernier est intercepté, il nous faut du chiffrement. Nous pouvons ajouter, par exemple, un certificat TLS afin de chiffrer notre communication. D'autre méthodes sont également possibles, comme le fait de passer par du chiffrement avec S-MIME ou PGP.

* SPF, DMARC et DKIM :

Ce sont tous 3 des mécanismes afin d'éviter le spam. Ils possèdent tous des fonctionnalités qui sont détaillées dans la configuration ci dessous.

* Open relay :

Open relay est un serveur acceptant de répondre à toutes les demandes d'envoi d'email, même celles provenant d'en dehors du domaine. Ceci est problématique car il peut donc être générateur de spam, et par conséquent être blacklisté également.
Nous devons le configurer afin que ce dernier ne soit pas Open relay



# Tableau récapitulatif des risques 

--------

Menace | Probabilité | Impact | Estimation du risque | Contre-mesure
--- | ------------- | ---------- | -------------- | -------------
SPAM | +++ | ++ | élevé | spam assassin / DKIM / DMARC / SPF 
DOS | ++ | +++ | élevé | Configuration du firewall chez l'hébergeur / fail2ban sur le VPS
Man in the middle | + | ++ | élevé | chiffrement des données


- Pour ce qui est de la menace du SPAM, il est essentiel que notre serveur mail ne soit pas générateur de spam. Si cette possibilité se produisait, notre serveur mail devrait sans trop de doute être blacklisté rendant l'envoi de mail impossible, car bloqué. Les emails envoyés de notre domaine peuvent aussi être notifiés en tant que spam, posant problème quant à la pleine utilisation de notre service ([6](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-6)).
- Niveau DoS, il est nécessaire que notre serveur mail soit disponible, afin de pouvoir l'utiliser tout simplement. La mise en place de mesure de sécurité pour le protéger est donc plus que primordial.
- Afin d'empêcher l'intrusion d'individu lors de la communication entre deux utilisateurs de notre serveur mail, il est nécessaire que les communications soient chiffrés, rendant leurs interprétations beaucoup plus compliquéess.



# Mise en place de la sécurité


## SPF

Pour la configuration de SPF, c'est relativement facile. Nous avons simplement rajouter à notre fichier de zone un champs TXT qui précise les adresses autorisées à émettre un mail de notre domaine : 


``` @       IN      TXT      "v=spf1 ip4:172.17.0.4 ip4:172.17.0.1 ip4:51.254.96.106 -all" ```

Dans notre cas, nous n'autorisons que les containers et notre VPS à envoyer des mails aux noms du domaine

-----

Preuve de l'implémentation de SPF pour notre domaine : mmes-1.ephec-ti.be

![image](https://github.com/Ma-Leclercq/Admin2/assets/64102236/acae80a6-9a5c-4c84-ab5d-85fa7cc25f08)

[source](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-4) + cours théorique

## DMARC

Pour configurer DMARC, nous avons également ajouter au fichier de zone un champ TXT précisant quoi faire en cas de problème de validation des mails. 

Voici le champs TXT pour DMARC que nous avons implémenter dans le cadre du projet : 

```_dmarc  IN      TXT     "v=DMARC1; p=reject; pct=100; rua=mailto:logan@mmes-1.ephec-ti.be"```

### v=DMARC1 

Il précise la version de DMARC à utiliser. Ici, nous utilisons la version 1

### p  

Il précise quoi faire du mail problématique. Plusieurs options sont possibles: 

- reject : rejet du mail problématique
- quarantaine : mise en quarantaine du mail problématique
- none : aucune mesure n'est prise en compte et les messages ne sont pas examinés.

### pct

Précise le pourcentage de filtrage des mails entrants

### rua 

Il précise la personne à qui envoyer le rapport d'erreur lors de la non validation d'un email.


-----

Preuve de l'implémentation de DMARC pour notre domaine : mmes-1.ephec-ti.be

![image](https://github.com/Ma-Leclercq/Admin2/assets/64102236/f0a3461b-a006-4e93-9a4f-7c5e1bbf5533)

[source](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-5) + cours théorique

## DKIM

Pour DKIM, ce fût réellement très compliqué pour l'implémenter. 
Nous y sommes cependant parvenu. Afin de configurer DKIM, nous devons installer **opendkim**

```apt install opendkim```


Par la suite, nous testons le service, afin de vérifier que ce dernier se lance bien. A l'aide de la commande 

``` service opendkim start ```

nous ne sommes jamais parvenu à le lancer. C'est pourquoi nous avons installé **systemctl**

```apt install systemctl```

Par la suite, grâce à systemctl, nous sommes parvenu à lancer le service (_systemctl start opendkim_). Il faut à présent le configurer.

Nous commençons par créer un dossier nommé **opendkim**.

C'est à l'intérieur de celui ci que nous allons créer les fichiers nécessaires à la mise en place d'opendkim.

1) Nous commençons par nous rendre dans ce dossier et nous utilisons la commande pour nous générer une paire de clé nécessaire à opendkim: 

```opendkim-genkey -s mail -d mmes-1.ephec-ti.be```

Cette commande nous crée deux clés. Une nommée _mail.private_  et l'autre _mail.txt_.

2) Nous changeons l'appartenance de la clé privée pour l'utilsateur **opendkim**: 

```chown opendkim:opendkim mail.private```

* résultat:  
![image](https://github.com/Ma-Leclercq/Admin2/assets/64102236/6b923e46-c6aa-425f-9c40-82791d9b54e8)


3) Nous récupérons le contenu du fichier **mail.txt**

Nous allons coller le contenu de cette clé dans notre fichier de zone de notre SOA public.

exemple: 
![image](https://github.com/Ma-Leclercq/Admin2/assets/64102236/54ebafc7-a3f8-45aa-8577-e372aa07d9ff)


4) Passons à la configuration de notre fichier de configuration d'opendkim

On édite le fichier /etc/opendkim.conf et nous l'adaptons à notre projet (à priori, toutes les lignes changées sont identiques à tous les projets opendkim, aucune ligne changée n'est uniquement pour notre domaine)

Le fichier opendkim.conf est disponible [ici](https://github.com/Ma-Leclercq/Admin2/blob/main/mail/opendkim/opendkim.conf).

5) Nous allons éditez le fichier /etc/default/[opendkim](https://github.com/Ma-Leclercq/Admin2/blob/main/mail/opendkim/opendkim)

Nous mettons en commentaire la ligne 20 et décommentons la ligne 24 : SOCKET=inet:12345@127.0.0.1

6) Création du fichier [TrustedHosts](https://github.com/Ma-Leclercq/Admin2/blob/main/mail/opendkim/TrustedHosts)

Nous nous rendons dans le répertoire **/etc/opendkim** et nous créons le fichier TrustedHosts, puis nous l'éditons: 

```
127.0.0.1
localhost
*.mmes-1.ephec-ti.be
``` 

Ce fichier que nous avons inclus dans le fichier opendkim.conf précise les hôtes de confiances liés à notre service DKIM

7) Création du fichier [KeyTable](https://github.com/Ma-Leclercq/Admin2/blob/main/mail/opendkim/KeyTable) 

Dans ce fichier, nous allons préciser l'emplacement de la clé privé: 

```mail._domainkey.mmes-1.ephec-ti.be mmes-1.ephec-ti.be:mail:/etc/opendkim/mail.private```

Encore une fois, KeyTable est à inclure dans notre fichier opendkim.conf

8) Création du fichier [SigningTable](https://github.com/Ma-Leclercq/Admin2/blob/main/mail/opendkim/SigningTable) 

Dans ce fichier, nous allons ajouter le contenu suivant: 

``` *@mmes-1.ephec-ti.be	dkimkey._domainkey.mmes-1.ephec-ti.be ```

9) Changement dans /etc/postfix/[main.cf](https://github.com/Ma-Leclercq/Admin2/blob/main/mail/postfix/main.cf)

Ajout de ces 4 lignes à la fin du fichier main.cf afin de finaliser l'installation de DKIM et d'opendkim: 

``` 
milter_protocol = 6
milter_default_action = accept
smtpd_milters = inet:127.0.0.1:8892
non_smtpd_milters = inet:127.0.0.1:8891
```

----

10) Vérification

Nous redémarrons à présent le service postfix et opendkim, et nous pouvons constater qu'opendkim est convenablement configuré:

![image](https://github.com/Ma-Leclercq/Admin2/assets/64102236/ec302a48-9184-4077-9c8c-0c7898cc96c4)

Comme on peut le voir, opendkim a bien signé le mail, ce qui confirme la configuration de DKIM

[source](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-2)

## Chiffrement

Pour le chiffrement, nous avons utilisé **certbot** afin d'obtenir un certificat, et de l'utiliser lors des échanges afin de les chiffrer.

Nous pouvons aller vérifier STMPS avec la commande suivante ([8](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-8)):

```
openssl s_client -starttls smtp -connect mail.mmes-1.ephec-ti.be:25
```

Résultat:

![image](https://github.com/Ma-Leclercq/Admin2/assets/64102236/ad6b146d-517d-4828-b798-ff65317e7306)

Et quand nous envoyons un mail à un serveur mail (dans cet exemple gmail), nous pouvons voir que notre mail est bien chiffré:

![image](https://github.com/Ma-Leclercq/Admin2/assets/64102236/24f336e5-b8ad-485b-97b6-02913ac980c4)

[source](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-1)


## Spamassassin

Il s'agit d'un logiciel permettant de lutter contre le spam. Il est à installer et configurer sur notre machine. Spamassassin se base sur des tests sur le contenu et les objets de chaque mail. À la fin des tests, le mail obtient un certain nombre de point. Plus ce nombre est élevé, plus le mail a des chances d'être du spam

étapes de configuration de spamassassin: 

1) Mise à jour du système

```apt update && apt upgrade -y```

2) Installation de spamassassin

```apt install spamassassin spamc -y```


3) Test de spamassassin

Avant d'aller plus loin, nous allons vérifier que spamassassin est correctement installé et que nous sommes capables de lancer le service.

4) Créations d'une compte et d'un groupe spamassassin

Nous passons à la création d'un group appelé __spamd__ et nous lui ajoutons l'utilisateur __spamd__ :


```
groupadd spamd	
useradd -g spamd -s /usr/sbin/nologin -d /var/log/spamassassin -m spamd
```

5) Configuration de spamassassin

```
nano /etc/default/spamassassin
``` 

Notre fichier spamassassin est disponible [ici](https://github.com/Ma-Leclercq/Admin2/blob/main/mail/spamassassin/spamassassin)


Nous allons ensuite éditer le fichier **/etc/spamassassin/local.cf** :


```
nano /etc/spamassassin/local.cf
```


Notre fichier local.cf est disponible [ici](https://github.com/Ma-Leclercq/Admin2/blob/main/mail/spamassassin/local.cf)

6) Intégration de spamassassin dans postfix

Pour ce faire, nous devons éditer le fichier : **/etc/postfix/master.cf**


```
nano /etc/postfix/master.cf
```

Notre fichier master.cf est disponible [ici](fichier /etc/postfix/master.cf)

7) Redémarrage des services 

Afin de tester notre nouvelle configuration, nous devons redémarrer nos services : 

```
systemctl restart spamassassin
```

et

```
service start postfix
```

8) Finition


Pour finir, nous changeons les permissions du fichier postfix : 

``` 
chmod -R 755 /etc/postfix
```

-------

9) Validation

Afin de valider la configuration de spamassassin, nous allons envoyer un mail contenant du spam afin de vérifier que notre serveur mail le détecte bien comme spam.

Le corps de l'en-tête sera le suivant : 

```
XJS*C4JDBQADN1.NSBN3*2IDNEN*GTUBE-STANDARD-ANTI-UBE-TEST-EMAIL*C.34X
```

* Résultat: 

![image](https://github.com/Ma-Leclercq/Admin2/assets/64102236/a0c08eee-723c-4247-b458-482c159737a2)


Comme nous pouvons le voir, ce mail a bien été détecté comme spam.

[source](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-3)

## Non Open Relay

Nous voyons bien, grâce à l'outil [MXToolBox] que notre serveur mail n'est pas Open Relay :

![image](https://github.com/Ma-Leclercq/Admin2/assets/64102236/3de7584d-776f-40ca-9ba7-6da0286ebeb2)

[source](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-mail)

-------

# Validation de la sécurité

Grâce à [MXToolBox](https://mxtoolbox.com/), nous pouvons vérifier la sécurité de notre serveur mail. On peut retrouver le rapport [ici](https://mxtoolbox.com/SuperTool.aspx?action=mx%3ammes-1.ephec-ti.be&run=toolpage).

Comme on peut le constater, notre service mail est bien protéger.


## Au long terme


Pour assurer la disponibilité et l'efficacité de notre service dans le temps, nous devons :

- Bien mettre à jour nos version de logiciels, serveurs mail ainsi que notre système d'exploitation. En effet, beaucoup de mise à jour corrigent les vulnérabilités connues, rajoutant une couche de sécurité.
- Surveiller les logs. Ils possèdent l'activité de notre service mail. Les consulter permet donc de se rendre compte des éventuels problèmes, et nous permettra de les résoudre rapidement.
- Nous devons également s'assurer d'effectuer régulièrement des sauvegardes en cas de soucis. En effet, le fait d'avoir des points de restore récent permet de rétablir le service après une attaque ou une défaillance matérielle.
- Aller régulièrement consulter les services d'analyse, tel que MXToolBox afin de prendre, de manière récurrente, connaissance des faiblesses potentielles de notre service mail.
- Mettre à jour les certificats TLS
---------

Analyse réalisée par Logan Carlier
