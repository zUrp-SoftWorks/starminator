## De la brute à la pile

Pour chaque brute, les pixels restent en nombres entiers :

1. **Calibrer** : ôter le dark, sinon l'offset ; diviser par le flat.
2. **Pixels chauds** : remplacés d'après leurs voisins de même couleur.
3. **Dématricer** : Malvar (pleine résolution) ou superpixel (4 points font 1 pixel).
4. **Mesurer le ciel** : son niveau et son bruit.
5. **Repérer les étoiles** : ce qui dépasse 6 fois le bruit, 1 000 au plus, recentrées.
6. **Aligner** sur la référence : 25 étoiles communes au moins, un demi-pixel d'erreur au plus, sinon la brute est refusée. Rotation, échelle, et perspective si les étoiles la prouvent.
7. **Normaliser** : l'éclat, le niveau du ciel et sa pente sont ramenés à ceux d'une même brute.
8. **Peser** d'après le bruit et l'éclat : voilée ou sous la lune, une brute compte moins.
9. **Recaler** : chaque pixel de la pile est tiré de 16 pixels de la brute, chaque couleur à sa vraie place.
10. **Rejeter**, pixel par pixel, ce qui s'écarte de plus de 3 sigmas ; les 15 premières brutes se jugent ensemble.
11. **Empiler** : la moyenne pesée.

À côté, sans toucher à la pile : la largeur des étoiles, et la position dans le ciel, cherchée une fois.

## De la pile à l'image

La pile ne change jamais, on travaille sur une copie. Entre parenthèses, les réglages à l'écran.

1. **Réduire** à la taille de l'écran ; pas pour l'image enregistrée.
2. **Ôter le dégradé** : une surface lisse, qui passe sous les nébuleuses.
3. **Adoucir les bords**, là où peu de brutes passent.
4. **Ôter les aigrettes**, mises de côté.
5. **Ôter les étoiles** que le catalogue Gaia connaît ; le trou se remplit avec la lumière autour. Ce qu'il ne connaît pas reste : une supernova, par exemple.
6. **Calmer** le grain, sur l'image sans étoiles (*Lissage*).
7. **Régler les couleurs** : une étoile comme le Soleil devient blanche.
8. **Redessiner les étoiles**, fines, avec l'éclat et la couleur de Gaia (*Étoiles*, *Étoiles faibles*, *Aigrettes*).
9. **Retenir les petits objets vifs** : une petite nébuleuse planétaire ne vire pas au blanc.
10. **Relief** : veines sombres et crêtes (*Relief*).
11. **Étirer** : une courbe réglée d'après l'image elle-même (*Ciel*, *Couleur*).
12. **Poser le noir** (*Noir*).

**Vous comptez encore en minutes ?**
