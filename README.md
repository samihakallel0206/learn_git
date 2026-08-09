# 🚀 Checkpoint Git & GitHub : Guide `learn_git`

Ce projet contient la documentation et les instructions pas à pas pour accomplir le checkpoint **learn_git**. Chaque étape est expliquée avec la commande Git correspondante, des explications détaillées et des exemples d'exécution.

---

## 📋 Table des Matières

1. [Création et Initialisation du Projet](#1-création-et-initialisation-du-projet)
2. [Premier Commit : `third.txt`](#2-premier-commit--thirdtxt)
3. [Deuxième Commit : `fourth.txt`](#3-deuxième-commit--fourthtxt)
4. [Suppression et Troisième Commit](#4-suppression-et-troisième-commit)
5. [Vérification avec `git log`](#5-vérification-avec-git-log)
6. [Configuration Globale de Git](#6-configuration-globale-de-git)

---

## 🛠️ Étapes Réalisées Pas à Pas

### 1. Création et Initialisation du Projet

* **Créer le dossier `learn_git` :**
  ```bash
  mkdir learn_git
  ```

* **Se déplacer dans le dossier `learn_git` :**
  ```bash
  cd learn_git
  ```

* **Créer le fichier `third.txt` :**
  ```bash
  touch third.txt
  # Sous Windows (PowerShell) :
  # New-Item third.txt
  ```

* **Initialiser un dépôt Git vide :**
  ```bash
  git init
  ```
  *Explication : Cette commande crée un dossier caché `.git` à la racine de `learn_git` pour suivre les modifications du projet.*

---

### 2. Premier Commit : `third.txt`

* **Ajouter `third.txt` à la zone de staging (Index) :**
  ```bash
  git add third.txt
  ```

* **Valider avec le message `"adding third.txt"` :**
  ```bash
  git commit -m "adding third.txt"
  ```

* **Consulter l'historique avec `git log` :**
  ```bash
  git log
  ```
  *Exemple de sortie :*
  ```text
  commit a1b2c3d4e5f6... (HEAD -> master)
  Author: Votre Nom <votre.email@example.com>
  Date:   Sun Aug 9 10:00:00 2026 +0100

      adding third.txt
  ```

---

### 3. Deuxième Commit : `fourth.txt`

* **Créer un autre fichier appelé `fourth.txt` :**
  ```bash
  touch fourth.txt
  ```

* **Ajouter `fourth.txt` à la zone de staging :**
  ```bash
  git add fourth.txt
  ```

* **Valider avec le message `"adding fourth.txt"` :**
  ```bash
  git commit -m "adding fourth.txt"
  ```

---

### 4. Suppression et Troisième Commit

* **Supprimer le fichier `third.txt` :**
  ```bash
  rm third.txt
  # Sous Windows (PowerShell) :
  # Remove-Item third.txt
  ```

* **Ajouter cette modification à la zone de staging en utilisant `git add .` :**
  ```bash
  git add .
  ```
  *Note : `git add .` indexe toutes les modifications du répertoire courant, y compris la suppression de fichiers.*

* **Valider la suppression avec le message `"removing third.txt"` :**
  ```bash
  git commit -m "removing third.txt"
  ```

---

### 5. Vérification avec `git log`

* **Consulter l'historique complet des commits :**
  ```bash
  git log
  ```

  *Exemple de sortie attendue :*
  ```text
  commit c3d4e5f6g7h8... (HEAD -> master)
  Author: Votre Nom <votre.email@example.com>
  Date:   Sun Aug 9 10:05:00 2026 +0100

      removing third.txt

  commit b2c3d4e5f6g7...
  Author: Votre Nom <votre.email@example.com>
  Date:   Sun Aug 9 10:03:00 2026 +0100

      adding fourth.txt

  commit a1b2c3d4e5f6...
  Author: Votre Nom <votre.email@example.com>
  Date:   Sun Aug 9 10:00:00 2026 +0100

      adding third.txt
  ```

---

### 6. Configuration Globale de Git

* **Définir le pager global sur `cat` :**
  ```bash
  git config --global core.pager cat
  ```
  *Explication : Par défaut, Git utilise `less` pour afficher les sorties de commandes comme `git log` ou `git diff` page par page. En réglant `core.pager=cat`, Git affiche toute la sortie directement dans le terminal sans lancer un paginateur interactif.*

* **Lister toutes les configurations globales de Git sur votre machine :**
  ```bash
  git config --global --list
  ```
  *(ou `git config --list --global`)*

  *Exemple de résultat obtenable :*
  ```text
  user.email=samkallel@hotmail.fr
  user.name=samihakallel0206
  core.pager=cat
  ```

---

## 📷 Captures d'écran de Démonstration

| Capture | Description |
|---|---|
| ![Initialisation](./capt1.png) | Initialisation du dépôt Git |
| ![Premier Commit](./cap2.png) | Ajout et commit de `third.txt` |
| ![Deuxième Commit](./cap3.png) | Ajout et commit de `fourth.txt` |
| ![Suppression & Log](./cap4.png) | Suppression de `third.txt`, commit et consultation du `git log` |
| ![Capture 1](./capture1.png) | Exécution des commandes initiales |
| ![Capture 2](./capture2.png) | Gestion des fichiers et staging |
| ![Capture 3](./capture3.png) | Configuration globale de Git (`core.pager=cat`) |

---

## 💡 Résumé des Commandes Utilisées

| Commande | Action |
|---|---|
| `mkdir learn_git` | Crée le dossier `learn_git` |
| `cd learn_git` | Se déplace dans le dossier `learn_git` |
| `touch third.txt` | Crée le fichier `third.txt` |
| `git init` | Initialise un dépôt Git vide |
| `git add third.txt` | Ajoute `third.txt` au staging area |
| `git commit -m "adding third.txt"` | Enregistre le commit avec son message |
| `git log` | Affiche l'historique des commits |
| `touch fourth.txt` | Crée le fichier `fourth.txt` |
| `git add fourth.txt` | Ajoute `fourth.txt` au staging area |
| `git commit -m "adding fourth.txt"` | Enregistre le commit avec son message |
| `rm third.txt` | Supprime le fichier `third.txt` |
| `git add .` | Ajoute toutes les modifications (suppression incluse) au staging |
| `git commit -m "removing third.txt"` | Enregistre le commit de suppression |
| `git config --global core.pager cat` | Configure le pager global sur `cat` |
| `git config --global --list` | Liste toutes les configurations globales de Git |
