# Workflow Git simplifié

## 1. Branch
Créer une branche pour isoler chaque nouvelle fonctionnalité :
git checkout -b feature/ma-fonctionnalite

## 2. Commit
Enregistrer les modifications localement :
git add .
git commit -m "Description claire du changement"

## 3. Push
Envoyer la branche sur GitHub :
git push -u origin feature/ma-fonctionnalite

## 4. Pull Request
Sur GitHub, ouvrir une Pull Request pour proposer la fusion.
Permet la revue de code par l'équipe avant d'intégrer les changements.

## 5. Merge
Fusionner la branche dans main une fois approuvée :
git checkout main
git merge feature/ma-fonctionnalite