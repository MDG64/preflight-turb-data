# preflight-turb-data

Grille de turbulence et de vent en altitude, publiée pour
[Preflight Lens](https://preflightlens.com).

Ce dépôt ne contient **que des données générées**. Il n'y a pas de code ici :
le calcul vit dans le dépôt applicatif, privé.

## Ce qu'il y a dedans

La branche **`turb-data`** — et non `main` — porte la grille. Elle est
orpheline et réécrite en force à chaque cycle : un seul commit, jamais
d'historique qui grossit.

```
index.json          le cycle, les échéances, la grille, le pavage, l'encodage
FLxxx/hNNN.png      indice de turbulence par niveau, un octet par point (EDR x 100)
STACK/hNNN.png      les niveaux empilés, sur une maille réduite
MWT/hNNN.png        ondes de relief
CONV/hNNN.png       convection : base, sommet, vigueur
WIND/hNNN/rRcC.png  vent et écart ISA, trois plans (u, v, dT)
```

Adresse de lecture, avec CORS ouvert :

```
https://raw.githubusercontent.com/MDG64/preflight-turb-data/turb-data/index.json
```

## Rythme

Deux fois par jour, au plus tôt à HH+4 h 20 des cycles GFS 00 et 12 Z. Le cycle
effectivement publié est écrit dans `index.json` — c'est lui qui fait foi, pas
l'horodatage du commit.

## Source et licence

Les champs bruts viennent du **Global Forecast System de la NOAA**
(NCEP, GFS 0,25°), production du gouvernement des États-Unis : domaine public,
libre de réutilisation à la source.

La grille calculée à partir de ces champs (indice de turbulence calibré,
réduction à un octet, pavage) est publiée ici pour le seul fonctionnement de
Preflight Lens. Elle est, comme l'application, son code et ses autres bases de
données, sous « tous droits réservés » : pas de réutilisation sans accord.

## Avertissement

Prévision automatique, non vérifiée par un prévisionniste, sans garantie de
disponibilité ni d'exactitude. Aide à la décision avant le vol, jamais un
substitut au dossier météorologique officiel.
