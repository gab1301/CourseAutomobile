# CourseAutomobile

Mini-projet transversal L3 MIAGE — Application Java de gestion et simulation de courses automobiles.

## Structure du projet

- `Voiture.java` : Modèle représentant une voiture (identifiant, nom, marque, vitesse).
- `EtatCourse.java` : Énumération des états possibles d'une course (`EN_PREPARATION`, `EN_COURS`, `TERMINEE`).
- `ParticipationCourse.java` : Gestion de l'avancement d'une voiture au sein d'une course (distance parcourue, tours effectués, temps théorique).
- `Course.java` : Gestion d'une course, simulation tour par tour et calcul du classement.
- `GestionnaireCourses.java` : Gestion du garage (CRUD voitures) et orchestration des courses.
- `ConsoleApp.java` : Interface en ligne de commande (mode interactif et mode `--demo`).
- `Interface.java` : Interface graphique Swing permettant de gérer les voitures et de simuler les courses.

## Compilation et exécution

### 1. Compiler les fichiers sources
```bash
javac *.java
