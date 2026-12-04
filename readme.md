# Module 254 – Cahier des charges

> **Projet :** EMF – Réseau EMFnet – Gestion des pannes et des demandes  
> **Réalisation :** binôme d’apprentis de 2e année  
> **Temps alloué :** 15 heures  
> **Outils :** Microsoft Forms, Listes SharePoint, Power Automate, Teams, Outlook

## 1 Projet : Gestion des pannes et des demandes du réseau EMFnet

### 1.1 Contexte

L’École des Métiers de Fribourg (EMF) dispose de son propre réseau pédagogique, EMFnet. Ce réseau (commutateurs, points d’accès Wi-Fi, serveurs, machines virtuelles, imprimantes, comptes utilisateurs) est utilisé chaque jour par les maîtres en informatique pour donner leurs cours et par les apprentis pour leurs travaux pratiques.

EMFnet est exploité par deux apprentis de PhasePro, qui y travaillent durant leur stage d’un semestre, sous la responsabilité du chef de projet, responsable de l’infrastructure réseau et des systèmes. Les apprentis PhasePro changent à chaque semestre.

Aujourd’hui, les pannes et les demandes arrivent par de nombreux canaux (courriels, messages Teams privés, demandes orales dans les couloirs) et ne sont enregistrées nulle part. Certaines pannes sont oubliées, des demandes sont réalisées sans validation et les connaissances se perdent à chaque changement d’équipe PhasePro.

#### 1.1.1 Organisation du projet EMFnet

- Chef de projet – Responsable de l’infrastructure réseau et des systèmes
  - Valide les demandes avant leur réalisation
  - Valide la résolution des pannes et la réalisation des demandes
- Équipe d’exploitation EMFnet
  - 2 apprentis PhasePro (stage d’un semestre) : prennent en charge et traitent les tickets
- Utilisateurs du réseau
  - Maîtres en informatique : utilisent EMFnet pour donner les cours
  - Apprentis en informatique : utilisent EMFnet pour les cours et travaux pratiques

#### 1.1.2 Etat des lieux

Actuellement, le traitement d’une panne ou d’une demande se déroule de la manière suivante :

1.  Un maître ou un apprenti constate une panne (ex. : plus de Wi-Fi en salle de cours) ou a besoin de quelque chose (ex. : une VM pour un module, un accès à un serveur).
2.  Il envoie un courriel au chef de projet, écrit un message Teams privé à l’un des apprentis PhasePro ou les interpelle directement dans le couloir.
3.  Lorsque le chef de projet reçoit le message, il le transfère aux apprentis PhasePro, parfois plusieurs heures plus tard.
4.  Les apprentis PhasePro notent les tâches sur un papier ou dans leurs propres notes. Ils ne savent pas toujours si l’autre apprenti s’en occupe déjà.
5.  Les demandes reçues directement par les apprentis sont souvent réalisées sans que le chef de projet en soit informé (ouverture de ports, création de comptes, droits d’accès…).
6.  Les apprentis traitent la panne ou la demande, puis informent oralement ou par message le demandeur, quand ils y pensent.
7.  Le chef de projet ne contrôle les travaux qu’occasionnellement, lors d’un point hebdomadaire avec les apprentis PhasePro.
8.  Rien n’est documenté de manière centralisée : au changement de semestre, les nouveaux apprentis PhasePro ne disposent d’aucun historique.

Le chef de projet souhaite mettre en place, avec les outils Microsoft 365, un point d’entrée unique : un formulaire numérique sur lequel les maîtres et les apprentis annoncent une panne ou déposent une demande. Les pannes et les demandes doivent ensuite être traitées différemment, être prises en charge par les apprentis PhasePro et être validées par le chef de projet. Chaque ticket doit être suivi et historisé jusqu’à sa clôture.

### 1.2 Mission

