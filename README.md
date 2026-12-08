# ORB Part I — C/E A.GUERRACHE (Android APK)

Application mobile **100 % hors-ligne** pour la tenue numérique du **Registre des Hydrocarbures Partie I (Oil Record Book Part I — Machinery Space Operations)** conforme à **MARPOL 73/78 Annexe I (Règle 17)**, **OMI MEPC.1/Circ.736/Rev.2** et au guide **INTERTANKO 4th Edition (Janvier 2021)**.

## Fonctionnalités incluses
- **Page d'accueil plein écran** personnalisée (`www/1000029007.jpg`) avec accès rapide et changement de photo depuis le téléphone.
- **Icône Android personnalisée** (`www/1000029008.jpg` & `assets/icon-only.png`) générée automatiquement pour toutes les résolutions d'écran Android.
- **Bilingue Français / Anglais (FR / EN)** dans l'en-tête, tout en conservant les écritures MARPOL officielles en **ANGLAIS MAJUSCULES** (`dd-MMM-yyyy`).
- **Tableau de bord en temps réel** : ROB des caisses IOPP 3.1 (Sludge), IOPP 3.3 (Bilge), Soutes FO/LO/Slop, alerte ≥ 80 %, état OWS 15 ppm & scellé vanne overboard (`BV12`), compte à rebours hebdomadaire `4.8` (7 jours).
- **Assistant guidé complet (Exemples 4.1 à 4.21 + Codes A, B, E, G, I)** avec contrôles automatiques de conformité (débit max OWS 15 ppm, débit max incinérateur, autorisations IOPP 3.2.1 / 3.2.3, ROB négatif, débordement).
- **Registre officiel MARPOL** à 4 colonnes paginé (15/20/25 lignes/page), contre-signature du Capitaine par page, correction réglementaire **4.18b** par trait barré sans suppression, export CSV et impression PDF A4.
- **Déclaration de décharge Directive 2000/59/EU** reproduisant exactement le tableau officiel (Port de destination éditable, `all* / some* / none*` cliquable, tableau 6 colonnes × 10 lignes, synchronisation ORB/Navire, signature tactile ou texte, impression PDF A4 isolée).
- **Suivi Ports de Décharge** (Dernier port + Prochain port avec dates, quantités, importation ORB, envoi vers 2000/59/EU, historique, export CSV et impression A4).
- **Guide de référence complet INTERTANKO 2021** (Sections 2 à 5, bilingue FR/EN).
- **Informations Navire & Caisses 100 % modifiables** + sauvegarde/restauration JSON (fichier + Copier/Coller Android WebView).

## Compilation automatique de l'APK sur GitHub (3 étapes)
1. Créez un nouveau dépôt (repository) sur GitHub (ex. `orb-part1-ce-guerrache`).
2. Décompressez l'archive ZIP et importez **tous les fichiers et dossiers** (y compris le dossier caché `.github/workflows/build-apk.yml`) à la racine du dépôt sur la branche `main`.
3. Ouvrez l'onglet **Actions** sur GitHub : le workflow **Build Android APK (ORB Part I)** démarre automatiquement (environ 3 à 4 minutes). Une fois terminé (icône verte), cliquez dessus et téléchargez l'artefact **`ORB-Part1-CE-GUERRACHE-APK`** contenant le fichier **`ORB-Part1-CE-GUERRACHE.apk`** à installer sur votre téléphone Android.
