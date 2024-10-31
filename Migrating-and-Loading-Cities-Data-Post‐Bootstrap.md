# Migrating and Loading Cities Data Post-Bootstrap

## Introduction

This guide provides instructions on how to migrate and load the cities data into the Oregon Invasive Species Hotline application after it has already been bootstrapped.

## Prerequisites

- The application is already bootstrapped and running.
- Docker and Docker Compose are installed.

## Create and apply the necessary migrations for the cities data.

```sh
docker compose exec app bash
/opt/venv/bin/python manage.py makemigrations cities
/opt/venv/bin/python manage.py migrate
/opt/venv/bin/python manage.py loaddata cities
```