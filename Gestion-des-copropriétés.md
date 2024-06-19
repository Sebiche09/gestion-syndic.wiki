## Description
Cette épic vise à développer les fonctionnalités nécessaires pour gérer et afficher les différents copropriétés et leurs détails

## User Stories

### User Story 1: Afficher la carte descriptive de chaque copropriété.
- **En tant que** : Client et ses employés
- **Je veux** : Pouvoir accéder rapidement à la fiche descriptive de chaque copropriété
- **Afin de** : simplifier la recherche d'une donnée précise sur ledit lot

#### Critères d'acceptation
- Un tableau permettra d'afficher tout les copropriétés lié au syndic
- La possibilité de sélectionner la copropriété en question dans le tableau pour afficher sa fiche signalétique
- La fiche signalétique comportera les informations suivantes : 
   - Nom du bâtiment (ACP)
   - Adresse
   - Description (facultatif)
   - Nombre de lots
   - Somme des quotités
   - Lots et leurs quotité et lien vers leurs fiches signalétiques
   - Numéros de compte de la copropriété
   - Plan du bâtiment
   - Numéro de cadastre
   - Préfixe de la copropriété
   - Date de l'assemblée générale (AG)
   - Exercice comptable
   - Date de création
   - Numéro de compte (iban)

### User Story 2: Liste des (non-)propriétaires de la copropriété
- **En tant que** : Client et ses employés
- **Je veux** : Pouvoir accéder rapidement à la fiche descriptive de chaque (non-)propriétaires de la copropriété
- **Afin de** : simplifier la recherche d'une donnée précise
   
#### Critères d'acceptation
- La conciergerie en haut de page
- Lister les NP de la copropriété
    - (voir gestion des lots)

### User Story 3: Liste des fournisseurs de la copropriété
- **En tant que** : Client et ses employés
- **Je veux** : Pouvoir accéder rapidement à la fiche descriptive de chaque fournisseur de la copropriété
- **Afin de** : simplifier la recherche d'une donnée précise
   
#### Critères d'acceptation
- Lister les fournisseurs de la copropriété
   - Nom du fournisseur avec lien vers la fiche signalétique du fournisseur
   - Adresse
   - Téléphone
   - Catégorie
   - Nombre de factures à payer pour l'exercice

### User Story 4: Liste des clefs de répartition de la copropriété
- **En tant que** : Client et ses employés
- **Je veux** : Pouvoir accéder rapidement à la fiche descriptive de chaque clefs de répartition de la copropriété
- **Afin de** : simplifier la recherche d'une donnée précise
   
#### Critères d'acceptation
- Lister les clefs de répartition de la copropriété
   - A un nombre de lots
   - Répartition (% de la copropriété)

### User Story 5: Liste factures de la copropriété
- **En tant que** : Client et ses employés
- **Je veux** : Pouvoir accéder rapidement aux factures de la copropriété
- **Afin de** : simplifier la recherche d'une donnée précise
   
#### Critères d'acceptation
- Lister les factures de la copropriété
   - numéro de facture
   - montant de la facture
   - Voir le statut des factures (payé, pas payé, brouillon)
   - Date d'envoi de la facture
   - Nombre de rappels déjà envoyés
   - Renvoyer vers la facture dans "gestion des factures"