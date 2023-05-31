# Configuration du mail: 

Afin d'initialiser notre serveur mail, nous avons créer un Dockerfile sur base d'une image debian, à laquelle nous avons demander d'installer postfix.


## Configuration de postfix

La configuration de postfix est assez simple. Nous avons implémenter ce service grâce aux nombreux tutoriels disponible sur internet. 

Le fichier de configuration de postfix est [ici](). En effet, pour ce service, nous n'avons du configurer qu'un seul fichier (main.cf) avec les informations propre à notre domaine.

## Configuration de dovecot

Pour la configuration de dovecot, nous avons eu plus de mail. Nous avons suivis bon nombre de tutoriels avant d'y arriver. Nous avons tous de même su déployer ce service. Vous retrouverez la configurations [ici](). Il n'y a pas vraiment de quoi commenter. Nous avons réaliser l'implémentation du service postfix et dovecot à l'aide de ce [tuto](https://www.youtube.com/watch?v=kdcUfw5vJKY), en l'adaptant à notre nom de domaine et à nos configurations.



