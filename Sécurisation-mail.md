Pour la sécurisation du service mail, nous avons du mettre en place plusieurs chose:

- Chiffrement
- SPF
- DMARC
- DKIM


## Chiffrement

## SPF

Pour la configuration de SPF, c'est relativement facile. Nous avons simplement rajouter à notre fichier de zone un champs TXT qui précise les adresses autorisées à émettre un mail de notre domaine : 


``` @       IN      TXT      "v=spf1 ip4:172.17.0.4 ip4:172.17.0.1 ip4:51.254.96.106 -all" ```

-----

Preuve de l'implémentation de SPF pour notre domaine : mmes-1.ephec-ti.be

![image](https://github.com/Ma-Leclercq/Admin2/assets/64102236/acae80a6-9a5c-4c84-ab5d-85fa7cc25f08)


## DMARC

Pour configurer DMARC, nous avons également ajouter au fichier de zone un champs TXT précisant quoi faire en cas de problème de validation des mails. 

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

Précise le pourcentage de filtrages des mails entrants

### rua 

Il précise la personne à qui envoyer le rapport d'erreur lors de la non validation d'un email.


-----

Preuve de l'implémentation de DMARC pour notre domaine : mmes-1.ephec-ti.be

![image](https://github.com/Ma-Leclercq/Admin2/assets/64102236/f0a3461b-a006-4e93-9a4f-7c5e1bbf5533)


## DKIM