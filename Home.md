# Description
## Qu'est ce que c'est ?
ModernSurvivor est un jeu s'inspirant de la mécanique de jeu de Pokemon et du monde des animaux fantastiques.

# Informations techniques
## Installation
### Git
1. Télécharger git depuis [cet onglet](https://git-scm.com/downloads) et l'installer.
2. Lancer une console git en faisant 'CLICK DROIT' et 'GIT bash here' et rentrer la commande `git clone https://github.com/xam4lor/ModernSurvivor.git`.
3. Une copie du projet est maintenant téléchargée sur votre PC.

### Node.js, npm et eslint
1. Télécharger Node.js depuis [cet onglet](hhttps://nodejs.org/en/) et installer la 'Current Version'.
2. Entrez maintenant dans le dossier que la commande `git clone` a créé appelé 'ModernSurvivor' et lancez une nouvelle console Git, ou entrez les instructions  `cd ModernSurvivor/` dans la console de l'étape sur l'installation de Git. Puis, entrez les instructions `npm install eslint --save-dev` dans cette console.
3. L'installation est maintenant terminée

## Lancer, actualiser et modifier le projet
### Npm
1. Entrez maintenant dans le dossier que la commande `git clone` a créé appelé 'ModernSurvivor' et lancez une nouvelle console Git, ou entrez les instructions  `cd ModernSurvivor/` dans la console de l'étape sur l'installation de Git.
2. Entrez les instructions `git pull` pour actualiser le projet et ainsi afficher les modifications effectuées par les autres utilisateurs.
3. Entrez les instructions  `npm start` dans la console afin de créer un serveur local et redirigez-vous dans un navigateur (de préférence firefox ou chrome) à l'URL indiquée.
Le serveur fonctionne de la manière suivante :
  * Pour actualiser vos changement effectués, veuillez simplement recharger la page.
  * Pour quitter et fermer le serveur, veuillez effectuer la combinaison `CTRL + C` ou veuillez quitter la console.
4. Vous pouvez maintenant modifier ou ajouter des fichiers à l'intérieur du dossier 'ModernSurvivor'.

## Publier des modifications du projet (_pour les administrateurs du projet_)
1. Une fois que vous avez effectué des modifications et que vous avez testé leur fonctionnement, vous pouvez publier toutes les modifications du dossier que vous avez faites aux autres administrateurs du projet.
2. Pour cela, entrez maintenant dans le dossier que la commande `git clone` a créé appelé 'ModernSurvivor' et lancez une nouvelle console Git, ou entrez les instructions  `cd ModernSurvivor/` dans la console de l'étape sur l'installation de Git.
3. Entrez maintenant la commande `git add .` pour référencer tous les fichiers modifiés.
4. Entrez la commande `git commit -m "Votre description des modifications effectuées"` pour expliquer les modifications effectuées.
5. Entrez la commande `git push origin master` afin de publier vos modifications sur Github.
6. Vos modifications ont été publiées.