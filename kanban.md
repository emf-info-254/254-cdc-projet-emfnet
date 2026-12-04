# Kanban – Projet EMFnet (Module 254)

> Déplacez chaque carte (avec ses sous-tâches) d’une colonne à l’autre au fil de l’avancement.
> Indiquez pour chaque carte : **Réalisé par** / **Contrôlé par** (deux membres différents du binôme).
> Durées estimées selon le cahier des charges (total : 15 h).

---

## A faire

- [ ] **0. Organisation du projet** · Rapport §1.1
  - Réalisé par : … · Contrôlé par : …
  - [ ] Répartir les étapes entre les membres (colonnes « Réalisé par » / « Contrôlé par »)
  - [ ] Attribuer les rôles du bac à sable (demandeur, apprenti PhasePro, chef de projet)
  - [ ] Vérifier l’accès au canal Teams de test et au site SharePoint de l’équipe
  - [ ] Créer le rapport à partir du modèle de rapport

- [ ] **1. Analyse du processus actuel et des points de friction** · 1 h · Rapport §2.1, §2.3
  - Réalisé par : … · Contrôlé par : …
  - [ ] Identifier les événements déclencheurs (panne constatée, besoin nouveau)
  - [ ] Identifier les acteurs (maître, apprenti utilisateur, apprenti PhasePro, chef de projet)
  - [ ] Décrire les étapes et les résultats du processus manuel
  - [ ] Lister les points de friction (canaux multiples, oublis, pas de priorisation, travaux non validés, sécurité, perte de connaissances)

- [ ] **2. Diagramme d’activités AVANT (processus manuel)** · 1 h · Rapport §2.2
  - Réalisé par : … · Contrôlé par : …
  - [ ] Définir les couloirs (partitions) par acteur
  - [ ] Modéliser les étapes 1 à 8 de l’état des lieux
  - [ ] Faire apparaître les décisions et les points de friction

- [ ] **3. Diagramme de cas d’utilisation** · 1 h · Rapport §3.1
  - Réalisé par : … · Contrôlé par : …
  - [ ] Acteurs : maître, apprenti utilisateur, apprenti PhasePro, chef de projet, système
  - [ ] Généralisation d’acteurs (ex. : « Demandeur »)
  - [ ] Cas : annoncer une panne, déposer une demande, approuver une demande, traiter un ticket, valider un ticket, consulter l’historique…
  - [ ] Relations « include » / « extend » pertinentes

- [ ] **4. Diagramme d’activités automatisées (pannes et demandes)** · 1,5 h · Rapport §3.2
  - Réalisé par : … · Contrôlé par : …
  - [ ] De la soumission du formulaire à la clôture du ticket
  - [ ] Séparation du traitement panne / demande
  - [ ] Décisions : type, priorité (cours bloqué), approbation, validation
  - [ ] Cas « En attente » et retour « En cours » après refus de validation

- [ ] **5. Diagramme(s) d’états d’un ticket** · 1 h · Rapport §3.3
  - Réalisé par : … · Contrôlé par : …
  - [ ] Choisir : un diagramme par type ou un diagramme unique avec gardes
  - [ ] États : Ouvert, En attente d’approbation, Refusé, À traiter, En cours, En attente, Terminé, Clôturé
  - [ ] Événements et gardes de chaque transition

- [ ] **6. Diagramme de séquences** · 1 h · Rapport §3.4
  - Réalisé par : … · Contrôlé par : …
  - [ ] Scénario : demande approuvée, traitée puis validée
  - [ ] Lignes de vie : demandeur, apprenti PhasePro, chef de projet, Forms, Power Automate, SharePoint, Teams, Approbations, Outlook
  - [ ] Distinguer messages synchrones / asynchrones

- [ ] **7. Formulaire Forms « Support EMFnet » (avec embranchements)** · 0,5 h · Rapport §4.1
  - Réalisé par : … · Contrôlé par : …
  - [ ] Question « Type de ticket » (Panne / Demande)
  - [ ] Branche Panne : catégorie, salle, description, cours bloqué oui/non
  - [ ] Branche Demande : catégorie, description, justification, date souhaitée
  - [ ] Tester les embranchements

