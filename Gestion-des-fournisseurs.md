## Description
Cette épic vise à développer les fonctionnalités nécessaires pour gérer et afficher les différents fournisseurs et leurs détails

## User Stories

### User Story 1: Afficher la carte descriptive de chaque fournisseur.
- **En tant que** : Client et ses employés
- **Je veux** : Pouvoir accéder rapidement à la fiche descriptive de chaque fournisseur des copropriétés
- **Afin de** : simplifier la recherche d'une donnée précise sur ledit fournisseur

#### Critères d'acceptation
- Un tableau permettra d'afficher tout les founrisseurs lié au syndic.


- La possibilité de sélectionner le fournisseur en question dans le tableau pour afficher sa fiche signalétique
- La fiche signalétique comportera les informations suivantes : 
   - nom du fournisseur
   - adresse
   - description (facultatif)
   - numéro TVA
   - téléphone
   - email
   - catégorie
   - Date d'entrée du fournisseur
   - Copropriétés concernées (+ possibilité ajout de nouvelles copropriétés)
   - (nombre d'intervention faites avec ce fournisseur)
   - Tableau des contrats
      - Contrat en cours en haut du tableau
      - numéro de contrat
      - Date de début du contrat
      - Date de fin du contrat
      - Période du contrat
      - Montant
      - Description
      - numéro de compte en banque (iban => MAJ via l'OCR des factures + vérification et envoi d'alerte si numéro de facture changé)
      - Tableau des factures lié au contrat (onglet différent):
           - Afficher les factures concernant ce contrat (voir gestion des factures)
           - copropriété concernée
           - numéro de facture
           - montant de la facture
           - Voir le statut des factures (payé, pas payé, brouillon)
           - Date d'envoi de la facture
           - Nombre de rappels déjà envoyés
           - Nombre de jours depuis l'envoi de la facture
           - Renvoyer vers la facture dans "gestion des factures"  
   - Tableau des factures du fournisseur: 
      - Afficher les factures concernant ce fournisseur (voir gestion des factures)
      - copropriété concernée
      - numéro de facture
      - montant de la facture
      - Voir le statut des factures (payé, pas payé, brouillon)
      - Date d'envoi de la facture
      - Nombre de rappels déjà envoyés
      - Nombre de jours depuis l'envoi de la facture
      - Renvoyer vers la facture dans "gestion des factures"