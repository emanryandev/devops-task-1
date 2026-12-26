# DevOps Task 1: GitHub Actions CI/CD Pipeline with Docker

CI/CD exercise from the Elevate Labs DevOps internship: a GitHub Actions workflow that builds a
Node.js application image and pushes it to Docker Hub on every push to `main`.

## Pipeline diagram

<p align="center"><img src="docs/diagrams/devops_task1_pipeline.png" alt="GitHub Actions pipeline" width="278"></p>

## Repository contents

| Path | Purpose |
|---|---|
| `app.js`, `package.json` | Small Node.js web application |
| `Dockerfile` | Container definition for the Node.js application |
| `.github/workflows/main.yml` | GitHub Actions workflow (build and push) |

## Workflow

Trigger: `push` to `main`.

1. Checkout the repository.
2. Setup the Node.js runtime.
3. Login to Docker Hub using repository secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`.
4. Build the Docker image from `Dockerfile`.
5. Push the image to Docker Hub.

## Notes

- The workflow expects `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` to be configured as GitHub
  Actions secrets.
- No credentials are stored in the repository.
