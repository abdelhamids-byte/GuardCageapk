GuardCage — Projet Android prêt à compiler en APK
================================================

Ce dossier contient l'application Android GuardCage avec votre logo déjà
converti en icônes Android (mipmap-mdpi à mipmap-xxxhdpi) et l'interface
temps réel intégrée dans app/src/main/assets/index.html.

Option 1 : Avec Android Studio (la plus simple sur PC/Mac)
1. Décompressez GuardCage_Android_Project.zip.
2. Ouvrez le dossier dans Android Studio (File > Open).
3. Attendez la synchronisation Gradle.
4. Cliquez sur Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Récupérez votre fichier APK dans app/build/outputs/apk/debug/app-debug.apk
   et transférez-le sur votre téléphone Android pour l'installer.

Option 2 : Sans installer Android Studio (via GitHub Actions, gratuit)
1. Créez un dépôt sur GitHub et importez tous les fichiers de ce dossier.
2. Ouvrez l'onglet "Actions" sur GitHub et lancez "Build GuardCage APK".
3. Téléchargez l'artefact "GuardCage-APK" généré automatiquement.
