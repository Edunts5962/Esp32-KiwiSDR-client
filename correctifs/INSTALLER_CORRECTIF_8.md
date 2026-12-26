# Installer la v0.18.1-BETA, correctif 8 (procédure pas à pas)

Après l'installation, la carte affiche **v0.18.1-BETA-c8** dans Menu › Réglages. Touchez la ligne **Version** pour voir la liste des correctifs installés.

Choisissez **une** des trois méthodes.

---

## Méthode A : Arduino IDE (recommandée, garde votre WiFi et vos réglages)

### 1. Télécharger le projet
- Sur la page du dépôt, ouvrez **Releases** (à droite), puis la release **v0.18.1-c8**.
- Cliquez sur **Source code (zip)** et décompressez le fichier sur votre PC.

### 2. Préparer Arduino IDE (seulement la première fois)
1. **Fichier › Préférences › URL de gestionnaire de cartes supplémentaires** : ajoutez
   `https://espressif.github.io/arduino-esp32/package_esp32_index.json`
2. **Outils › Carte › Gestionnaire de cartes** : installez **esp32** d'Espressif, version **3.x** (testé avec 3.3.10).
3. **Outils › Gérer les bibliothèques** : installez **TFT_eSPI** (Bodmer).
4. Remplacez le fichier `User_Setup.h` de TFT_eSPI (dossier `Documents/Arduino/libraries/TFT_eSPI/`) par celui-ci :

```cpp
#define ILI9341_DRIVER
#define TFT_MISO 13
#define TFT_MOSI 11
#define TFT_SCLK 12
#define TFT_CS   10
#define TFT_DC   46
#define TFT_RST  -1
#define LOAD_GLCD
#define LOAD_FONT2
#define LOAD_FONT4
#define SMOOTH_FONT
#define USE_HSPI_PORT
#define SPI_FREQUENCY  80000000
#define SPI_READ_FREQUENCY 20000000
```

### 3. Ouvrir et régler
1. Ouvrez `firmware/kiwi_console/kiwi_console.ino`.
2. Menu **Outils** :
   - Carte : **ESP32S3 Dev Module**
   - PSRAM : **OPI PSRAM** (obligatoire)
   - Flash Size : **16MB (128Mb)**
   - Partition Scheme : **16M Flash (3MB APP/9.9MB FATFS)**
   - Erase All Flash Before Sketch Upload : **Disabled** (sinon le WiFi et les réglages sont effacés)
   - Port : le port USB de la carte

### 4. Téléverser
- Cliquez sur **Téléverser** (la flèche). Comptez 2 à 3 minutes.
- La carte redémarre seule. Vérifiez **v0.18.1-BETA-c8** dans Menu › Réglages.

---

## Méthode B : vous avez déjà le projet sur votre PC (mise à jour rapide)

1. Fermez Arduino IDE.
2. Dans le dossier `correctifs` du dépôt, téléchargez **`correctif_8_v0.18.1.zip`** et décompressez-le.
3. Copiez le dossier `firmware` qu'il contient **par-dessus** le dossier `firmware` de votre projet, et acceptez de **remplacer** les fichiers.
4. Rouvrez `firmware/kiwi_console/kiwi_console.ino`, gardez les mêmes réglages, puis cliquez sur **Téléverser** (étape A.4).

Ce zip contient **tous** les correctifs, de 1 à 8 : inutile d'installer les précédents.

---

## Méthode C : sans compiler (remet la carte à neuf)

1. Téléchargez `binaires/kiwi_console.ino.merged.bin` depuis le dépôt.
2. Écrivez-le à l'adresse **0x0**, par exemple :
   - avec l'outil **Flash Download Tools** d'Espressif (ESP32-S3, adresse 0x0) ;
   - ou avec esptool : `esptool.py --chip esp32s3 write_flash 0x0 kiwi_console.ino.merged.bin`
3. **Attention** : cette méthode efface le WiFi et les réglages. Au démarrage, connectez votre téléphone au réseau WiFi **KiwiSDR-ES3C28P** (mot de passe **kiwisdr123**), ouvrez **192.168.4.1** et ressaisissez votre WiFi.

---

## Ce qui est nouveau dans le correctif 8

- **Luminosité** : le curseur Réglages › Luminosité fonctionne maintenant même si votre `User_Setup.h` contient `#define TFT_BL 45`.
- **Squelch rapide** : le témoin **SQ** est toujours en haut de l'écran Radio (gris = arrêté). Touchez-le pour passer à arrêt › bas (SQ1) › moyen (SQ2) › haut (SQ3). Idéal pour les relais VHF.
- **FAX météo** :
  - Réglez la radio en **USB, 1,9 kHz sous la fréquence annoncée** (ex. DWD 7 880 kHz → 7 878,1 kHz). La ligne orange reste fixe : c'est la fréquence de la radio qu'on règle pour centrer le signal entre les repères **N** (noir) et **B** (blanc).
  - **Sauver SD** enregistre maintenant l'image en haute qualité (1 024 points par ligne).
  - **Page web** de la carte, onglet **Décodeurs** : bouton **Image en haute qualité**, puis **Télécharger (PNG)** ou **Imprimer**.

## Un problème ?

Ouvrez une « Issue » sur le dépôt, avec une photo de l'écran (Menu › Réglages › « Moniteur (test) » allumé) ou une copie du moniteur série d'Arduino IDE (115200 bauds).
