# Notes de version — client KiwiSDR ES3C28P (v0.18.1-BETA)

Suivi de tous les correctifs, du plus récent au plus ancien. La version installée s'affiche sur la carte dans Menu › Réglages (ligne **Version**, à toucher pour voir cette liste) et dans la page web de la carte.

Installation : voir [correctifs/INSTALLER_CORRECTIF_8.md](correctifs/INSTALLER_CORRECTIF_8.md).

## Correctif 8 — 25/12/2026 : Squelch rapide, FAX en haute qualité

Le témoin "SQ" est toujours en haut de l'écran Radio (gris quand le squelch est arrêté) : le toucher passe à arrêt, bas, moyen ou haut. FAX : la ligne orange reste à 1 900 Hz (c'est la fréquence de la radio qu'il faut régler) et deux repères N et B marquent le noir et le blanc. L'image est aussi gardée en haute qualité (1 024 points par ligne) : "Sauver SD" l'enregistre ainsi, et la page web (onglet Décodeurs) permet de la télécharger en PNG ou de l'imprimer. Le curseur Luminosité fonctionne aussi quand le fichier User_Setup.h de TFT_eSPI contient la ligne TFT_BL (complément du 26/12).

## Correctif 7 — 18/12/2026 : Version visible, liste des correctifs

La version affichée indique le correctif installé (v0.18.1-BETA-c7). Cet écran liste les correctifs. La reprise automatique ne choisit plus un récepteur qui vient d'échouer. Un récepteur injoignable ne bloque plus la carte 10 s par essai. Les favoris et les récepteurs ajoutés à la main prennent moins de place dans la mémoire des réglages ; si elle est pleine, la carte le signale au lieu d'oublier en silence. Le moniteur est éteint à chaque démarrage.

## Correctif 6b — 17/12/2026 : Boutons de test

Réglages › Moniteur (test) : le bouton "WiFi 30 s" coupe le WiFi puis vérifie que la carte revient seule. Le bouton "Liaison" simule une liaison morte : la carte doit se reconnecter au récepteur.

## Correctif 6 — 17/12/2026 : Démarrage rapide, branchée au PC

Les messages du moniteur série ne bloquent plus la carte quand elle est branchée à un PC dont le moniteur est fermé : fini le démarrage de près d'une minute et les coupures de son.

## Correctif 5 — 17/12/2026 : Reconnexion automatique

Après une coupure de la box, la carte se reconnecte seule (plus d'écran "Configure le WiFi" bloqué). Si plus rien n'arrive du récepteur (waterfall et S-mètre figés), elle se reconnecte au même récepteur, même fréquence. Écran limité à 15 images/s pour laisser du temps au processeur.

## Correctif 4 — 17/12/2026 : Moniteur de diagnostic

Réglages › Moniteur (test) : état de la carte en direct sur le waterfall (processeur, mémoire, WiFi, son reçu). Boîte noire : après un plantage, le moniteur série dit ce que faisait chaque partie du programme.

## Correctif 3b — 17/12/2026 : Son compressé qui disparaissait

En mode "Audio compressé", la carte sautait le dernier octet de chaque paquet de son : le son se dégradait jusqu'au silence. Tout est maintenant décodé, et le son se recale seul en cas de souci.

## Correctif 2 — 17/12/2026 : FT8

Le décodage FT8 tourne sur l'autre moitié du processeur ; les filtres de bruit sont coupés pendant le FT8 ; temps de chaque étape dans le moniteur série.

## Correctif 1 — 17/12/2026 : FT8, onglet FT8, carte SD

La carte ne redémarre plus en lançant le FT8. L'onglet FT8 répond sur l'écran de la carte. Carte SD absente au démarrage : bouton "Relire" (carte formatée en FAT32).

---
Version de base : v0.18.1-BETA. Les corrections sont cumulatives : le dernier correctif contient tous les précédents.
