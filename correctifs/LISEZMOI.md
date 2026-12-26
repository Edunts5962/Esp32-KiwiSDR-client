# Correctifs de la v0.18.1-BETA

Le projet complet de ce dépôt contient **déjà tous les correctifs** (version affichée par la carte : **v0.18.1-BETA-c8**). Ce dossier sert seulement à ceux qui ont **déjà** une copie de la v0.18.1-BETA sur leur PC et veulent la mettre à jour sans tout retélécharger.

## Quel fichier prendre ?

**`correctif_8_v0.18.1.zip`** : il contient **tous** les correctifs (1 à 8). Les zips plus anciens (`correctif_1`, `correctif_7`) sont gardés ici seulement pour l'historique.

Procédure complète, avec les trois façons d'installer : **[INSTALLER_CORRECTIF_8.md](INSTALLER_CORRECTIF_8.md)**.

## Installer (5 minutes)

1. Fermez Arduino IDE.
2. Décompressez `correctif_8_v0.18.1.zip`.
3. Copiez le dossier `firmware` qu'il contient **par-dessus** le dossier `firmware` de votre projet, et acceptez de **remplacer** les fichiers. Les autres fichiers ne bougent pas.
4. Rouvrez `firmware/kiwi_console/kiwi_console.ino`, gardez les mêmes réglages qu'avant, puis cliquez sur **Téléverser**.
5. Dans le menu **Outils**, vérifiez que « Erase All Flash Before Sketch Upload » est sur **Disabled**. Ainsi, votre WiFi et vos réglages sont conservés.

## Ce que corrige chaque correctif

| N° | Problème | Correction |
|---|---|---|
| 1 | La carte redémarre en lançant le FT8 ; l'onglet FT8 ne répond pas sur l'écran ; « Pas de SD » | La mémoire du décodage FT8 est déplacée là où il y a de la place ; l'onglet FT8 répond ; bouton **Relire** pour la carte SD (formatée en FAT32). |
| 2 | FT8 lent | Le décodage tourne sur l'autre moitié du processeur ; les filtres de bruit sont coupés pendant le FT8. |
| 3 / 3b | En mode « Audio compressé », le son disparaît par moments | La carte sautait le dernier octet de chaque paquet de son ; tout est maintenant décodé, et le son se recale tout seul en cas de souci. |
| 4 | Diagnostic | **Moniteur** à l'écran (Menu › Réglages › « Moniteur (test) ») et « boîte noire » qui explique un éventuel redémarrage dans le moniteur série. |
| 5 | Waterfall et S-mètre figés, plus de son ; écran « Configure le WiFi » qui ne revient jamais après une coupure de la box | La carte se reconnecte seule à la box, puis au récepteur (même fréquence, même mode). L'écran est limité à 15 images/s pour laisser du temps libre au processeur. |
| 6 | Démarrage très long (écran noir) et coupures quand la carte est branchée à un PC dont le moniteur série est fermé | Les messages du moniteur série ne bloquent plus la carte. |
| 6b | Vérifier ces corrections soi-même | Boutons de test « WiFi 30 s » et « Liaison » sur la ligne « Moniteur (test) » (visibles quand le moniteur est allumé). |
| 7 | Savoir quelle version tourne ; récepteur hors ligne repris sans fin ; page web bloquée par un récepteur injoignable ; récepteur choisi pas retenu (mémoire des réglages pleine) | Version affichée **v0.18.1-BETA-c7** et liste des correctifs (Réglages › toucher la ligne Version) ; la reprise écarte 10 min un récepteur qui vient d'échouer ; attente de connexion raccourcie ; favoris enregistrés à leur taille réelle (la mémoire des réglages ne se remplit plus) et « Mémoire pleine : réglage non enregistré » si ça arrive ; moniteur éteint à chaque démarrage. |
| 8 | Squelch difficile à trouver pour écouter les relais ; image FAX peu exploitable sur le petit écran ; ligne orange du FAX trompeuse | Témoin **SQ** en haut de l'écran Radio : le toucher change le niveau du squelch ; FAX gardé en haute qualité (1 024 points par ligne) : Sauver SD, et dans la page web **Télécharger (PNG)** ou **Imprimer** ; la ligne orange reste à 1 900 Hz, repères N et B ; curseur Luminosité qui marche aussi quand User_Setup.h contient TFT_BL. |

Un problème ? Ouvrez une « Issue » sur ce dépôt avec une photo de l'écran (moniteur allumé) ou une copie du moniteur série d'Arduino IDE.
