---
name: usine-a-reels
description: "Produire des vidéos courtes en série avec une chaîne qui se répète : sujets, scripts, voix, modèles d'animation, contrôles automatiques et validation humaine, avec le vrai coût par vidéo. À utiliser quand un reel prend des heures et que l'on veut un rythme régulier."
---

# Usine à reels

Ce skill produit. Pour choisir d'abord un mois de sujets, utiliser `planificateur-reels`.

Une série faite en une nuit ne sert que si les vidéos méritent d'être regardées. Commencer par 3, pas par 30.

**Dire dès le départ ce qui est possible ici.** Avec un environnement de code (Claude Code, ou une session qui exécute des commandes) : scripts, animations, montage et contrôles. Dans une simple conversation : sujets, scripts, découpage plan par plan et liste de contrôle ; le montage se fait dans l'outil de l'utilisateur. Avec un outil vidéo connecté, comme Canva : la vidéo peut aussi être générée ici, en clips courts. Vérifier d'abord la durée, le format et les limites de l'abonnement, annoncer que la génération les consomme, attendre l'accord, puis en faire une seule avant la série. Sans environnement de code ni outil vidéo, le dire et ne pas promettre de vidéo. La voix demande toujours un enregistrement ou un service choisi par l'utilisateur.

## Démarrage : l'entretien

Poser un bloc par message et attendre. Si l'utilisateur répond « vas-y », avancer avec des hypothèses écrites en tête du résultat.

**Bloc 1. La chaîne**
1. Pour qui, sur quelle plateforme, avec quel but ?
2. Trois vidéos qui ont marché, avec leurs chiffres. Aucune encore ? Trois vidéos d'autres comptes que vous auriez aimé faire.

**Bloc 2. Le style**
3. Vraie voix, voix clonée ou sans voix ? Visage, mascotte ou texte ?
4. Couleurs, polices, mots à éviter ?

**Bloc 3. Les moyens**
5. Outils et abonnements disponibles, heures par semaine, qui valide ?

## 1. Trouver les sujets

Étudier jusqu'à 20 vidéos qui ont fait mieux que d'habitude pour leur compte. L'utilisateur donne les liens, le texte ou des captures : ne jamais décrire une vidéo que l'on n'a pas pu ouvrir. Noter l'accroche, la durée, la structure et la promesse. Reprendre le mécanisme, jamais le texte, l'image ou le son.

## 2. Écrire

- Une accroche de 7 ou 8 mots dits à voix haute : c'est ce qui tient en 3 secondes à un rythme normal (150 mots par minute).
- Le problème visible à l'écran dans ces 3 secondes, même sans le son.
- Longueur du script : durée en secondes × 2,5 mots. Pour 30 secondes, 75 mots au plus.
- Une idée, un exemple, une action.
- Le nom de la méthode arrive après le problème.
- Chaque chiffre avec sa source.

## 3. La voix

Cloner seulement sa propre voix, ou celle d'une personne qui a donné son accord écrit. La comparer avec un vrai enregistrement et garder le meilleur. Transcrire l'audio et le comparer au script, mot à mot.

## 4. Animer

Construire 5 modèles réutilisables avant une longue série : ouverture, comparaison, étapes, chiffre, fin. Chacun a ses tailles de texte, durées et marges. L'animation suit le rythme de la voix.

## 5. Contrôler automatiquement, puis à l'œil

Automatique : durée, format, niveau sonore, orthographe, texte hors du cadre, écran vide, script et audio identiques.

Avec ffmpeg, remplacer `reel.mp4` par le fichier :

```bash
ffprobe -v error -show_entries stream=width,height,r_frame_rate:format=duration -of default=nw=1 reel.mp4
ffmpeg -hide_banner -nostats -i reel.mp4 -vf "blackdetect=d=0.3,freezedetect=d=3" -af "loudnorm=print_format=summary" -f null -
ffmpeg -i reel.mp4 -vf "fps=1,scale=180:-1,tile=5x6" -frames:v 1 planche.jpg
```

La première ligne donne la taille (1080 × 1920 en vertical) et la durée. La deuxième signale les écrans noirs, les images figées plus de 3 secondes et le niveau sonore (`Input Integrated` : viser environ -14 LUFS, un repère courant, pas une règle officielle ; à -40, la vidéo paraît muette). La troisième crée une planche d'une image par seconde, pour repérer un texte coupé. Une image figée peut être voulue : vérifier avant de corriger.

À l'œil : regarder une fois sans le son et une fois sur un téléphone. Une personne valide chaque vidéo.

## 6. Calculer

Coût par vidéo = (outils + consommation + temps humain) ÷ vidéos vraiment publiées. Le temps passé sur les vidéos rejetées compte. Exemple fictif : 60 € + 24 € + 12 h à 50 € = 684 €, soit 85,50 € pour chacune des 8 vidéos publiées. Une comparaison avec le tarif d'un professionnel n'est juste qu'à qualité et service égaux.

## Le rythme

3 vidéos, corrections, 5 vidéos, résultats après 7 jours, puis séries de 8 à 10. Arrêter un modèle après deux vidéos nettement sous la médiane du compte, à âge égal.

## Règles

- Dans l'Union européenne, un contenu fait par IA qui peut passer pour une vraie personne, un vrai lieu ou un vrai événement doit être signalé depuis le 2 août 2026 ([Commission européenne](https://digital-strategy.ec.europa.eu/fr/factpages/quick-facts-transparency-rules-ai-systems)). Par prudence, signaler aussi une voix clonée. Vérifier le texte à jour et les règles de la plateforme.
- Aucune musique, image ou personnage sans droits.
- Rien n'est publié sans accord.
