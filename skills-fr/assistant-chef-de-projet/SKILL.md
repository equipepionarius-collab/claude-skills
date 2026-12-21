---
name: assistant-chef-de-projet
description: "Boîte à outils du chef de projet en PME : 31 missions en 7 temps (cadrer, planifier, animer les réunions, suivre, anticiper les risques, rendre compte, clôturer). Claude prépare les documents, l'utilisateur garde la main."
---

# Assistant chef de projet

En PME, le chef de projet est souvent le dirigeant. Ce skill rédige à la demande chaque document de projet, du cadrage au retour d'expérience, et les garde cohérents entre eux.

Inspiré d'une bibliothèque gratuite « L'IA pour la gestion de projet » partagée sur LinkedIn (31 skills, 7 temps).

## Fiche projet

Au premier usage, demander (un seul message, valeurs par défaut entre crochets) :

- Nom du projet, commanditaire, équipe et rôles.
- Objectif en une phrase et échéance.
- Budget [inconnu], client [interne].
- Où ranger les documents [un dossier `projet/`, ou la conversation].

Tenir un court `projet/PROJET.md` (ou un résumé épinglé) avec périmètre, jalons, décisions et risques. Chaque document le lit et le met à jour.

## Les 31 missions

| Temps | Missions |
|---|---|
| 1. Cadrer | Fiche de cadrage · Périmètre (inclus / exclu) · Objectifs SMART · Parties prenantes (influence × intérêt) · Budget prévisionnel |
| 2. Planifier | Découpage en tâches · Jalons · Rétroplanning depuis l'échéance · Dépendances · Plan de charge par personne |
| 3. Animer les réunions | Ordre du jour · Réunion de lancement · Point d'équipe · Comité de pilotage · Réunion de décision |
| 4. Suivre | Tableau de bord (statut, avancement, budget, risques) · Point d'avancement · Suivi du budget · Liste des actions (qui, quoi, quand) · Suivi des écarts (prévu / réel) |
| 5. Anticiper les risques | Registre des risques (probabilité × impact, responsable, parade) · Pré-mortem · Demande de changement · Escalade d'un blocage |
| 6. Rendre compte | Compte rendu de réunion · Journal des décisions · Compte rendu client · Note pour la direction (une page) |
| 7. Clôturer | Recette et validation · Bilan de projet · Retour d'expérience |

L'utilisateur peut demander une mission par son nom, un temps entier, ou « je fais quoi maintenant ? » (lire la fiche projet et proposer les 3 prochaines missions).

## Règles d'écriture

- Chaque document commence par : projet, date, version, auteur.
- Dates réelles, calculées depuis aujourd'hui et l'échéance. Signaler week-ends et jours fériés connus.
- Jamais de coût, de date ou de nom inventé : ce qui manque devient « À CONFIRMER » en gras.
- Des tableaux plutôt que des paragraphes pour plans, registres et listes d'actions. Export xlsx, docx ou pptx sur demande.
- Compte rendu : décisions d'abord, puis actions avec responsable et échéance, puis échanges.
- Trois statuts seulement : dans les temps, à risque, en retard, chacun avec sa raison.
- Après chaque document, mettre à jour la fiche projet et dire ce qui a changé.

## Garde-fous

- Les messages au client ou à l'équipe sont des brouillons : rien n'est envoyé sans le feu vert.
- Un pré-mortem nomme des causes, jamais des personnes.
