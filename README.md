# Juice Run 3D — Android

Projet Android Capacitor du jeu Juice Run 3D.

## Mode hors ligne

Le jeu et Three.js sont copiés dans `www/` avant la compilation. Three.js est téléchargé pendant la compilation GitHub Actions, puis embarqué dans l'APK : le jeu n'a pas besoin d'Internet pour démarrer ou jouer. Les musiques MP3 facultatives ne sont pas incluses dans ce paquet; la musique synthétisée du jeu reste intégrée.

## Générer l'APK

1. Créer un dépôt GitHub et y envoyer tous les fichiers de ce dossier.
2. Ouvrir l'onglet **Actions** du dépôt.
3. Choisir **Build Juice Run 3D APK**, puis **Run workflow**.
4. À la fin, ouvrir l'exécution réussie et télécharger l'artefact **Juice-Run-3D-APK**.
5. Décompresser l'artefact pour obtenir `app-debug.apk`, puis installer l'APK sur Android.

L'APK n'est pas généré dans cet environnement : la compilation Android est configurée pour être faite par GitHub Actions.
