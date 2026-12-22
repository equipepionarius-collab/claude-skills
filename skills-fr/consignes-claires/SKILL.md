---
name: consignes-claires
description: "Écrire ou réparer des consignes pour Claude : prompt, instructions de projet, skill, fichier d'agent. À utiliser quand le résultat est à côté, quand Claude s'arrête trop tôt, demande trop ou en fait trop, ou après un changement de modèle."
---

# Consignes claires

Un mauvais résultat vient souvent d'un but absent, d'une limite floue ou d'une vieille règle que personne n'a retirée. Trouver laquelle avant de réécrire.

## Démarrage : l'entretien

Reprendre ce qui est déjà dans la conversation et les fichiers. Poser un bloc par message et attendre. Si l'utilisateur répond « vas-y », avancer avec des hypothèses écrites en tête du résultat.

**Bloc 1. Le travail**
1. Que doit-il exister à la fin, et qui va s'en servir ?
2. Quel texte faut-il réparer ? Coller le prompt, les instructions ou le skill.

**Bloc 2. Le problème**
3. Montrer un mauvais résultat. À quoi aurait-il dû ressembler ?
4. Quel modèle, et avec quel niveau d'effort ?

**Bloc 3. Les limites**
5. Que peut-il faire seul, que faut-il valider, qu'est-ce qui est interdit, et pourquoi ?

## 1. Diagnostiquer

| Ce que l'on voit | Cause probable | Réparation |
|---|---|---|
| Réponse banale | Pas de lecteur, pas d'exemple | Ajouter le lecteur, l'usage et un bon exemple |
| S'arrête à moitié | La fin n'est pas définie | Dire ce que « terminé » veut dire et demander de continuer malgré les erreurs ordinaires |
| Demande la permission pour tout | Prudences floues ou accumulées | Lister les étapes qui ne demandent aucun accord |
| En fait plus que demandé | Pas de périmètre | Dire ce qui doit rester inchangé |
| Silence sur les tâches longues | Aucune nouvelle demandée | Demander une ligne d'avancement toutes les quelques étapes |
| Invente un fait ou un chiffre | Rien n'est prévu quand l'information manque | Donner la source à utiliser et la phrase à écrire quand elle manque : « à compléter » |
| Oublie une règle | Règle noyée, ou contredite ailleurs | Garder une seule version de la règle, à côté de l'étape concernée |
| Lance trop de sous-agents | La délégation est encouragée | Dire quand un sous-agent vaut son coût |
| Compte rendu difficile à lire | Écrit pour lui-même | Demander un texte qui se comprend seul, l'essentiel d'abord |
| Lent sur les demandes simples | Effort trop haut | Baisser le réglage d'effort : écrire « réfléchis moins » n'est pas fiable |

## 2. Réécrire

Suivre cet ordre, et retirer toute partie qui n'apporte rien :

1. **But** : le résultat, le lecteur, l'usage.
2. **Contexte** : faits, fichiers, vocabulaire.
3. **Terminé quand** : des contrôles auxquels on répond par oui ou non.
4. **Liberté et limites** : seul, avec accord, jamais.
5. **Forme** : longueur, structure, langue, un exemple.
6. **Vérification** : comment contrôler avant de répondre.

Pour chaque « jamais » ou « toujours », ajouter où la règle s'applique et pourquoi. « Demander avant de supprimer un fichier, car il n'y a pas de sauvegarde » marche mieux que « ne jamais supprimer ».

## 3. Nettoyer

Lister les règles en double, contradictoires ou dont la raison a disparu. Proposer leur retrait, sans les retirer en silence. Enlever les demandes d'afficher le raisonnement interne du modèle : certains modèles les refusent.

## 4. Tester

Essayer l'ancienne et la nouvelle version sur 3 cas réels : facile, habituel, difficile. Comparer avec la liste « terminé quand ». Lancer chaque essai dans une nouvelle conversation, sans historique : dans celle-ci, Claude connaît déjà la réponse attendue. Si ce n'est pas possible ici, donner les 3 essais à faire à l'utilisateur. Changer une seule chose à la fois. Si la nouvelle version n'est pas meilleure, le dire.

## Livrer

Le nouveau texte prêt à coller, la liste des changements avec leur raison, et les résultats des essais. Si aucun essai n'a été fait, le dire.

## Règles

- Les conseils propres à un modèle vieillissent. Consulter le guide à jour de l'éditeur avant d'en donner.
- Ne pas allonger un prompt qui marche déjà.
- Garder une confirmation avant de payer, envoyer, publier ou supprimer.
