# MED-101
## tests unitaires
17 tests lancés

classes :
- fr.tilleuls.mediatheque.emprunt.ServiceEmpruntTest
- fr.tilleuls.mediatheque.penalite.CalculateurPenalitesTest
- fr.tilleuls.mediatheque.penalite.GrilleTarifaireTest
- fr.tilleuls.mediatheque.relance.LettreRelanceTest

3 tests unitaires en erreur :
- ServiceEmpruntTest.un_dvd_est_emprunte_pour_une_semaine
- ServiceEmpruntTest.un_livre_est_emprunte_pour_trois_semaines
- ServiceEmpruntTest.une_bd_est_empruntee_pour_deux_semaines

## tests d'intégration
Tests d’intégration :

- fr.tilleuls.mediatheque.emprunt.EmpruntRepositoryJdbcIT
- fr.tilleuls.mediatheque.emprunt.ScenarioQuotaIT :

⇒ tests en échec car nécessitent une bdd PostGreSQL