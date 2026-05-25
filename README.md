# tasks-frontend

This repository is the frontend application for a simple task manager, built to work with the companion `tasks-backend` service.

## What it does

- Renders the task list in a browser
- Provides a form for adding new tasks
- Calls the backend over HTTP using `RestTemplate`
- Supports deleting tasks from the UI

## Main pieces

- `TasksController`: bridges the UI and backend API
- `templates/index.html`: task list page
- `templates/add.html`: form for creating tasks

## Why I built it

This project appears to be part of a small full-stack learning exercise for Spring Boot, server-side rendering, and service-to-service communication.

## Tech

- Java
- Spring Boot
- Thymeleaf
- Bootstrap
