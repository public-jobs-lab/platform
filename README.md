# Platform

Ce dépôt est le point d'entrée de la plateforme **Public Jobs Lab**.

Il est responsable de l'orchestration de l'infrastructure et de l'assemblage des différents microservices qui composent le projet.

> Projet pédagogique indépendant, sans affiliation avec l'administration française.

## Responsabilités

Ce dépôt contient uniquement les éléments communs à l'ensemble de la plateforme :

- Infrastructure Docker
- Docker Compose
- Configuration de l'API Gateway
- Documentation globale
- Orchestration des microservices
- Monitoring et observabilité (à terme)

Aucune logique métier n'est implémentée dans ce dépôt.

## Technologies

- Docker
- Docker Compose
- API Gateway
- Kafka
- PostgreSQL
- Redis
- Mailpit
- Observabilité (à terme)

## Architecture

Chaque composant de la plateforme est développé dans un dépôt Git indépendant.

Les microservices communiquent :

- en **gRPC** pour les échanges synchrones ;
- via **Kafka** pour les échanges asynchrones ;
- en **REST** uniquement lorsque cela est pertinent (par exemple pour l'upload de documents).

## Dépôts de la plateforme

- `identity-service`
- `notification-service`
- `job-offer-service`
- `application-service`
- `document-service`
- `frontend`

## État du projet

Phase de conception et de mise en place de l'architecture de la plateforme.