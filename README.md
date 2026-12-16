# truckrs-e2e-mobile

Tests d'interface **Patrol** des apps mobiles Truckrs (Android, puis iOS), joués chaque nuit sur GitHub Actions contre
l'environnement de recette.

- Ce dépôt ne contient que les workflows (`.github/workflows/`) : `patrol-android.yml`, `patrol-ios.yml` (enchaîné à la fin
  du précédent, jamais en même temps) et `patrol-relance.yml` (relance d'un job qui n'a pas obtenu de runner). Les scripts, le code
  des apps et l'outillage de test sont privés et récupérés à chaque passage.
- Le journal public n'affiche que des compteurs (tests réussis, en échec, sans résultat). Tout artefact est chiffré.
- Aucun passage n'est déclenché par une pull request.
