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

L'objectif du projet scolaire était de faire une BD comportant 5 tables ainsi que 2 triggers.
Il m'a été impossible de créer ces triggers sur la BD hébergée par clearDB, en effet il semblerait que ce dernier bloque la possibilité de créer des routines sur les comptes gratuits (pas de super privilèges).
Cependant j'ai pu les mettre en place sur une BD locale. La création de la BD est effectuée par le fichier setupBD.sql, vous pouvez retrouver ici les triggers : 

-Le premier supprime automatiquement le compte Admin_temp correspondant au compte Admin lorsque ce dernier est validé.

**CREATE TRIGGER after_insert_admin AFTER INSERT  
ON Admin FOR EACH ROW  
DELETE FROM Admin_temp WHERE pseudo=NEW.pseudo;**


-Le deuxième se charge de vérifier si il reste de la place avec d'insérer une réservation. Annule si dans l'intervalle [heure_Resa-1 , heure_Resa+1] il y a plus de nbr_places_max réservées (ici nbr_places_max = 30).

**CREATE TRIGGER before_insert_reservation AFTER INSERT  
ON Reservation FOR EACH ROW  
BEGIN  
  SELECT count(*) as nbr_places_res FROM Reservation WHERE DATEDIFF(NEW.date_Resa,date_Resa)=0 AND TIMESTAMPDIFF(MINUTE,NEW.date_Resa,date_Resa)<=60 AND TIMESTAMPDIFF(MINUTE,NEW.date_Resa,date_Resa)>=-60;  
  SET nbr_places_max = 30;  
  IF (nbr_places_res+NEW.nbr_Invites > nbr_places_max ) THEN  
    DELETE FROM Reservation WHERE id_Resa = NEW.id_Resa;  
  ENDIF;  
END;**

Etant donné qu'il m'est impossible de créer ces triggers sur la BD en ligne, j'ai du intégrer ces vérifications dans le code Nodejs (ce qui le rend plus lourd et moins facilement maintenable).