# Projet : Architecture JEE et Middleware (Inversion de Contrôle & Injection de Dépendances)

Ce projet illustre les concepts fondamentaux de **l'Inversion de Contrôle (IoC)** et de **l'Injection de Dépendances (DI)** dans une architecture JEE modulaire. L'objectif est de démontrer comment passer d'un couplage fort à un couplage faible en utilisant différentes approches d'instantiation et d'injection.

##  Informations Étudiante
- **Nom :** ABOULFALAH khadija
- **Module :** Architecture JEE et Middleware
- **Professeur :** Mohamed YOUSSFI

---

##  Architecture du Projet

Le projet suit une architecture multicouche classique :
1.  **Couche DAO (Data Access Object) :** Définit l'interface `IDao` et son implémentation `DaoImpl`. Responsable de l'accès aux données.
2.  **Couche Métier (Service) :** Définit l'interface `IMetier` et son implémentation `MetierImpl`. Contient la logique métier et dépend de la couche DAO via des interfaces.
3.  **Presentation :** Différentes classes de test pour démontrer les méthodes d'injection.

---

## Concepts Clés

### Couplage Fort vs Couplage Faible
- **Couplage Fort :** La classe `MetierImpl` instancie directement `DaoImpl` avec `new`. Cela rend le code rigide et difficile à tester.
- **Couplage Faible :** La classe `MetierImpl` utilise une interface `IDao`. L'implémentation concrète est injectée à l'extérieur (IoC Container), permettant une grande flexibilité.

---

##  Méthodes d'Implémentation

### 1. Instanciation Statique (Couplage Fort)
*Fichier : `pres.java`*
Démonstration classique utilisant l'opérateur `new`. Très limité car toute modification nécessite une recompilation.

### 2. Instanciation Dynamique (Reflection)
Utilisation des fichiers de configuration (`config.txt`) et de l'API Reflection de Java pour instancier les classes au moment de l'exécution sans modifier le code source.

### 3. Injection de Dépendances avec Spring (XML)
*Fichier : `PresAvecSpringXml.java`*
Utilisation d'un fichier de configuration XML (`config.xml`) pour définir les beans et leurs relations. Spring gère l'instanciation et l'injection.

### 4. Injection de Dépendances avec Spring (Annotations)
*Fichier : `PressSpringAnnotation.java`*
Approche moderne utilisant les annotations `@Component`, `@Autowired`, `@Repository`, et `@Service`. Plus rapide à développer et moins verbeuse.

---

##  Structure du Projet

```text
src
├── main
│   ├── java
│   │   ├── dao        # Interfaces et implémentations DAO
│   │   ├── metier     # Logique métier et Interfaces
│   │   ├── pres       # Classes de présentation et tests
│   │   └── ext        # Extensions (ex: implémentations DAO alternatives)
│   └── resources
│       └── config.xml # Configuration Spring XML
└── pom.xml            # Dépendances Maven (Spring Core, Context, Beans)
```

---

##  Comment Exécuter

1.  **Cloner le projet.**
2.  **Importer en tant que projet Maven.**
3.  **Exécuter les classes de présentation :**
    - `pres` : Pour voir l'injection manuelle/statique.
    - `PresAvecSpringXml` : Pour voir l'injection via XML.
    - `PressSpringAnnotation` : Pour voir l'injection via Annotations.
