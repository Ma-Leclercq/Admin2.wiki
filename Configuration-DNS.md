# Configuration du DNS:

## Glue Record

Pour pouvoir gérer la zone mmes-1.ephec-ti.be, il nous faut au préalable donner notre glue record au professeurs : 

```
mmes-1      IN    NS     ns.mmes-1.ephec-ti.be 
ns.mmes-1   IN     A      51.254.96.106
```
Grâce à cela, toutes les requêtes concernant la zone "mmes-1.ephec-ti.be" arrivant sur le NS de "ephec-ti.be" sera délégué à notre SOA externe

## Création du container

Afin d'initialiser notre serveur mail, nous avons créé un Dockerfile sur base d'une image Ubuntu, à laquelle nous avons demandé d'installer bind9.

Vous pouvez consulter le Dockerfile [ici](https://github.com/Ma-Leclercq/Admin2/blob/main/dns-externe/Dockerfile)

Pour créer un container docker, voici les étapes à suivre:

1. Nous devons nous rendre dans le répertoire ou nous avons créé le fichier Dockerfile (/home/ubuntu/soa_ex)

2. Une fois dedans, nous exécutons la commande suivante :

```
docker build -t soa_ex .
```

Cette dernière crée une image docker dans le répertoire dans lequel nous sommes (à l'aide du ., précisant que nous voulons créer l'image docker sur base du Dockerfile présent dans le répertoire dans lequel nous nous trouvons).

L'option -t précise le nom que nous voulons donner à notre image docker, dans ce cas ci, soa_ex

3. Lancer notre image docker dans un container docker :

```
docker run -d --name=soa_ext --restart=always -p 53:53/udp -p 53:53/tcp -p 953:953/tcp -p 953:953/udp soa_ext
```

Cette commande crée un container docker appelé soa_ext (--name=soa_ext) sur base de l'image docker soa_ext (le "soa_ext" à la fin de la commande précise l'image sur laquelle nous nous basons afin de réaliser le container docker)

L'option -p port:port permet de forwarder les ports du VPS vers les ports du container docker. Ainsi, le trafic arrivant sur un port spécifique (ici 53, et 953 en UDP/TCP) est redirigé vers les ports du container docker afin qu'il puisse exécuter ce qu'on lui demande.

Cependant, il se peut que le port 53 soit déjà utilisé par le VPS, ce qui rendre impossible le port forwarding de celui-ci. 
Pour remédier à ça, il faut stopper la résolution DNS du VPS avec ces 2 commandes : 

```
sudo systemctl disable systemd-resolved
sudo systemctl stop systemd-resolved
```

Après cela, on peut relancer la commande de lancement du container.

Une fois la commande exécutée, nous avons un container docker tournant sur notre machine sur base d'une image docker elle-même sur base d'un Dockerfile.

## Configuration de bind9

Configurer bind9 est relativement simple, il suffit de créer une zone et d'y ajouter les informations nécessaires à celle-ci.

D'abord, déplaçons-nous dans **/etc/bind/**

Ensuite, il faut ajouter la zone "**mmes-1.ephec-ti.be**" au fichier [named.conf](https://github.com/Ma-Leclercq/Admin2/blob/main/dns-externe/named.conf)

Par la suite, il faut bien évidemment faire la zone susmentionnée en créant un fichier que nous avons appelé "[db.mmes-1.ephec-ti.be](https://github.com/Ma-Leclercq/Admin2/blob/main/dns-externe/db.mmes-1.ephec-ti.be)"

Ce fichier contient toutes les informations étant résolvables publiquement (Ressource Records)

Après avoir créer ces 2 fichiers, nous devons simplement redémarrer le service : 

```
service named restart
```

Après avoir redémarrer le service nous pouvons tester la résolution des noms : 

```
dig ns.mmes-1.ephec-ti.be
```

![image](https://github.com/Ma-Leclercq/Admin2/assets/71380249/d373bbd0-abd8-4b47-8eaf-3e460ff48667)
