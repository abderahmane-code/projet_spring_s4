# Mini Projet Bibliotheque

Ce projet est une API REST Spring Boot avec une petite interface web pour gerer une bibliotheque.
Il permet de creer un compte, se connecter avec JWT, puis ajouter, afficher, modifier et supprimer des livres.

## Technologies utilisees

- Java 21
- Spring Boot
- Spring Web
- Spring Data JPA
- Spring Security
- Validation Jakarta
- JWT avec `jjwt`
- PostgreSQL
- HTML, CSS et JavaScript simple pour le front-end
- Maven

## Lancement du projet

### 1. Configurer la base de donnees

Le projet utilise PostgreSQL.
Verifiez et adaptez si besoin les valeurs dans `src/main/resources/application.properties` :

- `spring.datasource.url`
- `spring.datasource.username`
- `spring.datasource.password`
- `jwt.secret`

Exemple actuel :

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/bibliotheque_db
spring.datasource.username=postgres
spring.datasource.password=...
spring.jpa.hibernate.ddl-auto=update
jwt.secret=...
jwt.expiration-ms=86400000
```

### 2. Lancer l application

Depuis la racine du projet :

```bash
./mvnw spring-boot:run
```

Sous Windows PowerShell :

```powershell
.\mvnw.cmd spring-boot:run
```

### 3. Ouvrir l interface

Une fois l application demarree :

- Front-end : `http://localhost:8080/`
- API livres : `http://localhost:8080/api/livres`
- API auth : `http://localhost:8080/api/auth`

## Fonctionnalites principales

- `register` : creation d un utilisateur avec mot de passe hashé
- `login` : connexion et generation d un JWT valide
- `gestion des livres` : ajout, affichage, modification et suppression
- `logout` : suppression du JWT cote navigateur et retour a l ecran de connexion

## Fonctionnement general

- L utilisateur arrive d abord sur l interface d authentification.
- Apres un `login` reussi, le JWT est stocke dans le navigateur via `localStorage`.
- Le token est ensuite envoye automatiquement sur les appels vers `/api/livres`.
- Les routes `/api/livres` sont protegees et necessitent un JWT valide.

## Endpoints principaux

### Authentification

- `POST /api/auth/register`
- `POST /api/auth/login`

### Livres

- `GET /api/livres`
- `GET /api/livres/{id}`
- `POST /api/livres`
- `PUT /api/livres/{id}`
- `DELETE /api/livres/{id}`

## Exemples de requetes

### Register

```json
{
  "username": "etudiant1",
  "password": "password123"
}
```

### Login

```json
{
  "username": "etudiant1",
  "password": "password123"
}
```

### Reponse login

```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "tokenType": "Bearer",
  "username": "etudiant1"
}
```

## Structure du projet

- `controller` : endpoints REST
- `service` : logique metier simple
- `repository` : acces aux donnees
- `model` : entites JPA
- `config` : securite et JWT
- `static` : interface web

## Objectif pedagogique

Ce mini-projet a ete construit pour rester simple, clair et progressif.
Il montre comment relier un back-end Spring Boot securise par JWT avec une interface web legere, sans framework front-end.
