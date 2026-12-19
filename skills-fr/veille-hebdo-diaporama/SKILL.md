---
name: veille-hebdo-diaporama
description: Construire une veille hebdomadaire sourcée sur n'importe quel sujet sous forme de court diaporama (titre, une diapo par thème, tendances, sources), prête à tourner en tâche planifiée chaque lundi.
---

# Veille hebdo en diaporama

Transforme une semaine d'actualités sur un sujet en un diaporama lisible en 5 minutes. Conçu pour tourner seul en tâche planifiée, et aussi à la demande.

Inspiré d'un prompt de tâche planifiée partagé sur TikTok pour une veille PowerPoint hebdomadaire.

## Entrées

- **Sujet** (obligatoire), par exemple « la réglementation de l'IA en Europe » ou « nos 5 concurrents ».
- Public et langue [français].
- Période [les 7 derniers jours, jusqu'à aujourd'hui].
- Sources à privilégier ou à éviter [aucune].
- Format [pptx, 6 à 10 diapos]. Autres : docx, résumé dans la conversation, brouillon d'e-mail.

En tâche planifiée, ne jamais s'arrêter pour poser une question : prendre les valeurs par défaut et les indiquer sur la dernière diapo.

## Méthode

1. Plusieurs recherches web en direct (actualités, sites officiels, presse spécialisée, blogs d'entreprise). Ne garder que ce qui est **publié dans la période**, en vérifiant la date sur la page elle-même.
2. Recouper chaque affirmation, chiffre ou rumeur avec une deuxième source. Sinon, marquer « source unique ».
3. Écarter doublons, communiqués sans nouveauté et tout ce qui est hors période.
4. Regrouper le reste en 3 à 6 thèmes.

## Structure du diaporama

1. Titre : sujet, période avec dates, date de génération.
2. Une diapo par thème : un titre qui énonce l'info, 2 à 4 points clés, chacun avec source et date.
3. « Ce que ça change » : 3 tendances ou conséquences pour le public.
4. « À surveiller la semaine prochaine » : événements datés.
5. Sources : tous les liens utilisés, avec leur date.

Si un skill pptx est disponible, lire son SKILL.md d'abord et suivre ses règles de mise en page.

## Envoi

Envoyer le fichier avec une phrase qui résume la semaine. S'il ne s'est rien passé d'important, le dire au lieu de remplir.

## Règles

- Rien de mémoire : chaque info a un lien et une date.
- Aucune citation ni chiffre inventé. « Non confirmé » vaut mieux qu'une supposition affirmée.
