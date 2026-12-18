# Cuisine Noël 26

Données du planning de cuisine du réveillon du 24/12/2026 (4 personnes), pour une future app avec étapes et timers pendant la préparation des 3 jours (mardi 22, mercredi 23, jeudi 24).

## Fichier

`data/plan.json` : `meta` (dates, évènements, ressources, liens vers les recettes Notion, fenêtres de cuisiniers) et `tasks` (55 tâches).

## Une tâche

- `id`, `day` (`tue`, `wed`, `thu`), `title`, `kind` (`active`, `passive`, `pause`), `duration_min`.
- `duration_is_estimate` : absent ou `true` = estimation de manipulation ; `false` = durée donnée par la recette.
- `needs` : ressources occupées. Par défaut : `["mains"]` pour `active`, `[]` pour `passive`. Valeurs : `mains`, `feu`, `four`.
- `after` : liste de `{id, lag_min}`. La tâche peut démarrer `lag_min` minutes après la fin de la dépendance (repos de la pâte, trempage, refroidissement).
- `anchor` : `{event, before_min}`, tâche liée à un évènement de `meta.events` (jeudi soir).
- `timer` : lancer un timer à l'exécution.
- `ingredients`, `steps`, `notes`, `recipe` (clé de `meta.recipes`, lien Notion).

## Calcul des horaires

Les horaires ne sont pas stockés, l'app les calcule :

1. Ressources : 3 feux, 1 « four » (c'est l'airfryer, il n'y a pas de four), `mains` = nombre de cuisiniers (1 par défaut, 2 pendant une fenêtre de `meta.cook_windows`).
2. Une tâche `active` occupe une main. Une tâche `passive` n'occupe pas de main. Une `pause` occupe toutes les mains.
3. Une tâche démarre quand ses dépendances sont terminées (plus `lag_min`) et que ses ressources sont libres.
4. Ordre de démarrage : plus long chemin restant d'abord (chemin critique).
5. Mercredi : départ à 10h30 (`meta.defaults`). Jeudi : tâches sans `anchor` dès 9h30, les autres à `before_min` minutes avant l'évènement.

## Recalcul en cours de journée

- L'utilisateur marque une tâche démarrée ou terminée (heure réelle) : l'app garde ces tâches telles quelles et recalcule toutes les autres à partir de maintenant.
- Si quelqu'un arrive ou part, le nombre de cuisiniers change à l'heure indiquée et le reste est recalculé.
- Si l'heure du repas change, seuls les `anchor` bougent.
- La pause du mercredi (`w_pause`) est placée après le rangement des pierogi par défaut. L'app doit permettre de la déplacer à n'importe quel moment.

## Estimations de départ (calcul glouton)

- Mercredi, 1 cuisinier : fin vers 16h45. Avec 2 cuisiniers dès 10h30 : fin vers 14h20.
- Jeudi : gołąbki en tâches flottantes de 9h30 à environ 12h40, puis table et plats à heure fixe.
- Heure des plats : 20h45, à fixer.

## Écran visé

« Maintenant » : tâches en cours avec quantités, étapes et timers. « Ensuite » : prochaines tâches prêtes, avec l'heure calculée.
