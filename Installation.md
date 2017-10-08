# Installation poste

* Téléchargement Git version 2.14.1
* Création compte Github.
* Téléchargement Atom version 1.21.0
* Téléchargement Bitnami version 7.0.23
=> Lors installation, définir un mot de passe pour l'utilisateur "root" de MySQL.
=> Dans \Bitnami\wampstack-7.0.23-0\php\php.ini, mettre le paramètre "display_errors" à "On".

## Récupération du projet

* Lancer GitBash, se placer dans le répertoire Bitnami\wampstack-7.0.23-0\apache2\htdocs, puis lancer : 
git clone lienVersProjet (où lienVersProjet est le lien récupéré sur Github).
* Ouvrir Atom, dans la partie Project, faire un clic droit "Add Project Folder" et sélectionner le dossier parent récupéré via Git.

## Création base

* Lancer phpMyAdmin via Bitnami, se connecter en "root" avec le mot de passe choisi précédemment, ouvrir un panneau SQL et copier les 2 premières lignes (création base + création user) du script_crea_base.sql stocké dans le projet.
* Se connecter sur la base, ouvrir un panneau SQL et copier le reste du script.
