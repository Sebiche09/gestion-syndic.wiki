# Résumé
```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas. 
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant. 
+ Les User stories des EPIC sont listées (pas encore le détail). 
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```

# 1. Liste des utilisateurs
## Administrateur
- **Description** : Super utilisateur avec tous les accès pour gérer et résoudre les problèmes techniques, configurer le système, et superviser les opérations.
- **Droits d'accès** :
  - Accès complet à toutes les fonctionnalités et données.
  - Gestion des utilisateurs et des rôles.
  - Accès aux logs et aux rapports.
  - Capacité de modifier les configurations système.

## Administrateur Financier
- **Description** : Responsable de la gestion financière, avec des accès limités par rapport à l'administrateur général, mais assez pour gérer les clients et effectuer des démonstrations.
- **Droits d'accès** :
  - Accès aux données financières et aux rapports financiers.
  - Gestion des comptes clients.
  - Capacité à effectuer des transactions financières et des suivis.
  - Accès limité aux configurations système.

## Service Après-Vente (SAV)
- **Description** : Utilisateur dédié à l'assistance client, au traitement des problèmes, et au reporting des bugs.
- **Droits d'accès** :
  - Accès à l'application personnalisée de gestion des tickets d'assistance.
  - Capacité à visualiser et résoudre les problèmes clients.
  - Accès aux rapports de bugs et capacité de les soumettre aux développeurs.
  - Accès limité aux données clients nécessaires pour l'assistance.

## Client
- **Description** : Utilisateur final utilisant les services du syndic pour ses besoins personnels ou professionnels.
- **Droits d'accès** : 
  - Accès restreint aux fonctionnalités et aux données personnelles, possibilité de soumettre des tickets d'assistance.
  - Gestion du compte
  - Ajout de nouvelles copropriétés
  - Possibilité d'améliorer l'application avec de nouvelles fonctionnalités

## Employés du Client

### Ouvrier
- **Description** : Employé du client responsable des interventions techniques et de la maintenance.
- **Droits d'accès** : Accès aux tickets d'assistance, aux manuels techniques, et aux rapports de maintenance.

### Comptable
- **Description** : Employé du client responsable des aspects financiers et comptables.
- **Droits d'accès** : Accès aux données financières, aux transactions, et aux rapports comptables.

### Assistant Administratif
- **Description** : Employé du client aidant à la gestion des tâches administratives et des documents.
- **Droits d'accès** : Accès aux données administratives, aux calendriers, et aux fichiers nécessaires pour les opérations courantes.


# 2. EPICs

[système de scan des factures](https://github.com/Sebiche09/gestion-syndic/wiki/%23-Epic:-Syst%C3%A8me-de-scan-des-factures)

[Gestion des factures](https://github.com/Sebiche09/gestion-syndic/wiki/Gestion-des-factures)

[Gestion des (non-)résidents](https://github.com/Sebiche09/gestion-syndic/wiki/Gestion-des-(non%E2%80%90)r%C3%A9sidents)

Gestion des Provisions

Gestion des Appels de fond



# 3. User Stories

_Mettre ici le lien vers le logiciel que vous utiliser pour définir votre backlog, ou décrire directement les US ici i c'est votre choix._
_Au fur et à mesure de l'avancement du projet, vous complèterez les User Stories. Le nom de l'auteur de l'US est clairement indiqué dans le backlog._

Pour rappel, une US analysée comporte :
- un **nom correct** (Le titre est sous forme "en tant que …, je souhaite… afin de…")
- un **code unique**, il faut pouvoir les **TRIER PAR ORDRE DE PRIORITE** toutes les US du projet, chacune avec un code, numéro ou nom unique, permettant d'ordonner.
- la **valeur** pour le client
- une **description textuelle** claire et complète, accompagnée de maquettes, définissant précisément la US, notamment son début et sa fin.
- les US sont **bien découpées**. Une US devrait porter sur un ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.
- la **référence** aux autres US liées, à faire avant ou après, est indiquée pour bien comprendre le contexte
- les **critères d'acceptation** clairs et complets, sous forme de scénario (voire de checklist), permettant de définir précisément si une US est bien implémentée, complètement (attention aux cas d'erreurs également)

Fournir également avant d'implémenter : 
- une découpe en **tâches techniques** avec les infos nécessaires à l'implémentation, notamment les dépendances techniques de la US : prérequis, endpoints API, tables de la DB, librairies utilisées, 
- la **complexité/durée** estimée, pour aider à planifier le développement et pour comparer par la suite avec l'effort réellement apporté