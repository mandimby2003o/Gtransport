# Gtransport : Plateforme de gestion de transport

Application web pour gérer les véhicules, les chauffeurs, les trajets et les réservations.

## Technologies
Django 5.1, SQLite, Bootstrap

## Fonctionnalités
- Gestion des véhicules
- Gestion des chauffeurs
- Gestion des trajets
- Gestion des réservations

## Installation

    python -m venv venv
    source venv/Scripts/activate   # Windows (Git Bash)
    pip install -r requirements.txt
    python manage.py migrate
    python manage.py createsuperuser
    python manage.py runserver

L'application est disponible sur http://127.0.0.1:8000
(administration sur /admin).

## Auteur
Mandimby
