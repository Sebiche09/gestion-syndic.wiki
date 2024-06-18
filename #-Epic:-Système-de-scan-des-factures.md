## Description
Cette épic vise à développer les fonctionnalités nécessaires pour développer un scan de facture le plus fiable possible et automatique avec qui mettra la facture en brouillon et pourra par la suite être validé par un employé ou le client.
## User Stories

### User Story 1: Chargement des Factures
- **En tant que** : Utilisateur
- **Je veux** : pouvoir charger une facture dans le système
- **Afin de** : initier le processus de reconnaissance et de traitement automatique des données

#### Critères d'acceptation
- Un bouton de chargement doit être disponible pour importer des factures au format PDF ou image.
- Le système doit accepter plusieurs formats de fichiers courants (PDF, JPEG, PNG).
- Les utilisateurs doivent recevoir une confirmation de la réussite du chargement.
- Les utilisateurs doivent recevoir une erreur en cas de format non conforme des fichiers.

### User Story 2: Reconnaissance Automatique des Données
- **En tant que** : Système
- **Je veux** : utiliser l'OCR pour extraire automatiquement les données des factures chargées
- **Afin de** : réduire la saisie manuelle et minimiser les erreurs

#### Critères d'acceptation
- Le système OCR doit être capable d'extraire les informations clés (facture ou note de crédits, numéro de facture, date, montant htva, montant tva comprise, fournisseur).
- l'OCR doit crée une alerte si le fournisseur est inconnu pour permettre aux employé de crée ce nouveau fournisseur.
-l'OCR peut crée un fournisseur brouillon pour être en capacité d'encoder la facture dont il ne connait pas le fournisseur.
- OCR doit pouvoir comprendre la facture et choisir une clé de répartition et un libellé adéquat
- Les données extraites doivent être affichées pour vérification par l'utilisateur.
- Les utilisateurs doivent pouvoir corriger les données extraites en cas d'erreur.


### User Story 3: Validation des Factures
- **En tant que** : Utilisateur
- **Je veux** : pouvoir valider les données extraites par l'OCR
- **Afin de** : m'assurer que les informations sont correctes avant de les enregistrer dans le système

#### Critères d'acceptation
- Un écran de validation doit afficher les données extraites de la facture.
- Les utilisateurs doivent pouvoir modifier les données avant validation.
- Les utilisateurs doivent confirmer la validation avant que les données ne soient enregistrées.
- Une fois la validation faite, la facture doit passer de brouillon à valider
- Compteur des factures non validées/validée avec une barre de progression pour permettre à l'utilisateur de savoir ou il en est.

### User Story 4: Génération de Rapports
- **En tant que** : Client et ses employés
- **Je veux** : pouvoir générer des rapports basés sur les factures scannées et validées
- **Afin de** :  analyser les dépenses et les paiements effectués
#### Critères d'acceptation
- Le système doit permettre de générer des rapports mensuels, trimestriels et annuels.
- Les rapports doivent inclure les données et des détails sur chaque facture.
- Les utilisateurs doivent pouvoir exporter les rapports dans différents formats (PDF, Excel).




