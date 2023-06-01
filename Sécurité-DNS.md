# Identification des biens à protéger
Nous devons protéger plusieurs choses : 
* Les employés
* Le trafic DNS
* Les serveurs
* Les clients

# Identification des risques

Il existe plusieurs attaques possibles au niveau du DNS, voici quelques exemples : 

* **Cache Poisoning** : Fait d'implémenter de fausses informations dans le DNS dans le but de rediriger les clients vers des machines frauduleuses. ([4](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-4-1)) ([5](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-5-1))
* **(D)DoS** : Denis of Services. Il se peut que notre serveur ne puisse répondre à un trop grosse quantité de mail. C'est de cette manière qu'on parvient à faire du DoS, en envoyant une quantité suffisamment grande de données pour que le serveur ne parvienne pas à suivre et plante. ([1](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-1-1)) ([4](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-4-1))
* **ID Spoofing** : Fait de se faire passer pour le DNS pour le client et de rediriger celui-ci vers de faux sites afin de récupérer des informations ([4](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-4-1)) ([5](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-5-1))
* **Tunneling DNS** : Permet d'établir des communications avec des machines à travers un firewall en se faisant passer pour du trafic DNS (celui-ci est sensé ne pas/pas beaucoup contenir de données) ([4](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-4-1))

# Contre-mesures des risques identifiés
Pour empêcher/diminuer les attaques susmentionnées il existe plusieurs moyens : 

## Cache Poisoning ([4](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-4-1)) ([5](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-5-1))

* Signature des noms de domaine avec DNSSEC
* Vider le cache du DNS régulièrement
* Faire des Time to Live (TTL) moins long

## (D)DoS ([1](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-1-1)) ([4](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-4-1))

* Utiliser DNSSEC et ses clés ZSK KSK pour signer les données
* Réduire le temps des TTL pour que les requêtes restent moins longtemps dans le cache
* Vérification des configurations DNS

## Tunneling DNS ([3](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-3-1)) ([4](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-4-1))

* Renforcement de l'analyse du trafic DNS

## ID Spoofing ([4](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-4-1)) ([5](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-5-1))

* Mise en place de DNSSEC pour générer des ID aléatoirement compliqués

# Tableau récapitulatif des risques

Menace | Probabilité | Impact | Estimation du risque | Contre-mesure
--- | ------------- | ---------- | -------------- | -------------
Cache Poisoning | +++ | ++ | Important | vider le cache - DNSSEC - TTL moins long
(D)DOS | +++ | +++ | Important | Configuration du firewall chez l'hébergeur / fail2ban sur le VPS
ID Spoofing | ++ | ++ | Moyen | DNSSEC
Tunneling DNS | + | ++ | Moyen | Analyzer le trafic DNS

# Mise en place des contre-mesures ([2](https://github.com/Ma-Leclercq/Admin2/wiki/Bibliographie#source-2-1))

Pour se défendre face à ces attaques nous avons décidé de mettre DNSSEC en place.

## Configuration de DNSSEC

Pour commencer nous devons installer le package rng-tools-debian pour générer les clefs aléatoirement

```
apt install rng-tools-debian
```

Ensuite, nous rajoutons ces 2 lignes au fichier **/etc/default/rng-tools-debian** : 

```
HRNGDEVICE=/dev/urandom
RNGDOPTIONS="-W 80% -t 20"
```

Par la suite, nous allons démarrer ce "service"

```
/etc/init.d/rng-tools-debian
```

Après cela nous pouvons enfin nous attaquer à la création des clefs. Nous avons décider de les stocker dans le fichier **/etc/bind/keys** que nous devons créer : 

```
mkdir /etc/bind/keys
cd /etc/bind/keys
```

Pour générer les clefs KSK, nous devons exécuter la commande suivante (en étant bien dans le fichier /etc/bind/keys) :

```
dnssec-keygen -f KSK -a RSASHA256 -b 2048 -n ZONE mmes-1.ephec-ti.be
```

Ceci va nous générer 2 fichiers 
* Kmmes-1.ephec-ti.be.+008+23587.key  
* Kmmes-1.ephec-ti.be.+008+23587.private

C'est la paire de clefs public/private KSK

Ensuite, nous nous attaquons aux clefs ZSK

```
dnssec-keygen -a RSASHA256 -b 2048 -n ZONE mmes-1.ephec-ti.be
```

Ceci va générer 2 autres fichiers similaires aux autres
* Kmmes-1.ephec-ti.be.+008+28803.key
* Kmmes-1.ephec-ti.be.+008+28803.private

Après cela, nous devons indiquer à notre DNS d'inclure les 2 fichiers de clés publiques. Nous nous dirigeons donc vers **/etc/bind/db.mmes-1.ephec-ti.be** pour rajouter ces 2 lignes à la fin du fichier

```
$INCLUDE "/etc/bind/keys/Kmmes-1.ephec-ti.be.+008+23587.key";
$INCLUDE "/etc/bind/keys/Kmmes-1.ephec-ti.be.+008+28803.key";
```
Ensuite, nous revenons dans le dossier **/etc/bind/keys** pour signer la zone avec les 2 clefs grâce à la commande suivante : 

```
dnssec-signzone -e20240610030000 -t -g -k ./Kmmes-1.ephec-ti.be.+008+23587.key -o mmes-1.ephec-ti.be ../db.mmes-1.ephec-ti.be ./Kmmes-1.ephec-ti.be.+008+28803.key
```

* -e20240610030000 indique la date de d'expiration des clés sous la forme de **eYYYYMMDDHHMMSS**. 
* **-k ./Kmmes-1.ephec-ti.be.+008+23587.key** indique la clé publique KSK
* **-o mmes-1.ephec-ti.be** indique notre domaine
* **../db.mmes-1.ephec-ti.be** indique notre fichier de zone que DNSSEC va signer
* **./Kmmes-1.ephec-ti.be.+008+28803.key** indique la clé ZSK

Enfin, pour activer DNSSEC au sein de notre SOA, nous devons nous rendre dans le fichier **/etc/bind/named.conf** et rajouter la ligne de commande suivante dans les options 

```dnssec-validation yes;```

Et indiquer le nouveau fichier de zone signé en remplaçant le fichier de zone par le fichier de zone signé 

```
zone "mmes-1.ephec-ti.be" IN {
    type master;
    file "/etc/bind/db.mmes-1.ephec-ti.be.signed";
};
```

Et voilà DNSSEC est installé et la zone est dorénavant signée, maintenant il faut juste relancer le service 

```service named restart```

# Validation

Nous pouvons vérifier que notre DNSSEC a bien été mis en place grâce à la section [rrsig de MXToolBox](https://mxtoolbox.com/SuperTool.aspx?action=rrsig%3ammes-1.ephec-ti.be&run=networktools)

![image](https://github.com/Ma-Leclercq/Admin2/assets/71380249/daea86db-9bc4-4109-8a0c-3e946f3e6311)

Où bien encore, en utilisant [DNSSEC Analyzer](https://dnssec-analyzer.verisignlabs.com/mmes-1.ephec-ti.be)
![image](https://github.com/Ma-Leclercq/Admin2/assets/71380249/ab28012b-6e44-40d9-81bb-3a72335bf6bb)


Produit par Leclercq Mathieu