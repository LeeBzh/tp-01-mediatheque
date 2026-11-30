# MED-102
tests supplémentaires en echec dans la CI

message d'erreur :

[ERROR] GrilleTarifaireTest.charge_la_grille_officielle_depuis_le_fichier_de_configuration:16 » IllegalState Configuration introuvable dans le classpath : /penalites.properties

le fichier n'est pas trouvé car la casse n'est pas la bonne (windows le détectait quand même pas ubuntu)

=> solution = modifier le nom du fichier Penalites.properties en penalites.properties