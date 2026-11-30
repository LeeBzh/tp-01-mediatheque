# MED-104
### Questions
- pourquoi un vrai PostgreSQL plutôt qu'une base en mémoire ? 

=> Base H2 ne se comporte pas comme une base postgres (types, syntaxe). 
le test d'integration est utile car utilise une bdd avec meme schema.sql que la prod donc tests plus fiables et iso.

- Que se passe-t-il si quelqu'un supprime la variable MEDIATHEQUE_DB_URL du workflow ? La CI le détecte-t-elle ?

=> avec @EnabledIfEnvironmentVariable(named = "MEDIATHEQUE_DB_URL", matches = ".+") en début des tests, si la variable est absente les tests sont skipped et le job reste vert.
La CI ne détecte rien.