# Dockerized Cookiecutter Django App

A production-oriented Django project generated with Cookiecutter Django and intentionally shaped as a learning vehicle for modern backend engineering. It is designed to help build practical skill in Dockerized development, AWS-oriented deployment thinking, asynchronous Django, background jobs, email workflows, and monitoring, while still remaining small enough to understand end to end. 

## Why this project exists

This project was created to learn how a modern Django application is scaffolded, configured, containerized, and prepared for real deployment. The goal is not just to build features, but to understand the surrounding production concerns that make a backend application feel complete: infrastructure, observability, background processing, email delivery, CI, and environment management. 

The stack choices deliberately favor hands-on learning over the smallest possible setup. AWS was selected as the target cloud provider, GitHub Actions for CI/CD, Sentry for monitoring, Celery for background work, Mailpit for local email testing, Postmark for transactional email, and Django Ninja plus async support to move toward a future FastAPI-style workflow while staying inside Django. 

## Goals

- Learn Cookiecutter Django as a production-oriented project template. 
- Learn Docker-based local development and deployment structure. 
- Learn AWS-aligned application design, even if the first deployment evolves incrementally. 
- Learn monitoring and error reporting with Sentry. 
- Learn background task architecture with Celery for future AI, RAG, and long-running workflows. 
- Learn modern Django API development with Django Ninja and async support. 
- Keep the project public, readable, and useful as a portfolio piece.

## Selected project options

| Option | Choice | Reason |
|---|---|---|
| Cloud provider | AWS | Aligns the project with the target deployment learning path.  |
| Mail service | Postmark | Good developer experience for transactional email without adding AWS SES setup overhead early.  |
| REST API | Django Ninja | A modern API style that feels closer to FastAPI while remaining in Django.  |
| Async support | Yes | Fits the goal of learning modern ASGI-oriented Django patterns.  |
| Frontend pipeline | Django Compressor | Keeps the frontend setup lighter than a full bundler while still supporting asset compression.  |
| Celery | Yes | Useful for email tasks, scheduled jobs, and future AI or RAG pipelines.  |
| Mailpit | Yes | Safe local email testing with a browser inbox during development.  |
| Sentry | Yes | Adds observability and production-style error monitoring from the start.  |
| WhiteNoise | No | Static files are intended to be handled explicitly at the deployment layer rather than by Django itself.  |
| Heroku | No | The project is aimed at Docker plus AWS, not Heroku-style PaaS deployment.  |
| CI/CD | GitHub Actions | A practical default for public repositories and portfolio-friendly automation.  |
| Keep local envs in VCS | Yes | Chosen for reproducibility in a public learning project, with the expectation that only safe local values are committed.  |

## Architecture themes

This project is meant to teach more than basic Django views and models. The main architectural ideas are:

- **App container + database + supporting services**: use Docker to make the application reproducible across environments. 
- **ASGI-first mindset**: run Django in a modern async-capable setup and use Django Ninja for API endpoints. 
- **Background workers**: offload slow tasks such as email sending, indexing, ingestion, or AI-related jobs to Celery workers instead of blocking requests. 
- **Email as part of the system**: test locally with Mailpit, then deliver real transactional email with Postmark. 
- **Monitoring from the beginning**: use Sentry to capture exceptions and performance issues in a production-like way. 
- **CI as a normal part of development**: keep the project ready for automated checks and future delivery workflows through GitHub Actions. 

## Learning focus

This repository is not only about Django features. It is also a structured practice project for the skills that sit around a real web application:

- packaging and dependency management,
- local and production configuration,
- Docker workflows,
- background jobs,
- observability,
- safe email workflows,
- cloud deployment thinking,
- API design choices.

The long-term direction includes AI engineering use cases, especially workloads where web requests should trigger asynchronous jobs such as document ingestion, chunking, embedding generation, indexing, notifications, and other RAG-related processing. That is one reason Celery, async support, and monitoring were included early. 

