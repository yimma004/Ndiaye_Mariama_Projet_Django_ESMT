# Rapport de Projet Django - ESMT 2026
**Étudiant :** Mariama NDIAYE
**Cours :** Programmation Web (Framework Django)
**Enseignant :** M. Stephanos

## a. Étapes suivies pour la réalisation
1. **Environnement** : Création d'un environnement virtuel (`venv`) et installation de Django via `pip`.
2. **Initialisation** : Création du projet `MonProjet` et de l'application `monapp`.
3. **Configuration** : Ajout de l'application dans `settings.py`, réglage du fuseau horaire (`Europe/Paris`) et de la langue (`fr-fr`).
4. **Développement des Vues** : Création des fonctions `accueil`, `a_propos` et `contact` dans `views.py`.
5. **Routage** : Configuration des URLs au niveau de l'application et inclusion dans les URLs du projet.
6. **Templates** : Mise en place de l'héritage avec un fichier `base.html` (utilisant Bootstrap 5) et création des pages filles.
7. **Statiques** : Organisation des dossiers `static/` pour le CSS personnalisé et les images de l'application.

## b. Difficultés rencontrées
- **Architecture des dossiers** : La gestion de la hiérarchie des dossiers `templates/monapp/` et `static/monapp/` a nécessité une attention particulière pour que Django localise correctement les fichiers.
- **Routage des URLs** : Comprendre la séparation entre le fichier `urls.py` du projet et celui de l'application.
- **Gestion des images** : Configuration du tag `{% load static %}` pour assurer l'affichage des images locales sur toutes les pages.

## c. Fonctionnalités implémentées
- **Navigation dynamique** : Un menu de navigation cohérent sur toutes les pages grâce à l'héritage de templates.
- **Interface Responsive** : Utilisation de Bootstrap pour garantir un affichage correct sur tous les écrans.
- **Fichiers statiques** : Design personnalisé via un fichier CSS et affichage d'une image d'illustration sur la page "À propos".
- **Formulaire de contact** : Intégration d'un formulaire HTML structuré avec informations de contact personnalisées.