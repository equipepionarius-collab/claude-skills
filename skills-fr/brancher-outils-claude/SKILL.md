---
name: brancher-outils-claude
description: "Choisir la façon la plus sûre de relier un logiciel à Claude ou à un agent (connecteur officiel, API, base de données, plateforme d'automatisation, export, contrôle de l'écran), puis installer, tester et documenter. À utiliser quand on entend « notre logiciel ne peut pas se connecter à l'IA »."
---

# Brancher ses outils à Claude

« Ça ne peut pas se connecter » est souvent faux. Il existe six chemins, du plus fiable au moins fiable.

## Démarrage : l'entretien

Poser un bloc par message et attendre. Si l'utilisateur répond « vas-y », avancer avec des hypothèses écrites en tête du résultat.

**Bloc 1. Le besoin**
1. Quel logiciel, quelle formule ou version, en ligne ou installé ?
2. Que doit lire Claude ? Que doit-il modifier ?

**Bloc 2. Les accès**
3. Qui est l'administrateur ? L'entreprise a-t-elle des règles sur les applications connectées ?
4. Quelles données sont personnelles, confidentielles ou réglementées ?

## 1. Choisir le chemin

Les vérifier dans cet ordre et s'arrêter au premier qui couvre tout le besoin, lecture et modification. Un connecteur peut lire sans pouvoir écrire : vérifier la liste de ses actions, pas seulement son existence.

| Chemin | Quand | À surveiller |
|---|---|---|
| 1. Connecteur officiel | L'éditeur ou le catalogue de Claude en propose un | L'étendue des droits demandés |
| 2. API, avec un petit serveur MCP | L'API est documentée | Le rangement des clés, l'entretien |
| 3. Base de données en lecture seule | Logiciel interne, sans API | Une vue restreinte, jamais toute la base |
| 4. Plateforme d'automatisation | L'application existe sur Zapier, Make ou n8n | Le coût par exécution, les données chez un tiers |
| 5. Export programmé | Seul un fichier CSV ou Excel est possible | Des données pas à jour |
| 6. Contrôle de l'écran | Rien d'autre n'existe | Lent et fragile : à surveiller |

Consulter la documentation à jour de l'éditeur, jamais la mémoire : des connecteurs apparaissent et disparaissent.

## 2. Vérifier avant d'installer

- Qui le publie, quelle est la dernière mise à jour, quelle licence ?
- Quels droits demande-t-il, et sont-ils tous nécessaires ?
- Un exemple de démonstration n'est pas un outil de production. Plusieurs serveurs MCP de référence connus (GitHub, Slack, PostgreSQL) ont été archivés : prendre la version entretenue par l'éditeur.
- Faire d'abord un contrôle de sécurité de tout skill, plugin ou serveur externe.

## 3. Un premier ensemble raisonnable

Ne proposer que ce qui sert au travail. Pour une équipe de bureau : mails, agenda, documents, CRM. Pour un développeur : hébergement du code, documentation à jour, essais dans le navigateur, relecture du code et de la sécurité. Plus de 5 au départ est rarement utile.

## 4. Installer et tester

1. Choisir le compte. Pour un outil partagé (CRM, base, site) : un compte dédié avec le moins de droits possible. Pour ses propres mails ou son agenda : son compte, car le connecteur reprend les droits de la personne connectée.
2. Brancher en lecture seule. Si le connecteur ne le propose pas, bloquer les actions d'écriture ou exiger un accord à chaque fois dans ses réglages.
3. Poser 3 questions dont la réponse est déjà connue.
4. Essayer une action interdite, sur une fiche fictive créée pour cela : elle doit échouer. Jamais sur une vraie fiche, au cas où elle réussirait.
5. Autoriser l'écriture sur une fiche d'essai, puis élargir.

L'utilisateur saisit lui-même les mots de passe et les clés. Ne jamais les demander dans la conversation.

## Livrer

Une fiche par branchement : chemin, responsable, droits, données touchées, résultats des essais, façon de le couper.

## Règles

- Ne pas contourner les règles de l'entreprise ni un blocage de l'administrateur.
- Si les conditions de l'éditeur interdisent un chemin, le dire et passer au suivant.
