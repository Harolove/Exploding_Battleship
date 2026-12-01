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

Le point `(0, 0)` est en haut à gauche. X augmente vers la droite et Y vers le bas.

Par défaut, on câble les LED en **serpentin**. On inverse le sens à chaque ligne. Les nombres dans le schéma correspondent aux numéros des LED, en partant de `DIN`.

```text
                       X →
        0   1   2   3   4   5   6   7
Y = 0   1   2   3   4   5   6   7   8    →
Y = 1  16  15  14  13  12  11  10   9    ←
Y = 2  17  18  19  20  21  22  23  24    →
Y = 3  32  31  30  29  28  27  26  25    ←
Y = 4  33  34  35  36  37  38  39  40    →
Y = 5  48  47  46  45  44  43  42  41    ←
Y = 6  49  50  51  52  53  54  55  56    →
Y = 7  64  63  62  61  60  59  58  57    ←
```

Par exemple, le curseur démarre en `(0, 2)`, donc c’est la LED 17 qui s’allume en blanc.

## Réglages dans `src/main.c`

| Réglage | Quoi changer |
|---|---|
| `ENCODER_X_DIRECTION` et `ENCODER_Y_DIRECTION` | Mettre `-1` si un axe tourne dans le mauvais sens |
| `ENCODER_X_TRANSITIONS_PER_DETENT` et `ENCODER_Y_TRANSITIONS_PER_DETENT` | `4U` par défaut. Essayer `2U` s’il faut deux crans pour avancer d’une case |
| `BOARD_SERPENTINE` | `1U` pour le serpentin, `0U` si toutes les lignes vont dans le même sens |
| `SK6812_BRIGHTNESS` | Luminosité du ruban, `24U` par défaut |

## Lancer le code

Ouvrir `Battleship_Nucleo_PlatformIO` dans VS Code, brancher la Nucleo en USB sur le port ST-LINK, puis faire **Build** et **Upload** dans PlatformIO (`nucleo_l476rg`).
