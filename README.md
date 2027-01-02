# Mon app

Application web (installable sur mobile) de suivi d'habitudes quotidiennes et du poids, avec gamification.

## Le bilan du soir (22h)
Les 3 objectifs nutrition, qui font la journée clean :
1. **Calories** : moins de 1400 kcal
2. **Glucides** : moins de 60 g
3. **Protéines** : au moins 90 g

En bonus, **optionnel** : **Activité physique** (au moins 30 minutes). Elle ne compte pas pour la journée clean mais reste suivie dans les stats (anneau dédié) et sur le calendrier : pastille menthe pour une journée clean avec activité (jaune pour une journée clean sans activité), point noir pour une activité un jour non clean.

Une journée est « clean » si les 3 objectifs nutrition sont atteints. L'app démarre le 28 décembre 2026, avec un poids de départ de 82,95 kg : aucun historique avant. Toutes les stats sont recalculées à partir des bilans enregistrés.

## Gamification (basée sur le poids)
- Point de départ : la **première pesée**.
- **Paliers** : un palier tous les **2 kg perdus** (−2, −4, −6 kg…).
- **Goals** : un goal tous les **5 kg perdus** (−5, −10 kg…).
- **Objectif final** : 68,00 kg.
- Un palier ou goal atteint reste acquis (calculé sur le poids le plus bas enregistré). Célébration à chaque nouveau palier, goal, et à l'objectif final.
- La **série** de journées clean (3 objectifs nutrition atteints d'affilée) reste suivie dans les stats et sur le polaroid.

## Poids
- Pesée **n'importe quel jour**, dans la carte « Mon poids », **indépendante du bilan du soir** : bouton « Enregistrer » dédié, statistiques mises à jour immédiatement. 2 décimales (ex. 72,40). Un sélecteur de date permet d'enregistrer ou corriger une pesée passée (depuis le départ).
- Objectif : **68,00 kg**.
- **Historique** : liste des pesées (la plus récente en premier) avec l'écart par rapport à la précédente, sous l'encadré « Départ ».
- **Moyenne** : kg perdus par semaine depuis la première pesée ((première pesée − dernière) ÷ semaines écoulées).
- **Tendance** : régression linéaire sur les 8 dernières pesées, affichée en kg par semaine.
- **Estimations** : cartes colorées (💪 palier, 🏆 goal, 👑 objectif final) avec la date estimée d'après la tendance, un compte à rebours, la progression depuis le départ et un message motivant adapté à la tendance.
- Graphique : courbe des pesées, ligne d'objectif, projection en pointillés.

## Stats
Série en cours, record, total de journées clean, paliers atteints, taux de réussite par objectif sur 30 jours, calendrier depuis le premier jour.

## Utilisation
- Ouvrir `index.html` (ou l'héberger, par exemple avec GitHub Pages) puis « Ajouter à l'écran d'accueil » sur le téléphone.
- On peut remplir ou corriger les 7 derniers jours.
- Photos d'inspiration : le polaroid affiche au hasard une image du dossier `photos/` (`1.jpg` à `26.jpg`). Ce dossier n'est pas versionné (dépôt public) : ajoute tes propres images en local. Sans photos, un dessin de piste s'affiche.
- Données stockées dans le navigateur (localStorage) ; export / import JSON pour sauvegarder. Quand la page est ouverte comme artifact Claude, les bilans sont synchronisés entre appareils via le compte.

Fichiers : `index.html` (app complète), `manifest.json` + `sw.js` + icônes (PWA, hors-ligne).

## Navigation

Chaque encart est un onglet, choisi par une barre d'icônes fixe en bas de l'écran : 🏠 accueil (titre et photo), ✅ bilan du soir, 📊 stats (calendrier puis stats comparées aux jours écoulés depuis le départ), ⚖️ poids, 🏆 paliers & goals, 💾 sauvegarde.
