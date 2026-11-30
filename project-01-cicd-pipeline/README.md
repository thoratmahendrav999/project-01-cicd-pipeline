# End-to-End DevOps CI/CD Pipeline

A Java 17 / Spring Boot sample application with a GitHub Actions continuous-integration workflow.

## Technology
- Java 17 and Spring Boot
- Maven
- Git and GitHub
- GitHub Actions
- Docker

AWS ECR, EKS, Terraform, and monitoring are planned extensions; they are not configured in this starter version yet.

## Endpoints
- `GET /` — application welcome message
- `GET /health` — simple health response

## Build and test locally
```powershell
mvn clean verify
```

## Run locally
```powershell
mvn spring-boot:run
```
Open `http://localhost:8080/` and `http://localhost:8080/health`.

## Build Docker image
Run after a successful Maven build:
```powershell
docker build -t devops-cicd-pipeline:1.0.0 .
docker run --rm -p 8080:8080 devops-cicd-pipeline:1.0.0
```

## GitHub Actions
The workflow at `.github/workflows/ci.yml` runs on pushes and pull requests targeting `main`. It checks out the code, configures Java 17, and runs `mvn --batch-mode clean verify`.

## Push to your GitHub repository
Create an empty repository on GitHub (for example, `project-01-cicd-pipeline`), then run these commands from this project folder:
```powershell
git init
git branch -M main
git add .
git commit -m "Initial commit: Java CI pipeline"
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/project-01-cicd-pipeline.git
git push -u origin main
```
Replace `YOUR_GITHUB_USERNAME` with your GitHub username. Do not commit AWS access keys, passwords, or `.env` files.