## Development notes

Because this repository is public, committed local environment files should contain only safe development values. Production secrets such as real API keys, production DSNs, cloud credentials, and database passwords should never be stored in version control and must be injected through deployment environments or secret managers instead. 

This project intentionally optimizes for clarity over novelty. The aim is to show strong fundamentals, sensible production choices, and a realistic path from local development to deployable infrastructure. That makes it both a learning project and a public demonstration of engineering judgment.

---

> The followin section is generated by Cookiecutter-Django

---

# GENERATED BY COOKIECUTTER-DJANGO

This is a simple project using cookiecutter django both learn it and docker

[![Built with Cookiecutter Django](https://img.shields.io/badge/built%20with-Cookiecutter%20Django-ff69b4.svg?logo=cookiecutter)](https://github.com/cookiecutter/cookiecutter-django/)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)

License: MIT

## Settings

Moved to [settings](https://cookiecutter-django.readthedocs.io/en/latest/1-getting-started/settings.html).

## Basic Commands

### Setting Up Your Users

- To create a **normal user account**, just go to Sign Up and fill out the form. Once you submit it, you'll see a "Verify Your E-mail Address" page. Go to your console to see a simulated email verification message. Copy the link into your browser. Now the user's email should be verified and ready to go.

- To create a **superuser account**, use this command:

      uv run python manage.py createsuperuser

For convenience, you can keep your normal user logged in on Chrome and your superuser logged in on Firefox (or similar), so that you can see how the site behaves for both kinds of users.

### Type checks

Running type checks with mypy:

    uv run mypy dockerized_cookiecutter_django_app

### Test coverage

To run the tests, check your test coverage, and generate an HTML coverage report:

    uv run coverage run -m pytest
    uv run coverage html
    uv run open htmlcov/index.html

#### Running tests with pytest

    uv run pytest

### Live reloading and Sass CSS compilation

Moved to [Live reloading and SASS compilation](https://cookiecutter-django.readthedocs.io/en/latest/2-local-development/developing-locally.html#using-webpack-or-gulp).

### Celery

This app comes with Celery.

To run a celery worker:

```bash
cd dockerized_cookiecutter_django_app
uv run celery -A config.celery_app worker -l info
```

Please note: For Celery's import magic to work, it is important _where_ the celery commands are run. If you are in the same folder with _manage.py_, you should be right.

To run [periodic tasks](https://docs.celeryq.dev/en/stable/userguide/periodic-tasks.html), you'll need to start the celery beat scheduler service. You can start it as a standalone process:

```bash
cd dockerized_cookiecutter_django_app
uv run celery -A config.celery_app beat
```

or you can embed the beat service inside a worker with the `-B` option (not recommended for production use):

```bash
cd dockerized_cookiecutter_django_app
uv run celery -A config.celery_app worker -B -l info
```

### Email Server

In development, it is often nice to be able to see emails that are being sent from your application. For that reason local SMTP server [Mailpit](https://github.com/axllent/mailpit) with a web interface is available as docker container.

Container mailpit will start automatically when you will run all docker containers.
Please check [cookiecutter-django Docker documentation](https://cookiecutter-django.readthedocs.io/en/latest/2-local-development/developing-locally-docker.html) for more details how to start all containers.

With Mailpit running, to view messages that are sent by your application, open your browser and go to `http://127.0.0.1:8025`

### Sentry

Sentry is an error logging aggregator service. You can sign up for a free account at <https://sentry.io/signup/?code=cookiecutter> or download and host it yourself.
The system is set up with reasonable defaults, including 404 logging and integration with the WSGI application.

You must set the DSN url in production.

## Deployment

The following details how to deploy this application.

### Docker

See detailed [cookiecutter-django Docker documentation](https://cookiecutter-django.readthedocs.io/en/latest/3-deployment/deployment-with-docker.html).