Votre mission est de documenter et d’automatiser ces processus en utilisant les outils Microsoft 365 (Forms, Power Automate, Listes SharePoint, Teams, Approbations et Outlook). Un canal Teams est mis à votre disposition comme environnement de test (bac à sable) : le formulaire, la liste SharePoint, les flux et les notifications doivent être réalisés dans l’équipe Teams de ce canal. Dans le bac à sable, les rôles (demandeur, apprenti PhasePro, chef de projet) sont joués par les membres du binôme ; documentez l’attribution des rôles. Vous devrez développer les étapes suivantes :

#### 1.2.1 Pannes et demandes : deux traitements différents

Les pannes et les demandes arrivent par le même formulaire, mais ne suivent pas le même processus :

|                             | **Panne**                                                                                       | **Demande**                                                                                         |
|-----------------------------|-------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| Définition                  | Un service qui fonctionnait ne fonctionne plus (Wi-Fi, prise réseau, serveur, VM, imprimante…). | Un besoin nouveau ou une modification (accès, compte, port/VLAN, VM, logiciel, matériel de cours…). |
| Urgence                     | Urgente si un cours est bloqué, sinon normale.                                                  | Planifiée selon la date souhaitée.                                                                  |
| Validation avant traitement | Non : la panne est traitée directement.                                                         | Oui : le chef de projet approuve ou refuse la demande avant tout travail.                           |
| Validation après traitement | Oui : le chef de projet valide la résolution.                                                   | Oui : le chef de projet valide la réalisation.                                                      |

#### 1.2.2 Détail des étapes (12 à 15 étapes)

Le workflow automatisé démarre dès qu’un maître ou un apprenti soumet le formulaire Microsoft Forms « Support EMFnet ». Le formulaire demande d’abord le type de ticket ; grâce aux embranchements, il affiche ensuite les questions propres à une panne (catégorie, salle, description, cours bloqué oui/non) ou à une demande (catégorie, description, justification, date souhaitée). Power Automate récupère la réponse, crée un ticket dans la liste SharePoint « Tickets EMFnet » et envoie au demandeur un courriel de confirmation avec le numéro du ticket. Le flux oriente ensuite le ticket selon son type.

**Panne :** le ticket passe au statut « Ouvert ». Si un cours est bloqué, la priorité est « Urgente » : une alerte est publiée dans le canal Teams avec une mention des apprentis PhasePro et un courriel est envoyé au chef de projet. Sinon, la priorité est « Normale » et un simple message est publié dans le canal.

**Demande :** le ticket passe au statut « En attente d’approbation » et Power Automate envoie une demande d’approbation au chef de projet. S’il refuse, le ticket passe au statut « Refusé » et le demandeur est informé du motif. S’il approuve, le ticket passe au statut « À traiter » et un message est publié dans le canal Teams.

Un apprenti PhasePro prend ensuite le ticket en charge en indiquant son nom et en passant le statut à « En cours ». Si le traitement est bloqué (pièce à commander, intervention externe, attente d’une information), il passe le ticket « En attente » et le demandeur est informé. Une fois le travail terminé, l’apprenti saisit son rapport d’intervention et passe le ticket au statut « Terminé ».

Power Automate envoie alors une demande d’approbation au chef de projet pour valider le travail. S’il valide, le ticket passe au statut « Clôturé », la date de clôture est enregistrée et le demandeur est notifié. S’il refuse, le ticket revient au statut « En cours » et l’apprenti PhasePro reçoit le commentaire du chef de projet.

#### 1.2.3 Analyser le processus actuel

- Décrivez le processus manuel actuel tel qu’il vous est présenté dans le scénario (événements déclencheurs, acteurs, étapes, résultats).
- Représentez-le dans un diagramme d’activités « AVANT » (avec couloirs / partitions par acteur).
- Identifiez les points de friction (canaux multiples, oublis, absence de priorisation, travaux non validés, risques de sécurité, perte de connaissances entre les semestres, etc.).

#### 1.2.4 Créer des diagrammes UML

