# ÉLÉMENTS — jeu pour apprendre le tableau périodique

## Tester
Ouvrir `index.html` dans un navigateur. Pour tester l'installation PWA et le mode hors connexion, utiliser un hébergement HTTPS (GitHub Pages par exemple).

## Publier gratuitement avec GitHub Pages
1. Créer un dépôt GitHub public, par exemple `elements`.
2. Ajouter `index.html`, `manifest.json` et `sw.js` à la racine du dépôt.
3. Dans **Settings > Pages**, choisir **Deploy from a branch**, puis `main` et `/ (root)`.
4. Attendre la publication, puis ouvrir l'adresse fournie par GitHub Pages sur le téléphone.
5. Sur Android/Chrome : menu ⋮ > **Installer l'application** ou **Ajouter à l'écran d'accueil**.

## Contenu de la première version
- Tableau périodique interactif et recherche.
- Fiche d'identité d'un élément au toucher.
- Quiz à choix multiples : 20 premiers éléments, tableau complet, symboles moins intuitifs.
- Progression et bonnes réponses enregistrées localement sur l'appareil.
- Interface responsive et PWA avec cache hors connexion.

Les statistiques sont stockées dans le navigateur de l'appareil. Cette version ne synchronise pas les données entre plusieurs appareils.
