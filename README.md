# Gitea CI/CD with Docker

A simple DevOps project that demonstrates how to use **Gitea Actions** to automatically build and test a Docker image whenever a new change is pushed to the repository.

## Overview

In this project, a simple static HTML website is containerized using **Docker** and **Nginx**.

Whenever a new commit is pushed to the repository, Gitea Actions runs the CI/CD pipeline and performs the following tasks:

1. Checkout the repository
2. Build the Docker image
3. Run the Docker container
4. Test the website using `curl`
5. Display a success message in the pipeline logs

This provides a basic example of an automated CI/CD workflow.

## Technologies

- Gitea
- Gitea Actions
- Docker
- Nginx
- HTML
- Linux

## Docker Image

The project uses the lightweight Nginx Alpine image:

```dockerfile
FROM nginx:alpine
