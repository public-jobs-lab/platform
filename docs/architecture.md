# Architecture de la plateforme

## Objectif

Le dépôt `platform` est responsable de l'orchestration de l'ensemble de la plateforme **Public Jobs Lab**.

Il centralise l'infrastructure commune ainsi que la configuration nécessaire au fonctionnement des différents microservices.

Ce dépôt ne contient aucune logique métier.

---

# Architecture globale

La plateforme est composée de plusieurs microservices indépendants.

Chaque microservice possède :

- son propre dépôt Git
- sa propre base de données
- son propre Dockerfile
- sa propre configuration
- sa propre documentation
- son propre cycle de vie

Les microservices communiquent entre eux uniquement via :

- **gRPC** pour les échanges synchrones
- **Kafka** pour les échanges asynchrones
- **REST** uniquement lorsque cela est pertinent (par exemple pour l'upload de documents)

---

# Réseaux Docker

## frontend

Le réseau `frontend` contient uniquement les composants accessibles depuis l'extérieur.

Services autorisés :

- API Gateway
- Frontend Angular (à terme)

---

## backend

Le réseau `backend` est privé.

Il contient les composants internes de la plateforme :

- microservices métier
- Kafka
- PostgreSQL
- Redis (à terme)
- Mailpit
- autres composants d'infrastructure

Aucun microservice métier ne doit être directement accessible depuis Internet.

L'API Gateway est le seul point d'entrée de la plateforme.

---

# Responsabilités du dépôt

Le dépôt `platform` contient uniquement les éléments communs à l'ensemble de la plateforme.

Il est responsable de :

- Docker Compose
- Infrastructure Docker
- Configuration de la Gateway
- Documentation globale de la plateforme
- Orchestration des microservices

Il n'est jamais responsable de :

- la logique métier
- les entités métier
- les services applicatifs
- les bases de données des microservices
- les contrats gRPC
- les événements Kafka
- les variables d'environnement propres aux microservices
- la documentation spécifique à un microservice