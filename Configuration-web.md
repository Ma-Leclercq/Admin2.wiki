# Configuration du web: 

Nous avons trois sites à déployer, un site de vente en ligne réservé aux revendeurs (https://b2b.mmes-1.ephec-ti.be), un site web public présentant ses produits (www.mmes-1.ephec-ti.be) et un site de gestion interne (www.intranet.mmes-1.ephec-ti.be).
On a donc un site web interne statique, un site web publique statique et un site web publique dynamique. On a donc besoin d'un serveur web interne et d'un serveur web publique. 
Le serveur web publique sera dans le SOA car il doit être accessible de l'extérieur et le serveur de base de données est dans la trusted zone.

Afin d'initialiser notre serveur web, nous avons créer un Dockerfile sur base d'une image debian, à laquelle nous avons demander d'installer apache.
Voici le [DockerFile](https://github.com/Ma-Leclercq/Admin2/blob/main/Web/Dockerfile)

Le dockerfile copie les fichiers relatifs aux deux sites web puis installe les packets requis, puis lance l'hébergement des sites web. 

# Configuration de la base de données:

La base de données est hébergée sur un autre conteneur docker. Le site web dynamique se connecte à la base de données en PHP et affiche les informations contenues sur celle-ci. Voici le [DockerFile](https://github.com/Ma-Leclercq/Admin2/blob/main/Web/DB/Dockerfile)

Le docker file défini un mot de passe root pour la base de données et copie le fichier de la base de données. 



***

# Configuration du web: 

Nous avons trois sites à déployer:
* un site de vente en ligne réservé aux revendeurs (https://b2b.mmes-1.ephec-ti.be)
* un site web public présentant ses produits (www.mmes-1.ephec-ti.be)
* un site de gestion interne (www.intranet.mmes-1.ephec-ti.be)

Pour le site de vente en ligne, vu que ce dernier doit être lié à une base de données, il est dynamique. En effet, ce dernier doit être en relation avec notre base de données (détaillée ci dessous) afin de récupérer les produits que nous
proposons sur notre site.

Le site web publique statique est un simple site sans connexion à la base de données. Ce dernier ne permet que de présenter le site, mais ne propose pas de vente. Il n'est donc pas dynamique car pas besoin de base de données pour son
exécution.

Notre base de données se trouve dans la **Trusted Zone** ; il s'agit d'une zone super protéger dans notre réseau interne. Seul notre site web dynamique peut avoir accès à la base de données, afin de la protéger au maximum.
Nous l'avons déployé dans un autre conteneur docker. C'est sur celle ci que nous avons défini la configuration de cette dernière. Nous définissons son mot de passe dans le Dockerfile lié à ce dernier. 

Nous pouvons retrouver sa configuration [ici](https://github.com/Ma-Leclercq/Admin2/blob/main/Web/DB/Dockerfile)

Il existe 3 utilisateurs pour notre base de données:

- l'utilisateur __root__: Ce dernier est nécessaire lors de la création de la base de données et possède les permissions

- l'utilsateur __woody_admin__ : il s'agit de l'utilisateur admin

- l'utilisateur web : Il s'agit de l'utilisateur qu'utilise le site web afin de se connecter à la base de données pour récupérer les informations qu'elle contient.

Pour ces deux sites, ils doivent se trouver dans la **DMZ**. La DMZ est une zone de notre domaine accessible depuis internet. Vu que cette zone peut être corrompue (vu qu'accessible par tous le monde), les services accessibles depuis 
l'extérieur s'y trouver, afin de ne pas risquer d'endommager tous le réseau interne. 

Nous avons par conséquent renseigner ces 2 sites dans notre SOA externe, afin de permettre la résolution de noms et permettre aux clients de pouvoir y accéder.

Pour finir, notre troisième site est le site interne statique. Ce dernier ne doit être accessible que depuis l'intérieur de notre réseau. Il s'agit de notre site statique qui ne doit pas être accessible depuis l'extérieur, et réserver 
que pour les utilisateurs de notre domaine.

Afin de le rendre accessible que pour les utilisateurs à notre réseau interne, seul notre SOA interne connait l'adresse IP de notre site web, permettant ainsi sa résolution de nom. Le SOA externe ne connait pas le site web, ne 
permattant pas aux utilisateurs extérieurs de le joindre.


## Configuration:

Afin de configurer nos serveurs web, nous avons créé le contenu des sites dans des dossiers spécifiques à chaque serveur.
Nous créons des images docker sur base de leur Dockerfile. Le Dockerfile se base sur une image Debian à laquelle nous ajouter apache2 comme serveur web.

Vous pouvez retrouver les Dockerfile de configurations ici :

- [Dockerfile du serveur web dynamique](https://github.com/Ma-Leclercq/Admin2/blob/main/Web/Dockerfile)
- [Dockerfile du  serveur web static](https://github.com/Ma-Leclercq/Admin2/blob/main/Web/Dockerfile)
- [Dockerfile du serveur web interne](https://github.com/Ma-Leclercq/Admin2/blob/main/intranet/WEB/Dockerfile)


Lors de la création du contener docker, nous allons placer les contenus des sites dans le conteneur, au niveau des fichiers de configurations d'apache. Ainsi, nous déployons les sites lors de la création des conteneurs, en copiant 
tous les fichiers relatif à apache nécessaires à ce moment la.

Vous pouvez retrouver les fichiers de configurations ici :

- [serveur web dynamique](https://github.com/Ma-Leclercq/Admin2/tree/main/Web/b2b)
- [serveur web static](https://github.com/Ma-Leclercq/Admin2/tree/main/Web/www)
- [serveur web interne](https://github.com/Ma-Leclercq/Admin2/tree/main/intranet/WEB)