Pour représenter les différentes parties du processus automatisé :

- Diagramme de cas d’utilisation : identifiez les acteurs (maître, apprenti utilisateur, apprenti PhasePro, chef de projet, système) et les cas d’utilisation (annoncer une panne, déposer une demande, approuver une demande, traiter un ticket, valider un ticket, consulter l’historique…). Utilisez la généralisation d’acteurs et les relations « include » / « extend » lorsque c’est pertinent.
- Diagramme d’activités : représentez le flux automatisé, de la soumission du formulaire jusqu’à la clôture du ticket, avec la séparation entre le traitement d’une panne et celui d’une demande, ainsi que les décisions (type, priorité, approbation, validation).
- Diagramme d’états : modélisez les états d’un ticket et les événements qui provoquent chaque transition. Les pannes et les demandes ne passent pas par les mêmes états : vous pouvez réaliser un diagramme par type de ticket ou un diagramme unique avec des conditions de garde.
- Diagramme de séquences : montrez l’interaction entre le demandeur, l’apprenti PhasePro, le chef de projet et les outils (Forms, Power Automate, SharePoint, Teams, Approbations, Outlook) pour le scénario complet d’une demande approuvée puis validée.

#### 1.2.5 Proposer une solution

- Développez une solution en utilisant Microsoft 365, en décrivant les outils utilisés à chaque étape et en distinguant ce qui relève de l’organisation (rôles, règles) et ce qui relève de la technique (outils, flux).
- Créez un formulaire Forms unique avec des embranchements (questions différentes pour une panne et pour une demande).
- Créez une liste SharePoint « Tickets EMFnet » dans le site de votre équipe Teams. Structure minimale proposée :

| **Colonne**                   | **Type**         | **Remarque**                                                                                                              |
|-------------------------------|------------------|---------------------------------------------------------------------------------------------------------------------------|
| N° de ticket                  | ID (automatique) | Numéro unique attribué par SharePoint                                                                                     |
| Type de ticket                | Choix            | Panne / Demande                                                                                                           |
| Catégorie                     | Choix            | Réseau filaire, Wi-Fi, Serveur/VM, Compte/accès, Imprimante, Logiciel, Autre                                              |
| Salle                         | Texte            | Salle ou local concerné                                                                                                   |
| Description                   | Texte multiligne | Saisie du demandeur                                                                                                       |
| Cours bloqué ?                | Oui/Non          | Pannes uniquement, détermine la priorité                                                                                  |
| Date souhaitée                | Date             | Demandes uniquement                                                                                                       |
| Priorité                      | Choix            | Urgente / Normale (calculée par le flux)                                                                                  |
| Statut                        | Choix            | Voir les états à modéliser (Ouvert, En attente d’approbation, Refusé, À traiter, En cours, En attente, Terminé, Clôturé…) |
| Demandeur                     | Personne         | Maître ou apprenti ayant rempli le formulaire                                                                             |
| Pris en charge par            | Personne         | Apprenti PhasePro responsable du ticket                                                                                   |
| Rapport d’intervention        | Texte multiligne | Cause, travaux réalisés, configuration modifiée                                                                           |
| Commentaire du chef de projet | Texte multiligne | Motif d’un refus ou d’une correction                                                                                      |
| Date d’ouverture / de clôture | Date et heure    | Permet de mesurer les délais de traitement                                                                                |

- Utilisez Power Automate pour automatiser les étapes du processus (création du ticket, aiguillage panne / demande, détermination de la priorité, publication dans le canal Teams, approbations du chef de projet, envoi de courriels, mise à jour du statut).
- Créez dans la liste au moins une vue utile à l’équipe (ex. : « Mes tickets en cours », « Tickets urgents », « Historique clôturé »).

**Remarque :** un flux déclenché par la modification d’un élément SharePoint qui modifie lui-même cet élément peut se relancer en boucle. Prévoyez une solution (conditions de déclenchement, colonne de contrôle, ou séparation en plusieurs flux) et documentez votre choix.

