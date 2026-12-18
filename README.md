# Streak 3/3

Application web (installable sur mobile) de suivi de 3 habitudes quotidiennes, avec gamification.

## Les 3 objectifs du soir (bilan à 22h)
1. **Activité physique** : au moins 30 minutes dans la journée
2. **Nutrition** : moins de 1400 kcal, moins de 60 g de glucides, au moins 90 g de protéines
3. **Sommeil** : au moins 7 heures

Une journée compte pour la série seulement si les 3 objectifs sont atteints (journée « 3/3 »).

## Gamification
- **Série** : nombre de journées 3/3 consécutives. Elle reste active jusqu'au bilan du soir (si aujourd'hui n'est pas encore rempli, la série court jusqu'à hier).
- **Niveaux** : un niveau toutes les 7 journées parfaites d'affilée (niveau 1 = 7 j, niveau 2 = 14 j, niveau 3 = 21 j…).
- **Paliers** : 30 j (1 mois), 61 j (2 mois), 91 j, 122 j, 152 j, 183 j… jusqu'à 365 j (1 an). Débloqués selon le record.
- Célébration (confettis) à chaque nouveau niveau ou palier.

## Stats
Série en cours, record, total de jours parfaits, niveau max, taux de réussite par objectif sur 30 jours, calendrier des 16 dernières semaines.

## Utilisation
- Ouvrir `index.html` (ou l'héberger, par exemple avec GitHub Pages) puis « Ajouter à l'écran d'accueil » sur le téléphone.
- On peut remplir ou corriger les 7 derniers jours.
- Rappel 22h : bouton « Rappel 22h (agenda) » qui crée un événement quotidien récurrent (.ics). Les notifications navigateur ne partent que si l'app est ouverte.
- Données stockées dans le navigateur (localStorage) ; export / import JSON pour sauvegarder. Quand la page est ouverte comme artifact Claude, les bilans sont synchronisés entre appareils via le compte.

Fichiers : `index.html` (app complète), `manifest.json` + `sw.js` + icônes (PWA, hors-ligne).
