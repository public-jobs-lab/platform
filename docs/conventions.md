# Conventions du projet

## Un dépôt = un composant

Chaque dépôt représente un composant indépendant de la plateforme.

Un microservice possède :

- son propre dépôt Git
- son propre README
- son propre Dockerfile
- son propre `.env.example`
- sa propre documentation
- sa propre base de données
- ses propres tests

---

## Communication

Les communications entre microservices utilisent :

- **gRPC** pour les échanges synchrones
- **Kafka** pour les échanges asynchrones

Le protocole **REST** est réservé aux cas où il est le plus adapté, comme l'upload de fichiers.

---

## Base de données

Chaque microservice possède sa propre base de données.

Il est interdit d'accéder directement à la base de données d'un autre microservice.

Toutes les communications entre microservices doivent passer par :

- gRPC
- Kafka

---

## Documentation

Chaque microservice est responsable de sa propre documentation.

La documentation doit toujours être maintenue au plus près du code qu'elle décrit.

Le dépôt `platform` documente uniquement les conventions et l'architecture globale de la plateforme.

---

## Variables d'environnement

Chaque microservice possède son propre fichier `.env.example`.

Le dépôt `platform` ne contient aucune variable d'environnement spécifique à un microservice.

---

## Déploiement

Chaque microservice doit pouvoir être :

- compilé indépendamment
- testé indépendamment
- déployé indépendamment
- versionné indépendamment

---

## Responsabilité

Chaque microservice est responsable de son propre domaine métier.

Aucun microservice ne doit contenir de logique métier appartenant à un autre domaine.