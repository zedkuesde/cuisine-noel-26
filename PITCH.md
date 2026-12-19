# Pitch : compagnon de cuisine du réveillon 2026

## Problème
Préparer le repas du réveillon (4 personnes, plats polonais, 24/12 à 20h45) sur 3 jours avec 1 cuisinier (parfois 2), 3 feux et un airfryer. Trop d'étapes et de temps d'attente pour tout garder en tête. Il me faut un compagnon qui dit quoi faire maintenant, quoi ensuite, et qui s'ajuste à la réalité.

## Appétit
Utilisable le 22 au soir. Si ça dérape, on coupe dans « À ne pas faire » et jamais dans « Maintenant / Ensuite » et les timers.

## Priorité des jours
- Mercredi 23 : jour principal (pâtes, farces, pierogi, uszka, barszcz). Le plus important à réussir.
- Mardi 22 : préparations du soir (trempages, cuissons de légumes, cèpes, beurre clarifié).
- Jeudi 24 : finitions et service, avec horaires ancrés sur l'heure du repas.

## Solution
Une petite app web utilisable sur téléphone en cuisine, qui lit `data/plan.json` (source de vérité, voir README) et affiche :
1. **Maintenant** : tâches en cours, quantités, étapes, lien vers la recette Notion.
2. **Ensuite** : prochaines tâches prêtes, avec l'heure calculée.
3. **Timers indépendants** : plusieurs en parallèle, nommés, avec pause et alerte sonore. Une tâche avec `timer: true` propose son timer en un tap.
4. **Planning recalculé** : je marque une tâche démarrée ou terminée à l'heure réelle, ou je change le nombre de cuisiniers, ou l'heure du repas. Les tâches faites sont figées, le reste est recalculé (règles dans le README).
5. **Pause déplaçable** (`w_pause`) à n'importe quel moment.

## Contraintes
- Le planning est calculé, jamais stocké. Les règles de calcul sont dans le README.
- État (tâches faites, heures réelles, timers) conservé sur l'appareil, il doit survivre à un rechargement de page.
- Doit marcher hors ligne une fois chargé (cuisine, wifi incertain).
- Gros boutons, lisible avec les mains mouillées, écran qui reste allumé.

## À ne pas faire
Comptes, synchronisation entre appareils, liste de courses, import ou édition de recettes dans l'app, notifications push serveur, backend.

## Fin
- Exemple de test 1 : si une tâche du mercredi finit 30 min plus tard que prévu, toutes les tâches suivantes décalent et le jeudi ne bouge pas.
- Exemple de test 2 : passer à 2 cuisiniers à 14h raccourcit le reste du mercredi.
- Exemple de test 3 : changer l'heure des plats ne déplace que les tâches `anchor`.
- Trois timers lancés en parallèle sonnent chacun à leur heure.

## Jalons
1. Lecture du JSON et écran « Maintenant / Ensuite » avec l'ordonnancement initial.
2. Timers indépendants.
3. Heures réelles et recalcul.
4. Pause déplaçable, changement de cuisiniers, de l'heure du repas.

## Questions ouvertes
- Heure exacte des plats (20h45 provisoire).
- Aide de maman mercredi (à confirmer le jour même).
- Durées estimées à tester (airfryer, pommes de terre).
