**DÉMO: https://www.youtube.com/watch?v=wOKlSWlfksM**

# Résumé de l'Objectif de l'Application, de son Contexte et des Fonctionnalités Implémentées :

L'application est un bot Discord développé en Python avec la bibliothèque Disnake. Son objectif principal est de gérer des giveaways au sein de différents serveurs Discord (guilds). Chaque giveaway est stocké dans une base de données MongoDB. Les fonctionnalités principales incluent la création de giveaways avec un titre, une description, la spécification d'un rôle requis pour participer, un nombre maximal de gagnants, et la gestion de la timezone pour déterminer la date et l'heure de la fin d'un giveaway.

## Fonctionnalités Implémentées :

1. **Création de Giveaway**

   > Les utilisateurs peuvent créer un giveaway via une commande slash `/giveaway create`, ce qui ouvre un formulaire où ils peuvent renseigner le titre, la description, la durée et le prix.

2. **Participation des Utilisateurs**

   > Les utilisateurs peuvent participer à un giveaway en cliquant sur un bouton interactif.

3. **Gestion des Rôles Autorisés**

   > Les créateurs, lors de l'étape de configuration du giveaway, peuvent renseigner jusqu'à 25 rôles autorisés à participer. Si aucun rôle n'est indiqué, tout le monde peut y participer.

4. **Gestion du Nombre Maximal de Gagnants**

   > Les créateurs, lors de l'étape de configuration du giveaway, peuvent renseigner le nombre maximal de gagnants, par défaut, 1.

5. **Terminaison Automatique des Giveaways**

   > Les giveaways se terminent automatiquement une fois la durée spécifiée écoulée. Les gagnants sont tirés au sort, le message est mis à jour, les boutons sont désactivés, ...

6. **Affichage des Résultats**

   > Une fois terminés, les résultats du giveaway sont affichés avec les gagnants et le prix.

7. **Commandes Slash Discord**

   > - `/giveaway create` = Crée un nouveau giveaway
   > - `/giveaway delete <message_id>` = Supprime un giveaway via son message ID
   > - `/giveaway end <message_id>` = Met fin à un giveaway s'il n'est toujours pas terminé
   > - `/giveaway reroll <message_id>` = Retire au sort les gagnants d'un giveaway s'il est déjà terminé
   > - `/userinfo <user>` = Donne des informations concernant un utilisateur Discord, son avatar, son nom, etc.
