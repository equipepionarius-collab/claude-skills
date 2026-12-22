---
name: styles-animation
description: "Choisir et décrire un style d'animation (hologramme, néon, papier découpé, isométrique, plan technique, caméra thermique, dessin animé, ASCII, aquarelle, pâte à modeler) et en faire un brief réutilisable pour le code ou un générateur vidéo. À utiliser quand les posts animés se ressemblent tous."
---

# Styles d'animation

Un style doit aider à comprendre le message. Si l'on retient seulement l'effet, il faut en changer.

## Démarrage : l'entretien

Poser les questions, puis attendre. Si l'utilisateur répond « vas-y », avancer avec des hypothèses écrites en tête du résultat.

1. Quel message, en une phrase ? Que doit faire la personne ?
2. Quel format, quelle durée, quelle plateforme ? Avec ou sans son ?
3. Quelles couleurs et polices sont fixes ?
4. Réalisé en code (SVG, CSS, canvas) ou avec un générateur vidéo ?

## 1. Choisir

| Style | Bon pour | À éviter quand |
|---|---|---|
| Hologramme | Un produit ou un système vu en 3D | Le ton est chaleureux ou artisanal |
| Néon | La nuit, la musique, un lancement | Le texte est long |
| Papier découpé | Des histoires simples, enseigner | Il faut un schéma technique précis |
| Isométrique | Processus, usines, bureaux | Il y a une seule idée |
| Plan technique | Construction, méthode, « comment ça marche » | On cherche l'émotion |
| Caméra thermique | Montrer des points chauds, des pertes, l'attention | On n'a pas de vraies mesures |
| Dessin animé | Personnages, humour | Le public est très formel |
| Terminal ASCII | Code, automatisation | Le public ne connaît pas ces codes |
| Aquarelle | Soin, nature, culture | On montre des chiffres et des tableaux |
| Pâte à modeler | Chaleur, vie quotidienne | Le délai est court |

Proposer 2 styles avec une raison chacun, puis 1 choix final.

**Style retenu pour Pionarius : isométrique.** À prendre par défaut pour ses posts animés, sans reposer la question du style : bureaux, dossiers et étapes d'un processus vus de haut, ce que le cabinet montre le plus. Couleurs : bleu marine #162660, cobalt #0062FC, blanc chaud #FAFAF8, 3 teintes par volume. Un autre style seulement si la demande le nomme. Pour une autre marque, choisir dans le tableau.

**Repères visuels**, à recopier dans le brief pour que le style se reconnaisse :

| Style | Ce qui le rend reconnaissable |
|---|---|
| Hologramme | Fond sombre, une couleur translucide, lignes horizontales fines, légère rotation |
| Néon | Fond presque noir, trait lumineux avec halo, allumage progressif, sans clignoter |
| Papier découpé | Aplats, ombre portée courte, bords un peu irréguliers, couches qui glissent |
| Isométrique | Angles de 30°, aucune perspective, 3 teintes par volume (dessus, gauche, droite) |
| Plan technique | Fond bleu uni, quadrillage, traits fins qui se dessinent, lignes de cote sans chiffre (sauf vraie mesure) |
| Caméra thermique | Dégradé du froid au chaud, contours flous, échelle visible |
| Dessin animé | Contour net, 2 tons par couleur, gestes un peu exagérés |
| Terminal ASCII | Police à chasse fixe, une couleur, texte qui s'écrit |
| Aquarelle | Bords qui bavent, transparence, grain du papier, couleur qui s'étend |
| Pâte à modeler | Volumes ronds, petites traces de doigts, 12 images par seconde |

## 2. Écrire le brief

- **Scène** : lieu, objet principal, ce qui change.
- **Aspect** : matière, lumière, contour, couleurs de la marque.
- **Mouvement** : 3 familles de mouvements au plus, avec leur durée. Dix feuilles qui tombent comptent pour une seule. Départ et arrivée en douceur.
- **Texte** : un titre de 6 mots par écran, sans compter le nom de la marque ni les étiquettes du dessin, lisibles au moins 2 secondes, très contrastés avec le fond (rapport de 4,5 au moins). Si les couleurs de la marque ne le permettent pas, poser le texte sur une bande unie.
- **Son** : ou une version qui marche en silence.
- **Fin** : 1 seconde fixe, avec le nom. Exporter cette image finale comme couverture : la première image est souvent presque vide.

En code, ajouter la taille, le nombre d'images par seconde, une version à mouvement réduit et aucun clignotement. Pour obtenir une vidéo : écrire une fonction `render(t)` qui dessine l'image à l'instant t, capturer image par image, puis assembler en MP4 H.264 à 30 images par seconde, avec les polices intégrées au fichier. Avec un générateur, décrire une seule action par plan et garder la même fiche de personnage partout.

## 3. Tester

Faire d'abord 3 secondes : une seule scène, le titre en place vers 0,6 seconde et gardé jusqu'au bout, tous les mouvements finis à 2 secondes, puis 1 seconde fixe. Regarder sur un téléphone, en taille normale, sans le son. Quelqu'un peut-il dire le message ? Sinon, simplifier la scène avant d'améliorer l'aspect.

## 4. Garder

Donner un nom au style, conserver le brief, les réglages et une image fixe. L'utiliser au moins 5 fois avant d'en inventer un autre.

## Règles

- Un style est libre ; les personnages d'un studio, l'œuvre d'un artiste nommé ou la mascotte d'une marque ne le sont pas.
- Pas plus de 3 flashs par seconde.
- Des données décoratives ne doivent pas ressembler à de vraies mesures.