- [ ] **8. Liste SharePoint « Tickets EMFnet »** · 0,5 h · Rapport §4.3
  - Réalisé par : … · Contrôlé par : …
  - [ ] Créer les colonnes (type, catégorie, salle, description, cours bloqué, date souhaitée, priorité, statut, demandeur, pris en charge par, rapport, commentaire, dates)
  - [ ] Valeurs de choix du statut alignées sur le diagramme d’états
  - [ ] Créer au moins une vue (« Mes tickets en cours », « Tickets urgents », « Historique clôturé »)

- [ ] **9. Automatisation avec Power Automate** · 3,5 h · Rapport §4.2, §4.4
  - Réalisé par : … · Contrôlé par : …
  - [ ] Flux 1 : réponse Forms → création du ticket SharePoint → courriel de confirmation avec n° de ticket
  - [ ] Aiguillage panne / demande
  - [ ] Panne : statut « Ouvert », priorité Urgente/Normale, alerte Teams avec mention + courriel au chef de projet si urgent
  - [ ] Demande : statut « En attente d’approbation », approbation du chef de projet, « Refusé » (avec motif) ou « À traiter » + message Teams
  - [ ] Passage « En attente » → information du demandeur
  - [ ] Passage « Terminé » → approbation de validation → « Clôturé » + date de clôture + notification, ou retour « En cours » + commentaire à l’apprenti
  - [ ] Éviter les boucles de déclenchement (conditions de déclenchement, colonne de contrôle ou plusieurs flux) et documenter le choix

- [ ] **10. Tests et validation de la solution** · 1,5 h
  - Réalisé par : … · Contrôlé par : …
  - [ ] Scénario panne urgente : de l’annonce à la clôture
  - [ ] Scénario panne normale
  - [ ] Scénario demande approuvée, traitée puis validée
  - [ ] Scénario demande refusée
  - [ ] Scénario travail non validé (retour « En cours »)
  - [ ] Scénario mise « En attente »
  - [ ] Vérifier qu’aucun flux ne boucle

- [ ] **11. Rédaction du rapport** · 1,5 h
  - Réalisé par : … · Contrôlé par : …
  - [ ] Introduction et répartition des tâches (§1)
  - [ ] Analyse (§2) et conception (§3) avec les diagrammes
  - [ ] Réalisation (§4) avec captures d’écran (Forms, flux, liste, notifications)
  - [ ] Démonstration (§5) et conclusion (§6)
  - [ ] Relecture croisée

- [ ] **12. Vidéo (5 à 8 min)** · 1 h · Rapport §5
  - Réalisé par : … · Contrôlé par : …
  - [ ] Écrire le scénario : analyse, points de friction, diagrammes, démo
  - [ ] Démo : panne urgente complète, demande approuvée/validée, au moins un refus
  - [ ] Les deux apprentis prennent la parole
  - [ ] Enregistrer, monter et vérifier la durée

- [ ] **Extension 1 (facultatif) : « Je prends ! » depuis Teams**
  - [ ] Carte adaptative avec bouton « Je prends ! »
  - [ ] Mise à jour « Pris en charge par » + statut « En cours » + réponse dans la conversation
  - [ ] Mise à jour des diagrammes de séquences et d’activités

- [ ] **Extension 2 (facultatif) : Kanban dans Planner**
  - [ ] Plan Planner avec un compartiment par état
  - [ ] Colonne « ID tâche Planner » dans la liste SharePoint
  - [ ] Création et déplacement automatiques des tâches
  - [ ] Correspondance états / colonnes / transitions dans le rapport

- [ ] **Extension 3 (facultatif) : maintenance préventive planifiée**
  - [ ] Liste « Plan de maintenance »
  - [ ] Flux planifié quotidien → tickets « Maintenance préventive » + prochaine échéance
  - [ ] Acteur « Horloge / Temps » et second nœud de départ dans les diagrammes

- [ ] **Extension 4 (facultatif) : base de connaissances automatique**
  - [ ] Liste « Solutions connues » alimentée à la clôture
  - [ ] Ajout des 3 solutions les plus récentes au message Teams d’un nouveau ticket
  - [ ] Mise à jour des diagrammes de séquences et de cas d’utilisation

## En cours

## A valider

## A corriger

## Terminé
