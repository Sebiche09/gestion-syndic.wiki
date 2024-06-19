## Description
Cette épic vise à développer les fonctionnalités nécessaires pour gérer et afficher les (non-)résidents au sein de l'application. Dans cette section, les (non-)résidents sont désignés sous NR.

## User Stories

### User Story 1: Afficher la carte descriptive de chaque NR.
- **En tant que** : Client et ses employés
- **Je veux** : Pouvoir accéder rapidement à la fiche descriptive de chaque personne des copropriétés
- **Afin de** : simplifier la recherche d'une donnée précise sur ladite personne

#### Critères d'acceptation
- Un tableau permettra d'afficher tout les NR lié au syndic.
   - Nom
   - Prénom
   - switch personne morale
   - Liste des statut (propriétaire/locataire/nu-propriétaire/usufruitier)

- La possibilité de sélectionner le NR en question dans le tableau pour afficher sa fiche signalétique
- La fiche signalétique comportera les informations suivantes : 
   - Nom
   - Prénom
   - numéro de téléphone
   - numéro de compte en banque (iban => MAJ via l'OCR des factures + vérification et envoi d'alerte si numéro de facture changé)
   - email
   - civilité
   - adresse
   - Date de création de la fiche
   - statut(s) (propriétaire/locataire/nu-propriétaire/usufruitier => si plusieurs statuts, lister le statut pour chaque bien)
       - Si propriétaire, afficher le locataire (même si c'est lui même)
       - Si locataire, afficher le propriétaire de son appartement
       - Quotité pour chaque appartement
       - Si co-propriétaire, afficher les autres propriétaires
       - Si usufruitier, afficher le nu-propriétaire
       - Si nu-propriétaire, afficher l'usufruitier
       - Si gestionnaire, afficher le non-gestionnaire
       
   - switch de réception des documents par lettre ou email ou recommandé (facturation automatique au NR si recommandé)
   - Temps après lequel un rappel est envoyé si une facture n'est pas payée.
   - Choix pour la réception de rappel par lettre, sms ou email.
   - Fréquence à laquelle un formulaire de MAJ des données est envoyé (fonctionnalité à faire confirmer)
   - Date de naissance
   - switch personne morale 

   
