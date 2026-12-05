# Avidex — mon carnet d'oiseaux

Application personnelle (PWA) pour noter les oiseaux observés en randonnée, pays par pays, en ligne comme hors ligne.

## Mettre l'app sur ton téléphone (gratuit, ~5 min)

Une PWA doit être servie en **HTTPS** pour s'installer et marcher hors ligne. Le plus simple : GitHub Pages.

1. Crée un compte sur github.com, puis un dépôt public (ex. `avidex`).
2. « Add file → Upload files » : dépose **tous** les fichiers de ce dossier (`index.html`, `sw.js`, `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`).
3. Settings → Pages → Source : `Deploy from a branch`, branche `main`, dossier `/ (root)`.
4. Après une minute, ouvre `https://TON-PSEUDO.github.io/avidex/` sur ton téléphone.
5. Installe-la :
   - **Android / Chrome** : menu ⋮ → « Installer l'application ».
   - **iPhone / Safari** : bouton Partager → « Sur l'écran d'accueil ».

(Alternatives : Netlify Drop ou Cloudflare Pages, en glissant le dossier.)

## Première utilisation (avec réseau)

1. Onglet **Espèces** → choisis ton pays → « Télécharger la liste ».
   L'app récupère sur GBIF toutes les espèces d'oiseaux signalées dans le pays, avec leurs noms français, anglais et latins.
   Compte 1 à 3 minutes selon le pays. Si ça coupe, relance : ça reprend où ça s'était arrêté.
2. Télécharge aussi les pays de tes prochaines randos **avant** de partir.
3. Ouvre une fois l'onglet **Carte** sur les zones où tu marcheras : les fonds de carte vus restent en cache.

## Sur le terrain (hors ligne)

- **+** : recherche l'espèce (sans accents ni majuscules), GPS, photo, nombre, notes → Enregistrer.
- Fiche espèce : « Je l'ai vu ! » ajoute directement une observation.
- Le GPS du téléphone marche sans réseau.

## Le jeu

- Nouvelle espèce : 10 / 20 / 40 / 80 XP selon sa rareté (commune → très rare), calculée à partir du nombre de données GBIF du pays.
- +2 XP par observation, +5 avec photo, +15 pour un nouveau pays, +25 pour le défi du jour.
- 16 badges, niveaux avec titres, courbe cumulée de tes espèces, observations par mois, progression par pays et par famille.

## Sauvegarde

Les données sont stockées dans le téléphone (IndexedDB). Onglet **Trophées → Exporter** régulièrement (fichier JSON avec les photos), et **Importer** pour restaurer ou changer de téléphone.

Données taxonomiques : GBIF.org.
