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
   - Numéro de compte de la copropriété
   - Plan du bâtiment
   - Numéro de cadastre
   - Préfixe de la copropriété
   - Liste des (non-)propriétaires (dans un onglet à part)
      - Ne pas oublier de préciser la conciergerie en haut de page

   - Fournisseurs de la copropriété (dans un onglet à part)
      - Nom du fournisseur avec lien vers la fiche signalétique du fournisseur
      - Adresse
      - Téléphone
      - Catégorie
      - Nombre de factures à payer pour l'exercice

   - Date de l'assemblée générale (AG)
   - Exercice comptable
   - Date de création
   - Liste des clefs de répartition (dans un onglet à part)
      - A un nombre de lots
      - Répartition (% de la copropriété)
   
   - Tableau des factures (dans un onglet à part) 
      - Afficher les factures concernant cette copropriété (voir gestion des factures)
      - numéro de facture
      - montant de la facture
      - Voir le statut des factures (payé, pas payé, brouillon)
      - Date d'envoi de la facture
      - Nombre de rappels déjà envoyés

   
