# TP Git – Gestion des branches et des commits

## Présentation

Ce dépôt contient les travaux pratiques réalisés dans le cadre de l'apprentissage de Git et GitHub. Il permet de découvrir les principales commandes Git et de comprendre la gestion des versions d'un projet.

## Objectifs

- Créer et gérer des dépôts Git.
- Effectuer des commits atomiques (un commit par modification).
- Consulter l'historique des modifications.
- Créer et gérer des branches.
- Travailler indépendamment sur une branche.
- Fusionner les modifications avec `master`.

## Branches

- **master** : branche principale du projet.
- **fr-main** : branche utilisée pour le développement et l'ajout progressif du code Java.

## Travail réalisé

### 1. Gestion des commits

- Création de fichiers.
- Modification individuelle des fichiers.
- Respect de la règle : un commit = une seule création ou modification de fichier.

### 2. Développement sur une branche

Création de la branche `fr-main` à partir de `master`.

Développement du fichier `Test.java` avec plusieurs commits :
- `Ajout méthode main`
- `Affiche 1`
- `Affiche 2`
- `Affiche 3`

### 3. Fusion des branches

Après validation du programme, la branche `fr-main` est fusionnée dans `master` avec :

```bash
git checkout master
git merge fr-main
```

## Technologies et outils

- Git
- GitHub
- Java
- PowerShell
- Visual Studio Code / Notepad

## Commandes Git utilisées

```bash
git init
git clone
git status
git add
git commit
git log
git branch
git checkout
git merge
git remote -v
```

## Auteur

Soukaina Batouli

**Projet réalisé dans le cadre des travaux pratiques Git.**
