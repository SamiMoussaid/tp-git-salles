# Reponses - TP Git

## Question 1
Le nom permet d’identifier la personne qui crée les commits dans l’historique Git

## Question 2
• git init : crée le dépôt Git.
• git add : prépare les modifications (staging area).
• git commit : enregistre une version dans l’historique local.

## Question 3
La ligne entre dans l’historique après l’exécution de git commit -m "Ajouter la salle C"

## Question 4
Conflit = deux modifications différentes de la même ligne.
Commande qui confirme la résolution : git add message.txt (vérification avec git
status, fusion enregistrée par git commit).

## Question 5
• clone : copie un dépôt existant (fichiers, historique, configuration) dans un nouveau dossier.
• commit : enregistre une version localement (rien n’est envoyé).
• push : envoie les commits locaux vers le dépôt distant.
• pull : récupère les nouveaux commits du dépôt distant et les intègre dans la copie locale
(fetch + merge)

## Question 6
On relit pour détecter les erreurs, clarifier les informations et améliorer la qualité avant la
fusion dans main

## Petit Bilan
1. Voir les fichiers modifiés : git status
2. Préparer un fichier : git add
3. Enregistrer une version locale : git commit
4. Envoyer mon travail au serveur : git push
5. Récupérer le travail partagé : git pull
6. Réunir deux branches : git merge
