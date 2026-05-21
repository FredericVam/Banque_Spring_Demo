Projet de démonstration minimal utilisant Spring Boot.

Description:

Ce projet est une application Spring Boot de base contenant uniquement la classe principale :

point d’entrée de l’application
configuration automatique via Spring Boot
structure prête à être étendue

Technologies utilisées:
Java
Spring Boot
Maven

Lancer le projet:
-Compiler et lancer
mvn spring-boot:run

ou :

mvn clean install
java -jar target/demo-0.0.1-SNAPSHOT.jar

Accès:

Une fois lancé, l’application est disponible sur :

http://localhost:8080

Actuellement :

aucun contrôleur n’est défini
aucune route n’est exposée

L’application démarre mais ne renvoie rien

Fonctionnement:

Le fichier principal :

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

Cette annotation :

active la configuration automatique
initialise le contexte Spring
démarre le serveur embarqué (Tomcat)

Améliorations possibles:

ajouter un contrôleur REST (@RestController), une base de données,
des services métier, des endpoints API etc..

Licence:

Usage libre (projet pédagogique)