#### 1.2.6 Organiser le projet

| **Étape**                                                             | **Durée estimée** | **Réalisé par** | **Contrôlé par** |
|-----------------------------------------------------------------------|-------------------|-----------------|------------------|
| Analyse du processus actuel et des points de friction                 | 1h                |                 |                  |
| Conception du diagramme d’activités AVANT (processus manuel)          | 1h                |                 |                  |
| Conception du diagramme de cas d’utilisation                          | 1h                |                 |                  |
| Conception du diagramme d’activités automatisées (pannes et demandes) | 1.5h              |                 |                  |
| Conception du (des) diagramme(s) d’états                              | 1h                |                 |                  |
| Conception du diagramme de séquences                                  | 1h                |                 |                  |
| Création du formulaire Forms (avec embranchements)                    | 0.5h              |                 |                  |
| Création de la liste SharePoint « Tickets EMFnet »                    | 0.5h              |                 |                  |
| Automatisation des tâches avec Power Automate                         | 3.5h              |                 |                  |
| Test et validation de la solution                                     | 1.5h              |                 |                  |
| Rédaction du rapport                                                  | 1.5h              |                 |                  |
| Réalisation de la vidéo (analyse, diagrammes, démo)                   | 1h                |                 |                  |
| **Total**                                                             | **15h**           |                 |                  |

Organisez et répartissez le travail entre les membres de l’équipe. Chaque membre doit participer à la conception et à la réalisation, et doit être capable de reprendre le travail de l’autre.

**Temps alloué : 15 heures (réparties sur plusieurs jours et semaines).**

### 1.3 Extensions facultatives

Une fois le processus de base fonctionnel et validé, le binôme peut réaliser une ou plusieurs des extensions suivantes. Elles sont facultatives et valorisées lors de l’évaluation. Une extension n’est prise en compte que si elle est : réalisée dans Power Automate, intégrée dans les diagrammes UML concernés, documentée dans le rapport (chapitre 4) et montrée dans la vidéo.

#### 1.3.1 Extension 1 : « Je prends ! » depuis Teams

Au lieu de modifier la liste SharePoint pour prendre un ticket en charge, les apprentis PhasePro reçoivent dans le canal Teams une carte adaptative présentant le ticket (type, catégorie, salle, priorité, description) avec un bouton « Je prends ! ». Le premier qui clique devient responsable du ticket : Power Automate enregistre son nom dans la colonne « Pris en charge par », passe le statut à « En cours » et publie une réponse dans la conversation (« Ticket n° X pris en charge par … »).

**UML :** le diagramme de séquences doit montrer l’attente de la réponse (message synchrone) ; le diagramme d’activités montre l’action d’attente de l’événement « clic sur Je prends ».

**Indice technique :** action Teams « Publier une carte adaptative et attendre une réponse ». Attention : la mise à jour de l’élément par ce flux ne doit pas déclencher une boucle avec vos autres flux.

#### 1.3.2 Extension 2 : tableau Kanban dans Planner

Créez un plan Planner dans l’équipe Teams, avec une colonne (compartiment) par état du ticket (Ouvert / À traiter, En cours, En attente, Terminé, Clôturé ; une demande n’apparaît dans le Kanban qu’une fois approuvée). À chaque nouveau ticket, Power Automate crée une tâche Planner dans la première colonne et enregistre l’identifiant de la tâche dans la liste SharePoint. À chaque changement de statut, la tâche est déplacée dans la colonne correspondante ; à la clôture, elle est marquée comme terminée. Les apprentis PhasePro disposent ainsi d’une vue d’ensemble visuelle, affichée sous forme d’onglet dans le canal.

**UML :** chaque colonne du Kanban doit correspondre à un état de votre diagramme d’états. Expliquez dans le rapport la correspondance entre états, colonnes et transitions.

