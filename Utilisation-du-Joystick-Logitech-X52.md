# Introduction
Le joystick Logitech X52 Professional HOTAS est un périphérique USB conçu pour les jeux de simulation de vol aérien et spatial. Tout vous sera expliquer comment l'utiliser dans un projet Unreal Engine.

# Matériel
* Ordinateur
* Joystick X52

# Prérequis
## Logiciel
Télécharger le logiciel [X52 Professional H.O.T.A.S](https://download01.logi.com/web/ftp/pub/techsupport/simulation/X52_Professional_HOTAS_x64_8_0_213_0.exe)

## DLL
* Télécharger et installer [SDL2.dll](https://fr.dll-files.com/sdl2.dll.html) pour le fonctionnement du joystick. (Aussi disponible dans les fichiers du github dans Documentation Logitech x52 Pro).
* Déposez-le dans le dossier _C:\Windows\System32_ de préférence.

## Documentation
* [Documentation _Github_](https://github.com/divtec-cejef/2021-JRA-PO-SpaceTravel/tree/main/Documentation%20Logitech%20x52%20Pro)
* [Documentation _Online_](https://chengae.divtec.me/Controlysis-Manual/)


# Ajout du plugin dans le moteur
1. Ouvrir **Epic Games Launcher**
2. Aller dans **Unreal Engine**
3. Aller dans **Bibliothèque**
4. Chercher **Controlysis**
5. Cliquer **Installer dans le moteur**

# Création du projet UE4 utilisant le Joystick
## Créer un nouveau projet Unreal Engine
1. Ouvrir **Unreal Engine 4.25**
2. Sélectionner **Games** puis **Next**
3. Sélectionner **Blank** puis **Next**
4. Sélectionner les options suivantes :
> * Blueprint
> * Maximum Quality
> * Raytracing Disable
> * Desktop / Console
> * No Starter Content
5. Choisir l'emplacement & le nom du projet voulu
6. Cliquer **Create Project**
7. Cliquer sur le menu déroulant **Edit** (qui se trouve tout en haut a gauche de UE4)
8. Cliquer sur **Plugins**
9. Cocher la case **Enabled** pour le plugin **Controlysis**
10. Cliquer sur **Restart Now** en bas de UE4

## Créer un pion
**Pour chaque ajout de bloc dans le Blueprint, il faut faire un clique droit dans le graph ou de tirer le connecteur blanc du bloc précédent et chercher le bloc voulu**
1. Faire un clique droit dans content
2. Choisir **Blueprint Class**
* ![Création d'un pion #1]https://github.com/divtec-cejef/2021-JRA-PO-SpaceTravel/blob/3d9e3bb82523c511b8b628d80578c78572d6cd67/images/01-Pawn_Create.png)
3. Choisir **Pawn**
* ![Création d'un pion #2](https://github.com/divtec-cejef/2021-JRA-PO-SpaceTravel/blob/3d9e3bb82523c511b8b628d80578c78572d6cd67/images/02-Pawn_Create.png)
4. Nommer le pion **BP_Cube**
5. Ouvrir le blueprint du pion en double cliquant sur **BP_Cube**
* ![Blueprint pion](https://github.com/divtec-cejef/2021-JRA-PO-SpaceTravel/blob/3d9e3bb82523c511b8b628d80578c78572d6cd67/images/03-Pawn_Blueprint.png)
6. Sur la gauche, cliquer sur **Add Component** puis sélectionner **Cube**
* ![Ajout Cube](https://github.com/divtec-cejef/2021-JRA-PO-SpaceTravel/blob/3d9e3bb82523c511b8b628d80578c78572d6cd67/images/04-Pawn_CubeComponent.png)
7. Ouvrir l'onglet **Event Graph** et supprimer tout le contenu
8. Ajouter le 1er bloc **Event BeginPlay**
* ![Ajout Event BeginPlay](https://github.com/divtec-cejef/2021-JRA-PO-SpaceTravel/blob/3d9e3bb82523c511b8b628d80578c78572d6cd67/images/05-Pawn_AddBeginPlay.png)
9. Ajouter la suite du blueprint suivant
* ![Ajout BluePrint Initialisation Controlysis](https://github.com/divtec-cejef/2021-JRA-PO-SpaceTravel/blob/3d9e3bb82523c511b8b628d80578c78572d6cd67/images/06-Pawn_ControlysisSetup.png)
> Les blocs suivants sont simplement des comparateurs plus petits ou plus grand que l'on peut trouver simplement en tirant le connecteurs de la valeur a comparer et de rechercher par le signe voulu
> Les blocs "Sets" sont des variables que l'ont initialise.
10. Créer les variables suivantes (en bas à gauche appuyer sur le "+")
> Pour changer la valeur des variables il faut obligatoirement compiler après la création
> * ForwardSpeed (Type : Float / Valeur : 0)
> * PitchSpeed (Type : Float / Valeur : 0)
> * YawSpeed (Type : Float / Valeur : 0)
> * TurnSpeed (Type : Float / Valeur : 25)
> * RotationSpeed (Type : Float / Valeur : 5)
11. Ajouter le bloc **Event Tick**
12. Ajouter la suite du blueprint suivant
* ![](https://github.com/divtec-cejef/2021-JRA-PO-SpaceTravel/blob/d83b2677eab285ac1eee4c297074c3ed83f04f53/images/07-Pawn_Location_Rotation.png)
> Les blocs "x" sont des multiplications il faut donc écrire le signe "* float" pour poser ces blocs 
13. Ajouter un bloc **Add Custom Event** et nommer le **Controlysis Forward**
> Dans les détails de l'event à droite :
> 1. Ajouter un **Input** et nommer le **AxisValue**
> 2. Changer son type et mettre **Float**
* ![](https://github.com/divtec-cejef/2021-JRA-PO-SpaceTravel/blob/d83b2677eab285ac1eee4c297074c3ed83f04f53/images/08-Pawn_CustomEvent.png)
14. Copier / Coller le bloc **Controlysis Forward** et nommer le **Controlysis Up/Down**
15. Copier / Coller le bloc **Controlysis Forward** et nommer le **Controlysis Right/Left**
16. Compiler le blueprint
**Vérifier que les deux event custom qui on été copier aient bien **l'input AxisForward en Float**
17. Ajouter le blueprint suivant
> * Pour l'event **Controlysis Forward**
> ![](https://github.com/divtec-cejef/2021-JRA-PO-SpaceTravel/blob/d83b2677eab285ac1eee4c297074c3ed83f04f53/images/09-Pawn_Forward.png)

> * Pour l'event **Controlysis Up / Down**
> ![](https://github.com/divtec-cejef/2021-JRA-PO-SpaceTravel/blob/d83b2677eab285ac1eee4c297074c3ed83f04f53/images/10-Pawn_UpDown.png)

> * Pour l'event **Controlysis Right / Left**
> ![](https://github.com/divtec-cejef/2021-JRA-PO-SpaceTravel/blob/d83b2677eab285ac1eee4c297074c3ed83f04f53/images/11-Pawn_RightLeft.png)

18. Ajouter le blueprint suivant à la suite de l'**Event Tick**
* ![](https://github.com/divtec-cejef/2021-JRA-PO-SpaceTravel/blob/d83b2677eab285ac1eee4c297074c3ed83f04f53/images/13-Pawn_ControlysisController.png)
19. Aller dans l'onglet **ViewPort**
20. Cliquer sur **Add Component** et chercher **Spring Arm**
21. Cliquer sur **Add Component** et chercher **Camera**
22. Fermer la fenêtre **BP_Cube**

## Créer un GameMode et un PlayerController
1. Faire comme pour la création d'un pion mais choisir **Game Mode Base** et le nommer **GM_Cube**
2. Ouvrir **GM_Cube** et modifier le **Default Pawn Class** et choisir **BP_Cube**
* ![](https://github.com/divtec-cejef/2021-JRA-PO-SpaceTravel/blob/d83b2677eab285ac1eee4c297074c3ed83f04f53/images/14-GM_Modification.png)
3. Compiler, Sauvergarder et Fermer **GM_Cube**
4. Cliquer sur le menu déroulant **Edit** (qui se trouve tout en haut a gauche de UE4)
5. Cliquer sur **Projects Settings**
6. Aller dans **Maps & Modes**
7. Modifier le **Default GameMode** et choisir **GM_Cube**
8. Fermer **Projects Settings**
9. Cliquer sur **Play**


# Mapping Logitech X52 Pro
## Poll Axis
* Axe 0 : Gauche/Droite Manche
* Axe 1 : Avant/Arrière Manche
* Axe 2 : Avant/Arrière Accélération
* Axe 3 : Molette i
* Axe 4 : Molette e
* Axe 5 : Rotation Manche
* Axe 6 : Volume

## Poll Button
* Button 0 : Shoot
* Button 1 : Fire
* Button 2 : Button A
* Button 3 : Button B
* Button 4 : Button C
* Button 5 : 
* Button 6 : Button D
* Button 7 : Button E
* Button 8 : T1
* Button 9 : T2
* Button 10 : T3
* Button 11 : T4
* Button 12 : T5
* Button 13 : T6
* Button 14 : Shoot+

## Poll Hat
* Hat 0 : Joystick Cone