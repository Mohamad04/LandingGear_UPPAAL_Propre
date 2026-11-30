# Landing gear system — modèle hydraulique UPPAAL

Modèle temporisé de la chaîne hydraulique du train d'atterrissage, de l'interrupteur analogique jusqu'aux vérins. La référence est le cas d'étude de Frédéric Boniol et Virginie Wiels, *Landing gear system* ([`references/landing_system.pdf`](references/landing_system.pdf)), sections 2 et 3.

Ce dossier remplace, pour la suite du travail, les README séparés des étapes AnalogSwitch, GeneralEV, électrovannes et cylindres. L'archive d'origine est conservée à part. La correspondance des fichiers est dans [`ARCHIVE_README.md`](ARCHIVE_README.md).

**Une unité UPPAAL = 0,1 s.** La pression est normalisée : `HIN = 360`. La position d'un vérin va de 0 à 240.

La partie digitale (PDF sections 4 et 5) n'est pas modélisée. Les commandes électriques viennent d'un environnement de test.

## 1. Ce que le PDF demande

En mode nominal, la sortie du train est : ouvrir les trappes, sortir les trains, fermer les trappes. La rentrée est : ouvrir les trappes, rentrer les trains, fermer les trappes. Les trois trappes partagent les mêmes électrovannes. Les trois trains aussi. On ne commande pas une trappe seule.

```mermaid
flowchart LR
  stub[Env_test]
  stub --> AnalogSwitch
  AnalogSwitch --> GeneralEV
  GeneralEV --> openDoor[EV_open_doors]
  GeneralEV --> closeDoor[EV_close_doors]
  GeneralEV --> extendGear[EV_extend_gears]
  GeneralEV --> retractGear[EV_retract_gears]
  openDoor --> doors[Trois_verins_trappes]
  closeDoor --> doors
  extendGear --> gears[Trois_verins_trains]
  retractGear --> gears
```

| Équipement PDF | Template | Rôle dans le modèle |
|---|---|---|
| Analogical switch, §3.1 | `AnalogSwitch` | Entre la commande et l'électrovanne générale. Fermé : `as2gev = digital2as`. Ouvert : `as2gev = false`. |
| General electro-valve, §3.2 | `GeneralEV` | Monte `generalHout` de 0 à 360 en 1 s, le redescend en 3,6 s. |
| Open / close doors, extend / retract gears | `ElectroValve` | Même automate. Sortie `Hout = generalHout * position / 360`. |
| Door cylinders, §3.3 | `DoorCylinder` | Trois instances, mêmes pressions d'ouverture et de fermeture. |
| Gear cylinders, §3.3 | `GearCylinder` | Trois instances, mêmes pressions d'extension et de rétraction. |

Le vocabulaire du PDF pour une électrovanne est l'inverse de celui d'une trappe. **Closed** veut dire vanne passante (`Hout = Hin` tant que `E` reste vrai). **Open** veut dire sortie à 0. Une trappe ouverte est un état mécanique du vérin, pas l'état de la vanne.

### Figures

![Figure 9 — électrovanne](figures/fig09_electrovanne.png)

