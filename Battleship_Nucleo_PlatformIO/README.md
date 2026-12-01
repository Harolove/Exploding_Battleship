# Battleship – Code Nucleo

Ce code sert à tester le plateau 8 × 8 sur la NUCLEO-L476RG. On utilise les 64 premières LED du ruban SK6812 et deux encodeurs Pmod ENC pour déplacer le curseur. Le bouton de tir reste à ajouter.

## Branchement

| Signal | Pmod ENC | Nucleo |
|---|---|---|
| Axe X, A | Broche 1 | D5 / PB4 |
| Axe X, B | Broche 2 | D4 / PB5 |
| Axe Y, A | Broche 1 | D3 / PB3 |
| Axe Y, B | Broche 2 | D2 / PA10 |
| Masse des deux encodeurs | Broche 5 | GND |
| Alimentation des deux encodeurs | Broche 6 | 3,3 V |

Les sorties BTN et SWT des encodeurs restent libres.

Pour le ruban, on utilise un 74AHCT125 pour passer le signal DATA de 3,3 V à 5 V.

| Point de départ | Branchement |
|---|---|
| D7 / PA8 de la Nucleo | Entrée `1A` du 74AHCT125 (broche 2) |
| Sortie `1Y` (broche 3) | Résistance de 330 Ω en série, puis `DIN` du ruban |
| `/1OE` (broche 1) | GND |
| `VCC` (broche 14) et `+5V` du ruban | Alimentation externe 5 V |
| `GND` (broche 7) | Masse commune avec la Nucleo, le ruban et l’alimentation |

Mettre un condensateur de 100 nF entre `VCC` et `GND` près du 74AHCT125. Sur les canaux inutilisés, relier les entrées `A` à GND et les entrées `/OE` au 5 V.

## Test du plateau

Les LED sont câblées en serpentin. Le point `(0, 0)` est en haut à gauche, X va vers la droite et Y vers le bas.

| Case au démarrage | Couleur | Ce que ça veut dire |
|---|---|---|
| `(0, 2)` | Blanc | Curseur |
| `(1, 1)` | Vert | Tir dans l’eau |
| `(4, 3)` | Rouge | Bateau touché |
| Autres cases | Bleu | Case non visée |

Quand le curseur quitte une case, elle reprend sa couleur.

## Réglages dans `src/main.c`

| Réglage | Quoi changer |
|---|---|
| `ENCODER_X_DIRECTION` et `ENCODER_Y_DIRECTION` | Mettre `-1` si un axe tourne dans le mauvais sens |
| `ENCODER_X_TRANSITIONS_PER_DETENT` et `ENCODER_Y_TRANSITIONS_PER_DETENT` | `4U` par défaut. Essayer `2U` s’il faut deux crans pour avancer d’une case |
| `BOARD_SERPENTINE` | `1U` pour le serpentin, `0U` si toutes les lignes vont dans le même sens |
| `SK6812_BRIGHTNESS` | Luminosité du ruban, `24U` par défaut |

## Lancer le code

Ouvrir `Battleship_Nucleo_PlatformIO` dans VS Code, brancher la Nucleo en USB sur le port ST-LINK, puis faire **Build** et **Upload** dans PlatformIO (`nucleo_l476rg`).
