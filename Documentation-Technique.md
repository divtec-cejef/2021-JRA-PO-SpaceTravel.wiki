# Introduction
Dans cette documentation sera expliquer comment utiliser le jeu Space Travel.


# Prérequis
## Matériel
* PC performant compatible avec la Réalité Virtuel (Entrée HDMI indispensable pour l'utilisation du casque VR).
* Écran (pour la saisie du nom des joueurs et le lancement de la partie)
* Clavier & Souris
* Casque VR HTC Vive
* Contrôleur Logitech X52
* Beamer ou une TV (pour le retour d'écran pour le public)
* Amplificateur (pour le son)

## Logiciel
* [Steam](https://store.steampowered.com/about/?snr=1_4_4__global-header)
* Steam VR
* [Logitech X52 Professional HOTAS](https://download01.logi.com/web/ftp/pub/techsupport/simulation/X52_Professional_HOTAS_x64_8_0_213_0.exe)
* L'[exécutable](https://github.com/divtec-cejef/2021-JRA-PO-SpaceTravel/releases/tag/1.0.0) du jeu Space Travel


# Mise en place
## Moniteurs & Clavier/Souris
* Brancher vos périphériques vidéo au PC
* Brancher un clavier et une souris

## Contrôleur X52
1. Télécharger et installer [Logitech X52 Professional HOTAS](https://download01.logi.com/web/ftp/pub/techsupport/simulation/X52_Professional_HOTAS_x64_8_0_213_0.exe)
2. Télécharger et installer [SDL2.dll](https://fr.dll-files.com/sdl2.dll.html) pour le fonctionnement du joystick. (Aussi disponible dans les fichiers du github dans Documentation Logitech x52 Pro)
3. Déposez le fichier SDL2.dll dans le dossier _C:\Windows\System32_
4. Brancher le contrôleur au PC (USB)
5. Vérifier que l'écran du contrôleur sois allumé en vert bien lumineux et non en gris (sinon il sera mal connecter)

## Casque VR HTC Vive
1. Télécharger et installer [Steam](https://store.steampowered.com/about/?snr=1_4_4__global-header)
2. Installer Steam VR depuis Steam
1. Brancher le casque VR au PC (USB & HDMI) et a une prise électrique
2. Brancher les stations de détection du casque VR à une prise électrique
3. Ouvrez Steam VR
4. Calibrer le casque si Steam ne vous l'a pas déjà demandé
5. Depuis Steam VR, déplier le menu déroulant (les 3 barres)
6. Cliquer sur **Configuration de la pièce** puis un assistant va s'ouvrir pour calibrer le casque

## Amplificateur
1. Brancher les hauts parleurs du beamer à l'ampli (Analogue Aux)
2. Brancher l'ampli (Analogue AUX) à la sortie audio de l'ordinateur (Port minijack vert)
3. Brancher l'ampli à une prise électrique

## Lancement du jeu & Vérification
### Lancement du jeu
1. Lancer l'exécutable [SpaceTravel](https://github.com/divtec-cejef/2021-JRA-PO-SpaceTravel/releases/tag/1.0.0)
2. Entrer un nom de joueur puis cliquer sur jouer

### Vérification
1. Un vaisseau (avec vue intérieur) apparaît
2. Une cinématique apparaît (Effets bleu de super vitesse)
3. Un champ d'astéroïde se trouve devant le vaisseau
4. Le vaisseau avance lorsque l'on pousse le manche des gaz vers l'avant (Joystick X52)
5. Le vaisseau tourne à droite & à gauche lorsque l'on pousse le joystick à droite ou à gauche (Joystick X52)
6. Le vaisseau va contre le haut et le bas lorsque l'on pousse le joystick en haut ou en bas (Joystick X52)
7. Le vaisseau tir des lasers lorsque l'on appuie sur la gâchette(derrière en haut) du joystick (Joystick X52)
8. Le champ de vision réagie en fonction de la position du Casque VR
9. Le vaisseau reviens en arrière lorsqu'on dépasse un anneau sans passer à l'intérieur
10. La partie se termine une fois les 8 anneaux franchi ou à 5 minutes par manque de carburant
11. Une fois la partie terminer une cinématique apparaît
12. Une fois la cinématique terminé, le jeux se remet sur l'écran d'accueil avec le tableau des scores