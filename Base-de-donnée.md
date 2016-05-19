##La base de donnée

####SGBD Utilisé : 
Le SGBD du site est le **MySQL** implémenté facilement grâce au module **mysql** de **Nodejs**.
Je l'ai choisi pour sa prise en main facile, de plus c'est la première fois que j'ai besoin de travailler avec un SGBD et celui-ci semblait efficace.

La base de donnée est hébergée par ClearDB grâce à l'addon du même nom facilement ajoutable au projet sur Heroku.

####Etude de la BD : 
Après étude de l'analyse fonctionnelle, j'ai pu en déduire ce [diagramme de classe](https://www.dropbox.com/s/nxc5utgglacl90f/diagramme%20de%20classe.png?dl=0).
Ce qui me donne le schéma relationnel suivant : 
- Admin(<u>id</u>, pseudo, mdp, prenom, nom, email);
- Admin_temp(<u>id</u>, pseudo, mdp, prenom, nom, email);
- Client(<u>id_Client</u>, nom, email, telephone);
- Reservation(<u>id_Resa</u>, <u>#id_Client</u>, nbr_Invites, date_Resa);
- Plat(<u>id</u>, libelle, description, url_image, comm_Chef, prix);

La table Admin_temp contient les administrateurs non valides, puis ils sont insérés dans la table Admin une fois le compte validé.

Les clients sont dissociés et stockés dans une table autre que leur réservation. Ceci permet de tenir une liste des clients du restaurant et des lecteurs potentiels de la news letter.

La table Plat contient les plats à l'affiche. Le champ url_image permet de stocker le lien de l'image du plat à afficher.


####Triggers :