**Indice technique :** actions Planner « Créer une tâche » et « Mettre à jour une tâche » (champ « ID de compartiment ») ; ajoutez une colonne « ID tâche Planner » dans la liste SharePoint.

#### 1.3.3 Extension 3 : maintenance préventive planifiée

Certaines interventions ne sont pas déclenchées par une panne mais par le calendrier (contrôle hebdomadaire des sauvegardes, mise à jour mensuelle du firmware des commutateurs, renouvellement des certificats, nettoyage des comptes d’apprentis en fin de semestre…). Créez une liste SharePoint « Plan de maintenance » (équipement ou service, tâche, fréquence en jours, prochaine échéance). Un flux planifié s’exécute chaque matin : pour chaque tâche dont l’échéance est atteinte, il crée automatiquement un ticket de type « Maintenance préventive » ; ces tickets ne nécessitent pas d’approbation préalable, mais leur réalisation reste validée par le chef de projet, puis calcule et enregistre la prochaine échéance.

**UML :** le temps devient un déclencheur du processus. Ajoutez l’acteur « Horloge / Temps » et le cas d’utilisation correspondant dans le diagramme de cas d’utilisation ; le diagramme d’activités comporte un second nœud de départ (événement temporel).

**Indice technique :** déclencheur « Périodicité » (Recurrence), action SharePoint « Obtenir les éléments » avec une requête de filtre sur la date d’échéance, expression addDays() pour la prochaine échéance.

#### 1.3.4 Extension 4 : base de connaissances automatique

Les apprentis PhasePro changent à chaque semestre et les connaissances acquises se perdent : la base de connaissances permet à l’équipe suivante de profiter des solutions trouvées par les équipes précédentes. Lors de la clôture d’un ticket, Power Automate copie automatiquement les informations utiles dans une liste SharePoint « Solutions connues » (type, catégorie, symptôme ou besoin, solution appliquée, n° de ticket, date). Lorsqu’un nouveau ticket arrive, le flux recherche les solutions déjà connues pour la même catégorie et ajoute les trois plus récentes au message publié dans le canal Teams.

**UML :** ajoutez au diagramme de séquences l’interaction avec la liste « Solutions connues » (écriture à la clôture, lecture à l’ouverture) et, au diagramme de cas d’utilisation, le cas « Consulter les solutions connues ».

**Indice technique :** action SharePoint « Obtenir les éléments » avec filtre sur la colonne « Catégorie », tri par date décroissante et « Nombre maximal » = 3 ; action « Créer un tableau HTML » ou « Joindre » pour la mise en forme.

### 1.4 Livrables

- Un rapport contenant l’analyse du processus actuel, les diagrammes UML (activités AVANT, cas d’utilisation, activités automatisées, états, séquences) et une brève documentation de la solution, conforme à la table des matières publiée sous Notion. Pour ce projet, le chapitre 4.4 « Calendrier partagé (Outlook) » est remplacé par « Notifications et approbations (Teams et Outlook) ».
- La solution Power Automate fonctionnelle dans le canal Teams mis à disposition (formulaire, liste SharePoint, flux).
- Une courte vidéo (5 à 8 minutes) dans laquelle les deux apprentis prennent la parole et présentent :
  - l’analyse du processus actuel et les points de friction ;
  - les diagrammes UML et leurs choix de modélisation ;
  - une démonstration complète : une panne urgente de l’annonce jusqu’à la clôture, et une demande avec approbation, traitement et validation. Montrez aussi au moins un cas de refus (demande refusée ou travail non validé).

### 1.5 Compétences à mobiliser

- Analyse de processus métier (événements déclencheurs, acteurs, étapes, résultats).
- Utilisation des diagrammes UML (cas d’utilisation, activités, états, séquences).
- Distinction entre la partie organisationnelle et la partie technique du processus.
- Utilisation des outils Microsoft 365 (Forms, Listes SharePoint, Power Automate, Teams, Approbations).
- Collaboration et gestion de projet en binôme.
