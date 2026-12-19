# Streak 3/3

Application web (installable sur mobile) de suivi de 3 habitudes quotidiennes, avec gamification.

## Les 3 objectifs du soir (bilan à 22h)
1. **Activité physique** : au moins 30 minutes dans la journée
2. **Nutrition** : moins de 1400 kcal, moins de 60 g de glucides, au moins 90 g de protéines
3. **Sommeil** : au moins 7 heures

Une journée compte pour la série seulement si les 3 objectifs sont atteints (journée « clean »). L'app démarre le 19 décembre 2026 : aucun historique avant.

## Gamification
- **Série** : nombre de journées clean consécutives. Elle reste active jusqu'au bilan du soir (si aujourd'hui n'est pas encore rempli, la série court jusqu'à hier).
- **Niveaux** : un niveau toutes les 7 journées clean d'affilée (niveau 1 = 7 j, niveau 2 = 14 j, niveau 3 = 21 j…).
- **Paliers** : 30 j (1 mois), 61 j (2 mois), 91 j, 122 j, 152 j, 183 j… jusqu'à 365 j (1 an). Débloqués selon le record.
- Célébration (confettis) à chaque nouveau niveau ou palier.

## Poids
- Pesée **le samedi**, dans la carte « Mon poids », **indépendante du bilan du soir** : bouton « Enregistrer » dédié, statistiques mises à jour immédiatement. 2 décimales (ex. 72,40). En semaine, le champ permet de rattraper ou corriger la pesée du dernier samedi.
- Objectif : **68,00 kg**.
- **Tendance** : régression linéaire sur les 8 dernières pesées, affichée en kg par semaine.
- **Estimations** : poids prévu à la date du prochain niveau et du prochain palier (si la série continue sans interruption), et date estimée d'atteinte des 68 kg si la tendance est à la baisse.
- Graphique : courbe des pesées, ligne d'objectif, projection en pointillés.

## Stats
Série en cours, record, total de journées clean, niveau max, taux de réussite par objectif sur 30 jours, calendrier depuis le premier jour.

## Utilisation
- Ouvrir `index.html` (ou l'héberger, par exemple avec GitHub Pages) puis « Ajouter à l'écran d'accueil » sur le téléphone.
- On peut remplir ou corriger les 7 derniers jours.
- Photos d'inspiration : le polaroid affiche au hasard une image du dossier `photos/` (`1.jpg` à `14.jpg`). Ce dossier n'est pas versionné (dépôt public) : ajoute tes propres images en local. Sans photos, un dessin de piste s'affiche.
- Données stockées dans le navigateur (localStorage) ; export / import JSON pour sauvegarder. Quand la page est ouverte comme artifact Claude, les bilans sont synchronisés entre appareils via le compte.

Fichiers : `index.html` (app complète), `manifest.json` + `sw.js` + icônes (PWA, hors-ligne).
