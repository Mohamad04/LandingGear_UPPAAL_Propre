# Landing gear — dossier propre (hydraulique)

Ouvrir d'abord [`README.md`](README.md). Le PDF de référence est dans [`references/landing_system.pdf`](references/landing_system.pdf).

Ordre UPPAAL, du plus léger au système complet :

1. `modeles/01_Base_AnalogSwitch_GeneralEV.xml`
2. `modeles/02_EV_Portes.xml` puis `modeles/03_EV_Trains.xml`
3. `modeles/06_Cylindres_Front_Leger.xml` si la RAM monte
4. `modeles/04_Cylindres_Portes_Trois.xml` puis `modeles/05_Cylindres_Trains_Trois.xml`
5. `modeles/00_Hydraulique_Complet.xml` pour le comportement Fig. 4 (4 électrovannes et 6 vérins)

La partie digitale du PDF n'est pas encore dans ces fichiers. `EnvFourEV` ne fait que basculer les commandes de test.
