# Spring Boot API Challenge

A little challenge to test myself.

## Objectif
Construire une API Spring Boot de gestion de bibliothèque en mode défi, avec validation progressive de tout le backend.

## Ce que tu dois réaliser
- Controllers REST
- Services métier
- DTOs request/response
- Repositories Spring Data JPA
- Gestion des exceptions
- Validation des entrées
- Tests unitaires et d'intégration

## Fonctionnalités attendues
### Livres
- créer un livre
- modifier un livre
- supprimer un livre
- consulter un livre par id
- lister les livres
- rechercher par titre, auteur ou catégorie

### Utilisateurs
- créer un utilisateur
- modifier un utilisateur
- consulter un utilisateur
- lister les utilisateurs

### Emprunts
- emprunter un livre
- rendre un livre
- empêcher l'emprunt si le livre est déjà emprunté
- limiter un utilisateur à 3 emprunts actifs
- lister les emprunts en cours
- lister l'historique des emprunts par utilisateur

### Catégories
- créer, modifier, supprimer une catégorie
- associer un livre à une catégorie
- lister les livres par catégorie

## Contraintes métier
- le titre d'un livre doit être unique
- l'email d'un utilisateur doit être unique
- le nom d'une catégorie doit être unique
- un livre ne peut être emprunté que s'il est disponible
- un utilisateur ne peut pas avoir plus de 3 emprunts actifs
- un livre rendu repasse en statut `AVAILABLE`

## Structure conseillée
- `controller`
- `service`
- `repository`
- `dto`
- `mapper`
- `entity`
- `exception`

## Étapes de réalisation
1. Initialiser le projet Spring Boot
2. Créer les entités JPA
3. Créer les DTOs
4. Créer les repositories
5. Implémenter les services
6. Créer les controllers
7. Ajouter la gestion globale des exceptions
8. Ajouter les tests
9. Ajouter Swagger/OpenAPI

## Règle de validation
Tu ne passes à l'étape suivante que si :
- le projet compile
- les tests passent
- les endpoints répondent correctement
- les règles métier sont respectées

## Bonus
- pagination et tri
- validation avec `@Valid`
- JWT et rôles `ADMIN` / `USER`
- réservation de livre
- notifications de retard
- export CSV/PDF

