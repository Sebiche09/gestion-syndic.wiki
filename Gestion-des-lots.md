## Description
Cette épic vise à développer les fonctionnalités nécessaires pour gérer et afficher les différents lots et leurs détails

## User Stories

### User Story 1: Afficher la carte descriptive de chaque lots.
- **En tant que** : Client et ses employés
- **Je veux** : Pouvoir accéder rapidement à la fiche descriptive de chaque lots des copropriétés
- **Afin de** : simplifier la recherche d'une donnée précise sur ledit lot

#### Critères d'acceptation
- Un tableau permettra d'afficher tout les lots lié au syndic.


- La possibilité de sélectionner le lot en question dans le tableau pour afficher sa fiche signalétique
- La fiche signalétique comportera les informations suivantes : 
   - bâtiment (ACP) (cliquable pour accéder à la fiche signalétique du bâtiment)
   - adresse
   - boite postal si nécessaire
   - type de lot (appartement, garage, studio, conciergerie)
   - Quotité du bâtiment
   - numéro d'appartement
   - étage
   - description (facultatif)
   - Propriétaires et leurs quotité et lien vers leurs fiches signalétiques
   - Provision du bâtiment 
   - Afficher le gestionnaire si il y en a un plus lien vers sa fiche signalétique
   - Nom et fiche signalétique de la personne en charge du lot
   - Afficher si garage ou cave avec le lot
   - Tableau des factures : 
      - Afficher les factures concernant ce lot (voir gestion des factures)
      - numéro de facture
      - montant de la facture
      - Voir le statut des factures (payé, pas payé, brouillon)
      - Date d'envoi de la facture
      - Nombre de rappels déjà envoyés
      - Nombre de jours depuis l'envoi de la facture
      - Renvoyer vers la facture dans "gestion des factures"