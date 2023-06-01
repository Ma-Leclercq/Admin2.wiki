# Configuration des services internes
## Docker-compose
Pour implémenter les services internes, nous avons choisi de travailler avec un docker-compose. Il nous faut donc l'installer

```
apt install docker-compose
```

Ceci nous permet de gérer plusieurs containers et réseaux docker au sein d'un seul fichier.

Dans les services internes, il nous faut :

* [RESOLVER](https://github.com/Ma-Leclercq/Admin2/tree/main/intranet/RESOLVER)
* [SOA-INTERNE](https://github.com/Ma-Leclercq/Admin2/tree/main/intranet/SOA)
* [WEB-INTERNE](https://github.com/Ma-Leclercq/Admin2/tree/main/intranet/WEB)
* [Poste direction](https://github.com/Ma-Leclercq/Admin2/tree/main/intranet/USERS/direction)
* [Poste secrétariat](https://github.com/Ma-Leclercq/Admin2/tree/main/intranet/USERS/secretariat)
* [Poste commerciaux](https://github.com/Ma-Leclercq/Admin2/tree/main/intranet/USERS/commerciaux)
* [Poste hangar](https://github.com/Ma-Leclercq/Admin2/tree/main/intranet/USERS/hangar)
* [Poste atelier](https://github.com/Ma-Leclercq/Admin2/tree/main/intranet/USERS/atelier)
* [Poste comptabilité](https://github.com/Ma-Leclercq/Admin2/tree/main/intranet/USERS/compta)

Pour gérer tous ces fichiers de configuration différents, nous avons besoin d'un fichier [docker-compose.yml](https://github.com/Ma-Leclercq/Admin2/blob/main/intranet/docker-compose.yml)

* services: liste de tous les services composant le docker-compose
* resolver: nom du service 
* build: configuration du container (le Dockerfile sur lequel il se base, s'il y en a un)
* context: l'emplacement de là où il doit aller pour chercher sa configuration
* dockerfile: le nom du Dockerfile (ici Dockerfile)
* ports: liste des ports (forwarding ici) utilisés par le container
* networks: liste des réseaux auxquels le container sera connecté (ici local)
* ipv4_address: adresse IP au sein du réseau susmentionné
* volumes: bind mount avec le VPS (fichier qu'il va copié et faire un dossier "partagé")
* container_name: nom du container
* dns: adresse ip par défaut du container

 Nous avons dû au préalable créer des Dockerfiles pour chaque service et postes de notre réseau interne(SOA, Resolver, etc...) 

## DNS Interne
### RESOLVER
Pour créer un réseau interne il nous faut un résolveur capable de résoudre **UNIQUEMENT** les requêtes (récursives ou non) de l'intranet et de les forwarder vers le SOA Interne. Il peut aussi forwarder les requêtes, qui ne sont pas en direction de l'intranet, sur le DNS 8.8.8.8

Pour ce faire, nous avons décidé de partir sur bind9. Nous avons donc créé un [Dockerfile](https://github.com/Ma-Leclercq/Admin2/blob/main/intranet/RESOLVER/Dockerfile) installant toutes les fonctionnalités nécessaires

Par la suite, nous devons renseigner qu'il n'autorise que le réseau interne à lui faire des requêtes, cela se trouve dans le fichier de conf [/etc/bind/named.conf](https://github.com/Ma-Leclercq/Admin2/blob/main/intranet/RESOLVER/named.conf) : 

```
        allow-query {
                172.16.0.0/24;
                192.168.0.0/24;
                192.168.1.0/24;
                192.168.2.0/24;
                192.168.3.0/24;
                192.168.4.0/24;
                192.168.5.0/24;     
        };

        allow-recursion {
                172.16.0.0/24;
                192.168.0.0/24;
                192.168.1.0/24;
                192.168.2.0/24;
                192.168.3.0/24;
                192.168.4.0/24;
                192.168.5.0/24;
        };
```

Ensuite, nous devons lui dire que les requêtes (acceptées) doivent être forwarder chez le SOA Interne 

```
zone "intranet.mmes-1.ephec-ti.be" {
    type forward;
    forwarders { 172.16.0.3; };
    forward only;
};
```

Voilà, le resolver est fini.

### SOA Interne

Pour un bon réseau interne, il faut aussi un SOA qui se charge de la résolution des requêtes DNS de la zone intranet.

Il nous faut donc un container capable de gérer ça, nous avons donc créé un [Dockerfile](https://github.com/Ma-Leclercq/Admin2/blob/main/intranet/SOA/Dockerfile), lui aussi sous bind9

Par la suite, nous devons lui dire qu'il est le serveur d'autorité de la zone "intranet.mmes-1.ephec-ti.be" dans le fichier [/etc/bind/named.conf](https://github.com/Ma-Leclercq/Admin2/blob/main/intranet/SOA/named.conf). 

```
zone "intranet.mmes-1.ephec-ti.be" IN {
    type master;
    file "/etc/bind/intranet.mmes-1.ephec-ti.be";
};
```
ATTENTION : pas de récursion car c'est un SOA

Ensuite, nous devons créer son fichier de zone contenant toutes les informations sur celle-ci (RR, TTL, etc...)
Nous avons choisi de créer le fichier sous le nom de [intranet.mmes-1.ephec-ti.be](https://github.com/Ma-Leclercq/Admin2/blob/main/intranet/SOA/intranet.mmes-1.ephec-ti.be)

Il suffit, enfin, de redémarrer le service 
```service named restart```

## WEB Interne
Il nous fallait aussi un site web de l'intranet, nous avons donc créé un [Dockerfile](https://github.com/Ma-Leclercq/Admin2/blob/main/intranet/WEB/Dockerfile) faisant tourner une image de apache2

Ensuite, il faut créer le fichier de configuration du site web. Nous nous rendons dans le dossier /etc/apache2/sites-available.
Nous avons décidé de changer le fichier de configuration 000-default.conf déjà en place (nous aurions pu créer un autre fichier et le renseigner comme source mais c'était plus rapide pour nous) en y ajoutant cette [configuration](https://github.com/Ma-Leclercq/Admin2/blob/main/intranet/WEB/intranet.conf)

Par la suite, nous devons nous rendre dans le dossier **/var/www/html** et y créer notre fichier [index.html](https://github.com/Ma-Leclercq/Admin2/blob/main/intranet/WEB/index.html)

Enfin, nous n'avons plus qu'à redémarrer le service 

````service apache2 restart```

et aller ajouter le Resource Record du site dans le SOA Interne 

```
www	       IN	    A        172.16.0.4
```

## Postes Clients
### Configuration des postes clients
Comme demandé par notre client, nous avons mis en place des postes pour chaque "endroit" de l'entreprise (direction, secrétariat, etc...)

Chaque poste a la même configuration présente dans le [Dockerfile](https://github.com/Ma-Leclercq/Admin2/blob/main/intranet/USERS/commerciaux/Dockerfile)

Chaque poste (container) a sa propre adresse ip au sein du réseau docker et a comme DNS principal le résolver

### Mail Interne
Pour que chaque poste puisse envoyer/recevoir un mail avec son compte, nous avons choisi d'utiliser le client MUTT (MUA - Linux)

Dans un premier temps, nous avons ajouté l'utilisateur (ici mathieu) au poste et c'est avec cet utilisateur qu'on va pouvoir récupérer ses mails

Dans un deuxième temps, nous avons créé un fichier [.muttrc](https://github.com/Ma-Leclercq/Admin2/blob/main/intranet/USERS/direction/.muttrc) reprenant les informations de connexion à son propre compte sur notre serveur de mail dans le répertoire **/home/mathieu** du user (ici mathieu)

Grâce à ça, l'utilisateur va pouvoir récupérer ses mails et en envoyer en passant par notre serveur de mail externe.

<details><summary>MUTT</summary>
![image](https://github.com/Ma-Leclercq/Admin2/assets/71380249/62b08ae8-7f5e-4a21-95b5-3599605e87c3)
</details>

### Web Interne/Externe
Pour que chaque poste du réseau interne ait accès que ce soit au site externe ou au site interne nous y avons installer le package "links" qui nous permet d'avoir une vue d'un site en ligne de commande 

grâce à ça, nous pouvons résoudre les requêtes suivantes

```
links http://www.intranet.mmes-1.ephec-ti.be
``` 
<details><summary>Requête</summary>
![image](https://github.com/Ma-Leclercq/Admin2/assets/71380249/50e731df-06cf-44e1-a8e0-937e724dcdf9)

</details>

```
links https://www.mmes-1.ephec-ti.be
```
<details><summary>Requête</summary>
![image](https://github.com/Ma-Leclercq/Admin2/assets/71380249/8cb3eb24-08d0-48fe-a508-8122f359ded9)

</details>

```
links https://b2b.mmes-1.ephec-ti.be
```
<details><summary>Requête</summary>
![image](https://github.com/Ma-Leclercq/Admin2/assets/71380249/1cf537d3-a96f-42a0-a51d-84803b50f99a)

</details>

# Lancement du réseau interne

Pour lancer le réseau interne, rien de plus simple, il faut se rendre là où se trouve le fichier **docker-compose.yml** et y lancer la commande

```
docker-compose up -d
```
-d signifie "detached", c'est pour que ça tourne en background et qu'on puisse encore avoir accès au terminal
