# Introduction
Le joystick Logitech X52 Professional HOTAS est un périphérique USB conçu pour les jeux de simulation de vol aérien et spatial. Tout vous sera expliquer comment l'utiliser dans un projet Unreal Engine.

# Matériel
* Ordinateur
* Joystick X52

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
![Création d'un pion #1](https://github.com/divtec-cejef/2021-JRA-PO-SpaceTravel/blob/e70ec93b18e63f84746e17f1ed5a50eae9b4bdf5/tuto-images/01-CreatePawn.png)

3. Choisir **Pawn**
![Création d'un pion #2](https://github.com/divtec-cejef/2021-JRA-PO-SpaceTravel/blob/e70ec93b18e63f84746e17f1ed5a50eae9b4bdf5/tuto-images/02-CreatePawn.png)

4. Nommer le pion **BP_Cube**
5. Ouvrir le blueprint du pion en double cliquant sur **BP_Cube**
6. Sur la gauche, cliquer sur **Add Component** puis sélectionner **Cube**
7. Ouvrir l'onglet **Event Graph** et supprimer tout le contenu
8. Ajouter le 1er bloc **Event BeginPlay**
9. Ajouter la suite du blueprint suivant

> Les blocs suivants sont simplement des comparateurs plus petits ou plus grand que l'on peut trouver simplement en tirant le connecteurs de la valeur a comparer et de rechercher par le signe voulu

10.