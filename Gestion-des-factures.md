### User Story 1: Génération de Rapports
- **En tant que** : Client et ses employés
- **Je veux** : pouvoir générer des rapports basés sur les factures scannées et validées
- **Afin de** :  analyser les dépenses et les paiements effectués
#### Critères d'acceptation
- Le système doit permettre de générer des rapports mensuels, trimestriels et annuels.
- Les rapports doivent inclure les données et des détails sur chaque facture.
- Les utilisateurs doivent pouvoir exporter les rapports dans différents formats (PDF, Excel).

### User Story 2: Réception des factures via une boite mail
- **En tant que** : Client et ses employés
- **Je veux** : pouvoir recevoir les factures via une boite mail 
- **Afin de** :  permettre à l'OCR de scanner automatiquement la facture recue par mail
#### Critères d'acceptation
- Le système doit être capable de se connecter à une boîte mail configurée pour recevoir des factures.
- Les emails contenant des factures doivent être automatiquement détectés et traités.
- Les factures attachées aux emails (au format PDF ou image) doivent être téléchargées et envoyées au système OCR pour traitement.
- Le système doit notifier les utilisateurs en cas de succès ou d'échec du traitement des factures reçues par mail.
- Les utilisateurs doivent pouvoir configurer l'adresse email à partir de laquelle les factures seront traitées.
- Les emails traités doivent être marqués comme "lus" ou déplacés dans un dossier spécifique pour éviter les doublons.
- Les utilisateurs doivent pouvoir consulter un journal des factures reçues et traitées par mail, incluant les détails des emails et des factures.
- En cas d'échec de la reconnaissance OCR, l'utilisateur doit être notifié et avoir la possibilité de corriger les erreurs manuellement.