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