![Figure 10 — extension et rétraction d'un vérin](figures/fig10_extension_retraction_verin.png)

![Figure 11 — capteurs des trains](figures/fig11_capteurs_trains.png)

![Figure 12 — capteurs des trappes](figures/fig12_capteurs_trappes.png)

![Durées moyennes du PDF](figures/tableau_durees_moyennes.png)

## 2. Fichiers à ouvrir

| Fichier | Contenu | Quand l'ouvrir |
|---|---|---|
| [`modeles/01_Base_AnalogSwitch_GeneralEV.xml`](modeles/01_Base_AnalogSwitch_GeneralEV.xml) | Interrupteur + électrovanne générale | Palier 1, déjà le plus exercé |
| [`modeles/02_EV_Portes.xml`](modeles/02_EV_Portes.xml) | Base + `evOpenDoor` + `evCloseDoor` | Palier 2, trappes |
| [`modeles/03_EV_Trains.xml`](modeles/03_EV_Trains.xml) | Base + `evExtendGear` + `evRetractGear` | Palier 2, trains |
| [`modeles/04_Cylindres_Portes_Trois.xml`](modeles/04_Cylindres_Portes_Trois.xml) | Deux vannes de trappe + trois vérins | Palier 3 |
| [`modeles/05_Cylindres_Trains_Trois.xml`](modeles/05_Cylindres_Trains_Trois.xml) | Deux vannes de train + trois vérins | Palier 3 |
| [`modeles/06_Cylindres_Front_Leger.xml`](modeles/06_Cylindres_Front_Leger.xml) | Quatre vannes + trappe avant + train avant | Si un modèle à trois vérins sature la RAM |
| [`modeles/00_Hydraulique_Complet.xml`](modeles/00_Hydraulique_Complet.xml) | Quatre vannes + six vérins, Fig. 4 | Référence et Concrete Simulator |

`01` à `05` gardent `EnvPairEV` : deux commandes du circuit étudié. `00` et `06` utilisent `EnvFourEV`, qui bascule les quatre commandes. Ce n'est pas le calculateur.

Ordre de Verifier : **01 → 02 → 03 → 06 → 04 et 05 → 00**. Une requête qui dépasse la RAM s'arrête. On la reprend sur le palier plus petit. On ne la déclare pas verte.

## 3. Parcours déjà fait

### Étape A — AnalogSwitch

L'interrupteur se ferme en 0,8 s (`io2c`, 8 unités), reste fermé au plus 20 s (`closed`, 200 unités), puis s'ouvre en 1,2 s (`ic2o`, 12 unités). Une reprise pendant l'ouverture raccourcit la refermeture. `blocked_open` force la sortie à faux. `blocked_closed` garde l'état logique fermé et recopie l'entrée.

Une version antérieure rendait fausse la propriété « switch fermé ⇒ sortie = commande », à cause d'un décalage entre `digital2as` et `as2gev`. Le modèle repris ici contient la connexion corrigée. La capture rouge est l'échec d'alors, pas le résultat du fichier `01`.

![Ancienne propriété de connexion, non satisfaite](captures/01_analogswitch_connexion_ancienne_rouge.png)

![Fermeture 0,8 s, maintien 20 s, reprise](captures/02_analogswitch_fermeture_0p8s_maintien_20s.png)

![Les deux pannes de l'interrupteur sont atteignables](captures/03_analogswitch_pannes_accessibles.png)

### Étape B — GeneralEV

Commande `as2gev` vraie : montée par pas de 36, soit 1 s jusqu'à 360. Commande fausse : descente par pas de 10, soit 3,6 s jusqu'à 0. Un changement de commande pendant la rampe inverse le sens. Les cinq propriétés de pression ci-dessous ont été vertes sur le modèle base.

![Montée : interrupteur fermé, generalHout = 360](captures/04_generalEV_montee_1s_pression_360.png)

![Descente de la pression générale](captures/05_generalEV_descente_3p6s.png)

![Simulateur : Falling puis Open, generalHout revenu à 0](captures/06_generalEV_simulateur_descente.png)

![Cinq propriétés GeneralEV satisfaites](captures/07_generalEV_cinq_proprietes_vertes.png)

### Étape C — quatre électrovannes

Le même template `ElectroValve` sert pour les quatre circuits. Activation 1 s (pas de 36 sur une position 0..360), désactivation 3,6 s (pas de 10). `refreshPressures()` recalcule les sorties quand `generalHout` change.

Le modèle global v15 (les quatre vannes ensemble, sans vérins) a validé l'absence de deadlock et les bornes de pression. Les propriétés d'extension et de rétraction sont restées rouges, après environ 18,6 millions d'états, 399 s et 3,5 Go. La cause n'est pas démontrée. `03_EV_Trains.xml` sert à rejouer ces propriétés hors de cette composition. Tant qu'elles ne sont pas rejouées, on ne les présente pas comme corrigées.

![v15 : extension et rétraction non atteintes](captures/08_v15_extension_retraction_rouges.png)

![v15 : 18 619 186 états, 3 525 Mo](captures/09_v15_18millions_etats.png)

![Suivi des ressources pendant cette vérification](captures/10_v15_suivi_ressources.png)

![Jeu de requêtes préparé pour les quatre vannes, pas encore lancé sur cette capture](captures/11_requetes_4EV_avant_verification.png)

### Étape D — vérins

Un vérin n'a pas d'entrée électrique. Il bouge seulement si la pression du circuit correspondant est strictement positive.

Trappe, départ `Closed`, `doorClosed = true` :

`Closed → Unlocking → Opening → Open → Closing → Locking → Closed`

Train, départ `DownLocked`, `gearExtended = true`, `pos = 0` :

`DownLocked → UnlockDown → Retracting → LockUp → UpLocked → UnlockUp → Extending → LockDown → DownLocked`

`pos = 240` est la trappe ouverte, ou le train rentré. Pendant le mouvement, les deux capteurs d'extrémité sont faux. Sans pression, `Paused` conserve `pos`. Une pression dans l'autre sens inverse le mouvement. `Blocked` n'a aucune transition sortante : la panne est structurellement permanente. `E<> Blocked` prouve seulement qu'on peut y entrer.

Durées moyennes encodées (pas encore l'intervalle ±20 % du PDF) :

| Mouvement | Avant | Droite et gauche |
|---|---:|---:|
| Trappe, déverrouillage | 0,4 s | 0,4 s |
| Trappe, verrouillage | 0,3 s | 0,3 s |
| Trappe, ouverture | 1,2 s (pas 20) | 1,5 s (pas 16) |
| Trappe, fermeture | 1,2 s (pas 20) | 1,6 s (pas 15) |
| Train, déverrouillage bas ou haut | 0,8 s | 0,8 s |
| Train, verrouillage bas ou haut | 0,4 s | 0,4 s |
| Train, rétraction | 1,6 s (pas 15) | 2,0 s (pas 12) |
| Train, extension | 1,2 s (pas 20) | 1,6 s (pas 15) |

Pour les trappes latérales, l'ouverture dure 1,5 s et la fermeture 1,6 s. Le tableau du PDF indique 1,6 s dans un sens et 1,5 s dans l'autre. À recaler sur la figure 12 avant de conclure sur ces deux durées. Les trains coïncident avec le tableau.

Les XML de vérins sont des modèles de travail. Leurs propriétés n'ont pas encore été relancées dans UPPAAL dans ce dossier.

## 4. Scénarios Concrete Simulator

Partir de `modeles/00_Hydraulique_Complet.xml`, ou de `06` pour un essai plus court. Au départ : interrupteur ouvert, pression 0, trappes fermées verrouillées, trains sortis verrouillés.

**S1 — ouvrir les trois trappes**

1. `handleChan` puis attendre 0,8 s : `analogSwitch.closed`.
2. Mettre `digital2as` à vrai via `inChan` : `as2gev` devient vrai.
3. Laisser `generalEV` monter jusqu'à `generalHout = 360` (1 s de plus).
4. Basculer `cmdOpenDoor` à vrai et laisser `evOpenDoor` atteindre `Closed` avec `houtOpenDoor = 360`.
5. Observer `doorFront`, `doorRight` et `doorLeft` : `Unlocking`, puis `Opening`, puis `Open`, avec le capteur ouvert vrai. Les trois partagent la même pression, avec des pas de position différents.

**S2 — rentrer les trois trains**

1. Reprendre l'état alimenté de S1 (`generalHout = 360`).
2. Basculer `cmdRetractGear` à vrai jusqu'à `houtRetractGear = 360`.
3. Les trois trains passent par `UnlockDown`, `Retracting`, `LockUp`, puis `UpLocked`. Les capteurs `gearRetracted*` deviennent vrais et `gearExtended*` faux.

**S3 — perte de pression et reprise**

1. Pendant `Opening` ou `Retracting`, couper `cmdOpenDoor` ou `cmdRetractGear`, ou ouvrir l'interrupteur pour faire chuter `generalHout`.
2. Le vérin concerné entre en `Paused` et garde `pos`.
3. Rétablir la même pression : le mouvement reprend. Rétablir la pression opposée : le sens change.

**S4 — panne**

Choisir une transition vers `Blocked` sur un vérin, ou `BlockedOpen` / `BlockedClosed` sur une vanne. Aucune transition ne revient vers un état nominal. Pour l'interrupteur, `blocked_open` maintient `as2gev` à faux.

Ces scénarios explorent des exécutions. Ils ne remplacent pas les propriétés de la section suivante. `E<>` dit qu'il existe un chemin, pas que toute commande arrive au bout.

## 5. Propriétés à vérifier

Vert : la propriété est vraie dans le fichier ouvert. Rouge sur un `E<>` : aucun état trouvé dans ce fichier. Ce n'est pas, à lui seul, une panne de l'équipement physique.

### 01 — base

```uppaal
A[] not deadlock
E<> analogSwitch.closed
E<> analogSwitch.io2c
E<> analogSwitch.ic2o
A[] (analogSwitch.io2c imply (analogSwitch.x >= 0 && analogSwitch.x <= 8))
A[] (analogSwitch.ic2o imply (analogSwitch.x >= 0 && analogSwitch.x <= 12))
A[] (analogSwitch.closed imply (analogSwitch.x >= 0 && analogSwitch.x <= 200))
A[] (!as_state imply !as2gev)
A[] (as_state imply (as2gev == digital2as))
A[] (generalEV.Open imply generalHout == 0)
A[] (generalEV.Closed imply generalHout == HIN)
E<> (generalEV.Rising && generalHout == 180)
E<> (analogSwitch.closed && generalEV.Closed && generalHout == HIN)
```

### 02 — vannes de trappe

```uppaal
A[] not deadlock
A[] (generalHout == 0 imply (houtOpenDoor == 0 && houtCloseDoor == 0))
A[] (houtOpenDoor <= generalHout && houtCloseDoor <= generalHout)
E<> evOpenDoor.Rising
E<> evCloseDoor.Rising
E<> (generalEV.Closed && evOpenDoor.Closed && houtOpenDoor == HIN)
E<> (generalEV.Closed && evCloseDoor.Closed && houtCloseDoor == HIN)
E<> evOpenDoor.BlockedOpen
A[] (evOpenDoor.BlockedOpen imply houtOpenDoor == 0)
E<> evCloseDoor.BlockedClosed
```

### 03 — vannes de train

À comparer avec les lignes rouges de la capture v15.

```uppaal
A[] not deadlock
A[] (generalHout == 0 imply (houtExtendGear == 0 && houtRetractGear == 0))
A[] (houtExtendGear <= generalHout && houtRetractGear <= generalHout)
E<> cmdExtendGear
E<> cmdRetractGear
E<> evExtendGear.Rising
E<> evRetractGear.Rising
E<> (generalEV.Closed && evExtendGear.Closed && houtExtendGear == HIN)
E<> (generalEV.Closed && evRetractGear.Closed && houtRetractGear == HIN)
A[] (evExtendGear.BlockedOpen imply houtExtendGear == 0)
E<> evRetractGear.BlockedClosed
```

### 04 — trois trappes

```uppaal
A[] not deadlock
A[] (generalHout == 0 imply (houtOpenDoor == 0 && houtCloseDoor == 0))
E<> (doorFront.Open && doorOpenedFront)
A[] (doorFront.Closed imply doorClosedFront)
E<> (doorRight.Open && doorOpenedRight)
A[] (doorRight.Closed imply doorClosedRight)
E<> (doorLeft.Open && doorOpenedLeft)
A[] (doorLeft.Closed imply doorClosedLeft)
E<> doorFront.Blocked
```

### 05 — trois trains

```uppaal
A[] not deadlock
A[] (generalHout == 0 imply (houtExtendGear == 0 && houtRetractGear == 0))
E<> (gearFront.UpLocked && gearRetractedFront)
A[] (gearFront.DownLocked imply gearExtendedFront)
E<> (gearRight.UpLocked && gearRetractedRight)
A[] (gearRight.DownLocked imply gearExtendedRight)
E<> (gearLeft.UpLocked && gearRetractedLeft)
A[] (gearLeft.DownLocked imply gearExtendedLeft)
E<> gearFront.Blocked
```

### 06 — avant seulement

```uppaal
A[] not deadlock
E<> (doorFront.Open && doorOpenedFront)
A[] (doorFront.Closed imply doorClosedFront)
E<> (gearFront.UpLocked && gearRetractedFront)
A[] (gearFront.DownLocked imply gearExtendedFront)
E<> doorFront.Paused
E<> gearFront.Blocked
```

### 00 — système complet

Jeu court, volontairement. Les preuves détaillées restent dans `01` à `05`.

```uppaal
A[] not deadlock
A[] (generalHout == 0 imply (houtOpenDoor == 0 && houtCloseDoor == 0 && houtExtendGear == 0 && houtRetractGear == 0))
A[] (houtOpenDoor <= generalHout && houtCloseDoor <= generalHout && houtExtendGear <= generalHout && houtRetractGear <= generalHout)
E<> (doorFront.Open && doorOpenedFront)
E<> (gearFront.UpLocked && gearRetractedFront)
A[] (doorFront.Closed imply doorClosedFront)
A[] (gearFront.DownLocked imply gearExtendedFront)
A[] (doorRight.Closed imply doorClosedRight)
A[] (gearLeft.DownLocked imply gearExtendedLeft)
```

### Résultats de ce dossier

| Fichier | État |
|---|---|
| 01, GeneralEV et AnalogSwitch corrigé | Propriétés principales déjà vertes sur les modèles sources. À reconfirmer à l'ouverture de `01`. |
| 02 | Préparé. Pas relancé ici. |
| 03 | Préparé pour rejouer l'échec v15. Pas relancé ici. |
| 04, 05, 06, 00 | Préparés. Compilation et Verifier encore à faire dans UPPAAL. |

`verifyta` n'est pas installé sur la machine qui a généré ces XML. L'ouverture dans UPPAAL reste la validation.

## 6. Limites

- Les durées de vérin sont les moyennes, pas les intervalles ±20 %.
- Le pas de position ne reproduit pas la cinématique continue. Une interruption pendant un déverrouillage remet cette étape à zéro.
- `Paused` simplifie le maintien d'une trappe ouverte si la pression disparaît.
- L'inversion de pression ne code pas les interdictions du calculateur.
- `EnvPairEV` et `EnvFourEV` peuvent activer les deux sens en même temps. Le PDF interdit cette combinaison au logiciel, pas à l'hydraulique seule.
- `A[] not deadlock` n'empêche pas une boucle d'environnement qui ne fait pas avancer les vérins.
- Le modèle `00` peut coûter autant que la v15, ou davantage à cause des six horloges de vérins. D'où les fichiers séparés.

## 7. Phase suivante — partie digitale

Hors de ces XML. Le PDF section 4 décrit la séquence que le logiciel doit produire, et la section 5 les exigences. Branche prévue sur `00_Hydraulique_Complet.xml` :

1. Remplacer `EnvFourEV` par le module de commande.
2. Entrées : poignée Up/Down, capteurs `doorOpened*`, `doorClosed*`, `gearExtended*`, `gearRetracted*`, et plus tard la pression et l'état de l'interrupteur.
3. Sorties : `digital2as` vers l'interrupteur, puis `cmdOpenDoor`, `cmdCloseDoor`, `cmdExtendGear`, `cmdRetractGear`.
4. Scénario nominal unique dans Concrete Simulator : sortie complète, puis rentrée complète.
5. Seulement ensuite : surveillance (health monitoring) et exigences globales.

Jusque-là, une propriété verte sur `00` parle de l'hydraulique excitée par un environnement libre, pas du logiciel de commande.
