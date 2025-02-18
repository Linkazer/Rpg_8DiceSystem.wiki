# Entity

Entity est un script permettant de définir un GameObject comme une entité. Il permet de prendre en compte plusieurs type de composants (EntityComponent).

# Comment ça fonctionne

![image](https://github.com/user-attachments/assets/729511b1-7775-401f-b5df-32781f3c2c10)

* Activate on Start : Définit si les différents Components de l'entité doivent être activé en même temps que l'entité.
* Components : Liste des différents [EntityComponent](#Feature-Entity-EntityComponents) utilisé par l'entité.
* Hostility : Utilisé pour savoir si l'entité est alliée, hostile ou neutre aux Personnages joueurs.