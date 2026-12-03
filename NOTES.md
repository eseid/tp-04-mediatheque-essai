# TP 4 - Notes

## MED-401 - Un rapport de tests lisible

- Allure branché sur surefire (`allure-junit5` 2.35.5, résultats dans
  `target/allure-results`). Onglet **Behaviors** : `Réservations` → `R1` à `R9`, et les
  domaines Catalogue, Emprunts, Pénalités, Relances. Les tests de R1 (document emprunté,
  document en rayon), R4/R5 (la plus ancienne réservation est servie) et R9 (exemple de la
  spec) sont `CRITICAL`. Les deux zones floues vont avec R1 et R3.
- **Le test qui ment** : `CalculateurPenalitesTest.dix_jours_de_retard_sur_un_livre_coutent_1_40`.
  Sur 6 lancements sans `clean`, il a été exécuté 9 fois : 3 échecs, chacun suivi d'une
  relance verte. Allure le montre avec la marque des relances et son onglet **Retries**.
  Le rapport de surefire, lui, n'affichait que `Tests run: 1` pour sa classe.
- **Pourquoi il échoue** : il tire la catégorie au hasard et attend 1,40 €. Une fois sur
  trois, il tombe sur `ENFANT`, qui ne paie jamais de pénalité. Ce n'est pas un test
  malchanceux, c'est un test faux : sa règle n'est vraie que pour deux catégories sur trois.
- **Pourquoi la CI était verte** : `rerunFailingTestsCount=2` (commit `6d81c9e`) relançait le
  test jusqu'à ce qu'il passe. La CI n'était rouge que si les 3 essais échouaient.
- **Corrigé** : test paramétré sur `ADULTE` et `ETUDIANT` (`@EnumSource`), le cas `ENFANT`
  a déjà son test. `rerunFailingTestsCount` supprimé. Après correction : 45 tests × 5
  lancements, aucun échec, aucune relance.

## MED-402 - Un historique entre deux runs

- `tests-unitaires` (Ubuntu seulement, même si des tests échouent) garde
  `target/allure-results` comme artefact. Le job `rapport-allure`, sur chaque push sur
  `main`, le récupère, installe Allure 2.46.2, lance `allure generate` et publie le
  rapport sur GitHub Pages : https://eseid.github.io/tp-04-mediatheque-essai/
- **Trend** : après trois pushs sur `main`, toujours **un seul point**. Le runner est neuf
  à chaque run, et `allure generate` construit la tendance à partir d'un dossier
  `history/` qu'il cherche dans les résultats : il n'y en avait pas, chaque rapport
  repartait de zéro et remplaçait le précédent sur Pages.
- **Corrigé** : un step récupère le `history/` du rapport publié
  (`${{ steps.pages.outputs.base_url }}/history/`) et le met dans
  `allure-results/history/` avant `allure generate`. Au premier run, rien n'est publié :
  le step continue sans. Ensuite : 2 points, puis 3 points au push suivant.
- Allure est installé dans une version précise (2.46.2), comme Hurl et JMeter au TP 3.
- En passant : `securite-api` était rouge sur `main` dès le départ (alertes ZAP 10063,
  90004 et 10055, en-têtes du TP 3 incomplets). Corrigé dans `ServeurApi.envoyer`.
