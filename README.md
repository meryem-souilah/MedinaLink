# MedinaLink

Plateforme citoyenne de signalement urbain pour les villes marocaines. Les citoyens signalent un problème (voirie, éclairage, déchets…) avec photo et position GPS ; le signalement est automatiquement assigné à l'agent municipal compétent selon la ville et la catégorie, puis suivi jusqu'à sa résolution.

![CI](https://github.com/meryem-souilah/MedinaLink/actions/workflows/ci.yml/badge.svg)

## Fonctionnalités

- **Trois rôles** : citoyen, agent municipal, administrateur
- **Signalement géolocalisé** : carte Leaflet, photo, catégorie, adresse
- **Assignation automatique** des signalements aux agents (ville par bounding-box GPS + catégorie)
- **Suivi du statut** : historique, commentaires, photo de résolution, rejet motivé, réassignation
- **Votes citoyens** et priorités publiques
- **Notifications en temps réel** (WebSocket + Redis Pub/Sub)
- **Service IA** multi-agents (Groq / Llama 3.3) : classification automatique, analyse d'un signalement, chatbot
- Tableau de bord agent et admin (statistiques, gestion des utilisateurs)
- Mode clair / sombre, responsive mobile

## Architecture

```mermaid
flowchart LR
    U[Navigateur] --> F[Frontend<br/>React 19 + Vite]
    F -->|REST + JWT| B[Backend<br/>Jakarta EE 10 / WildFly]
    F <-->|WebSocket| B
    B --> P[(PostgreSQL + PostGIS)]
    B <--> R[(Redis<br/>cache + Pub/Sub)]
    B -->|HTTP| A[Service IA<br/>FastAPI + Groq]
```

| Couche | Technologies |
|---|---|
| Frontend | React 19, Vite, React Router, Leaflet, Three.js, GSAP, Axios |
| Backend | Java 21, Jakarta EE 10 (JAX-RS, JPA), WildFly, JWT |
| Données | PostgreSQL 16 + PostGIS, Redis 7 |
| IA | Python, FastAPI, Groq (llama-3.3-70b-versatile) |
| DevOps | Docker, Docker Compose, GitHub Actions (CI/CD), Vercel, Railway |

## Lancer le projet en local

Prérequis : Docker et Docker Compose.

```bash
git clone https://github.com/meryem-souilah/MedinaLink.git
cd MedinaLink
cp .env.example .env      # puis renseigner GROQ_API_KEY et les secrets
docker compose up --build
```

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| API backend | http://localhost:8080/medinalink/api/v1 |
| Service IA | http://localhost:5001/health |

## Structure

```
medinalink-frontend/   Application React (pages : Landing, Map, Reports, Dashboard, Admin…)
medinalink_backend/    API REST Jakarta EE (resource / service / repository / entity)
medinalink-ai/         Microservice IA FastAPI (/classify, /analyze, /chat)
.github/workflows/     CI (build backend, frontend, IA) et déploiement continu
docker-compose.yml     Stack complète : Postgres, Redis, backend, IA, frontend
```

## Principaux endpoints

| Méthode | Route | Rôle |
|---|---|---|
| POST | `/auth/register`, `/auth/login` | Inscription / connexion (JWT) |
| GET/POST | `/reports` | Lister / créer des signalements |
| GET | `/reports/nearby` | Signalements à proximité |
| PUT | `/reports/{id}/status` | Changer le statut (agent) |
| POST | `/reports/{id}/upvote` | Voter pour un signalement |
| POST | `/ai/chat`, `/ai/analyze/{reportId}` | Assistant IA |

## Auteure

**Meryem Souilah** — élève ingénieure à l'EHTP · [LinkedIn](https://www.linkedin.com/in/souilah-meryem) · [Portfolio](https://meryem-souilah.github.io/My-Portfolio/)
