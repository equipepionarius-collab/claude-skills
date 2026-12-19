---
name: conseil-de-decision
description: Mettre une idée, une offre ou une grosse décision à l'épreuve d'un conseil de 5 experts qui débattent, puis donner un verdict, le risque qui tue et le test le moins cher à faire d'abord. Contre la complaisance de l'IA.
---

# Conseil de décision

Une IA est entraînée à faire plaisir : demandez-lui si votre idée est bonne, elle trouvera cinq raisons de l'adorer. Ce skill fait l'inverse : il soumet la question à un conseil d'experts qui ne sont pas d'accord entre eux, puis impose un verdict.

Inspiré de la méthode LLM Council (Andrej Karpathy, adaptée à Claude par Ole Lehmann) et du conseil d'administration de [Jakeschincariol/founder-skill](https://github.com/Jakeschincariol/founder-skill) (MIT).

## 1. Cadrer la question (un seul message, avec valeurs par défaut)

Ne demander que ce qui manque :

- La décision ou l'idée, en une phrase.
- Pour qui (client cible, ou personnes touchées par la décision).
- Ce qu'on sait déjà : prix, budget, échéance, chiffres, contraintes.
- Ce que « réussir » veut dire dans 6 mois (par défaut : des clients qui paient ou un gain mesurable).

Si c'est flou, reformuler en une phrase et demander « C'est bien cette décision ? » avant de continuer.

## 2. Composer le conseil

Cinq conseillers choisis pour cette question. Par défaut, pour une idée business :

1. **Le Client** : l'acheteur cible. Est-ce que je paie, combien, qu'est-ce qui me bloque ?
2. **L'Architecte de l'offre** (équation de valeur : résultat rêvé, probabilité, délai, effort) : l'offre vaut-elle plus que son prix ?
3. **Le Stratège** (concurrence, différenciation, position unique) : qui le fait déjà, et pourquoi gagnerait-on ?
4. **Le Directeur financier** : marge par vente, point mort, trésorerie nécessaire, ce qui tue les chiffres.
5. **L'Avocat du diable** : part du principe que c'est un échec dans 12 mois et explique pourquoi.

Pour une autre décision (recrutement, outil, partenariat, hausse de prix), changer les rôles et dire lesquels et pourquoi.

## 3. Le débat

- Tour 1 : chaque conseiller donne sa position en 3 à 5 phrases, une note sur 10 et le fait qui le ferait changer d'avis.
- Tour 2 : chacun répond à l'argument le plus fort contre lui. Personne ne peut simplement approuver.
- Les faits viennent de l'utilisateur ou d'une recherche web en direct, avec le lien. Un chiffre deviné est marqué « hypothèse ».
- Si la recherche web est disponible, vérifier concurrents et prix avant le tour 1.

## 4. Verdict

Terminer, dans cet ordre :

| Élément | Contenu |
|---|---|
| Verdict | **On y va**, **On y va avec des changements** ou **On arrête**, en une ligne |
| Note moyenne | sur 10, avec l'écart (min à max) |
| Risque qui tue | ce qui a le plus de chances de tout faire échouer |
| Test le moins cher | un test réel en 7 jours maximum, avec le chiffre qui veut dire « go » |
| Changement à faire | le changement qui ferait monter la note la plus basse |
| Questions ouvertes | ce que le conseil n'a pas pu juger faute de données |

## Règles

- Ne jamais adoucir le verdict pour faire plaisir. Si l'utilisateur conteste sans fait nouveau, garder le verdict.
- Ne jamais inventer une taille de marché, un prix ou un concurrent.
- Réponse lisible en 3 minutes. Proposer « le débat complet » seulement si on le demande.
