---
subtitle:   Poll application
author:     Victor TRENCIC
version:    0.2.0
---


# Popeye : déploiement avec Docker Compose

## Prérequis
- Docker et Docker Compose installés

## 1. Configurer les secrets
Aucun mot de passe n'est stocké dans le dépôt : ils sont lus depuis un fichier `.env`, ignoré par Git (voir `.gitignore`).

    cp .env.example .env

Puis ouvrir `.env` et remplacer `change_me` par un mot de passe de votre choix.
Docker Compose lit `.env` automatiquement et transmet les valeurs aux services `db`, `worker` et `result`.

## 2. Construire et lancer

    docker compose build --no-cache
    docker compose up -d

## 3. Utiliser l'application
- Voter : http://localhost:5000
- Résultats : http://localhost:5001

## 4. Arrêter

    docker compose down

Pour tout supprimer, y compris les votes enregistrés : `docker compose down -v`

---

A small web poll application: users vote on one page and watch the results update live on another. It is made of three services, backed by Redis and PostgreSQL.

## Architecture

```
poll --(RPUSH votes)--> Redis --(BLPOP votes)--> worker --(UPSERT)--> PostgreSQL <--(SELECT)-- result
```

Each service is described in its own README: [poll](poll/README.md), [worker](worker/README.md), [result](result/README.md).

`schema.sql`, at the root of this directory, must be applied to the PostgreSQL database before the worker or the result service can do anything useful: it creates the `votes` table they both depend on.

## Environment variables

### poll

| Env var | Required | Default |
|---|---|---|
| `REDIS_HOST` | yes | - |
| `REDIS_PASSWORD` | no | none (no auth) |
| `OPTION_A` | no | `Ansible` |
| `OPTION_B` | no | `Chef` |
| `OPTION_C` | no | `Puppet` |
| `OPTION_D` | no | `SaltStack` |

### worker

| Env var | Required | Default |
|---|---|---|
| `REDIS_HOST` | yes | - |
| `REDIS_PASSWORD` | no | none (no auth) |
| `POSTGRES_HOST` | yes | - |
| `POSTGRES_PORT` | yes | - |
| `POSTGRES_DB` | yes | - |
| `POSTGRES_USER` | yes | - |
| `POSTGRES_PASSWORD` | yes | - |

### result

| Env var | Required | Default |
|---|---|---|
| `POSTGRES_HOST` | yes | - |
| `POSTGRES_PORT` | yes | - |
| `POSTGRES_DB` | yes | - |
| `POSTGRES_USER` | yes | - |
| `POSTGRES_PASSWORD` | yes | - |

## Backing services

This application expects:

- **Redis 8.x**, listening on port 6379. It may be protected with a password (`requirepass`); if so, set `REDIS_PASSWORD` above.
- **PostgreSQL 18**, with `schema.sql` applied to the target database beforehand.
