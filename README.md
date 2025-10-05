# Système de Gestion de stock

Application de gestion de stock avec Spring Boot (backend) et Angular (frontend).

## Prérequis

- **Java 17+**
- **Node.js 18+** et npm 10.8.2
- **PostgreSQL 12+**
- **Maven 3.6+**
- **Angular CLI 17+**

## Configuration Base de Données

1. Créer une base de données PostgreSQL :
```sql
CREATE DATABASE gestion_clinic;
```

2. Configurer `src/main/resources/application.properties` :
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/gestiondestock2
spring.datasource.username=votre_username
spring.datasource.password=votre_password
```

## Lancement Backend (Spring Boot)

1. **Naviguer vers le dossier racine** :
```bash
cd gestion-de-stock-api Backend
```

2. **Installer les dépendances** :
```bash
mvn clean install
```

3. **Lancer l'application** :
```bash
mvn spring-boot:run
```

Le backend sera accessible sur `http://localhost:8080`

## Lancement Frontend (Angular)

1. **Naviguer vers le dossier frontend** :
```bash
cd Frontend-gs
```

2. **Installer les dépendances** :
```bash
npm install
```

3. **Lancer l'application** :
```bash
ng serve
```

Le frontend sera accessible sur `http://localhost:4200`

## Fonctionnalités Principales

- **Authentification JWT** avec rôles ()
- **Gestion des articles, commandes, fournisseurs, clients** (CRUD complet)

## Comptes par Défaut

Les comptes suivants sont créés automatiquement :

**Admin :**
- Email: ``
- Mot de passe: ``

** :**
- Email: ``
- Mot de passe: ``

** :**
- Email: ``
- Mot de passe: ``

## Architecture

```
gestion-de-stock-api Backend/
├── Frontend-gs/  # Frontend Angular
├── src/main/java/           # Backend Spring Boot 
├── src/main/resources/      # Configuration et ressources
└── README.md
```

## Ports par Défaut

- **Backend** : `http://localhost:8080`
- **Frontend** : `http://localhost:4200`
- **Base de données** : `localhost:5432`

## Dépannage

**Erreur de connexion DB :**
- Vérifier que PostgreSQL est démarré
- Vérifier les credentials dans `application.properties`

**Erreur CORS :**
- Le backend est configuré pour accepter `http://localhost:4200`

**WebSocket non connecté :**
- Vérifier que le backend est démarré avant le frontend
- Les WebSockets utilisent le port 8080

## Technologies Utilisées

**Backend :**
- Spring Boot 3.5.3
- Spring Security (JWT)
- Spring Data JPA
- WebSocket/STOMP
- PostgreSQL

**Frontend :**
- Angular 17
- TypeScript
- RxJS
- WebSocket/STOMP
- Bootstrap/CSS
