# Wat is een CI/CD pipeline?
CI/CD staat voot Continuous Integration en Continuous Deployment (of Delivery). Het is een reeks geautomatiseerde processen die het mogelijk maken om software continue te integreren en deployen. De pipeline zorgt ervoor dat wijzigingen in de code automatisch worden gebouwd , getest en gedeployed.

# Tutorial Opstellen van een CI/CD Pipeline

## Benodigdheden
* Een account op Docker Hub
* Een GitHub repository

## 1. Zet je Docker Hub aanmeldgegevens in GitHub Secrets
   * In je GitHub repo; Ga naar "Settings" en open "Secrets and Variables" > "Actions"
   * Duw op "New repository secret"
   * Voeg de volgende secrets toe: * DOCKER_USERNAME : Je gebruikersnaam op Docker Hub
                                   * DOCKER_PASSWORD : Je wachtwoord op Docker Hub

![GitHubSettings](https://github.com/TizianLange/IT-Landscape/assets/161643724/7d164f36-8037-46f5-9660-f11fa8a1fd10)
![GitHubSecretsActions](https://github.com/TizianLange/IT-Landscape/assets/161643724/0a054353-879e-45c9-93a8-4125e057bda5)

## 2. Maak een "GitHub Actions Workflow"
   1. In je GitHub repository, maak je een folder aan genaamd ".github/workflows"
   2. In deze folder maak je een bestand aan genaamd "docker-image.yml"

![GitHubActions](https://github.com/TizianLange/IT-Landscape/assets/161643724/462255db-c66a-4958-ba3c-5d4d56b9c0ac)

## 3. Voeg volgende inhoud toe aan dit bestand: 
```yaml

name: Build and Push Docker Image

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v1

    - name: Login to DockerHub
      uses: docker/login-action@v2
      with:
        username: ${{ secrets.DOCKER_USERNAME }}
        password: ${{ secrets.DOCKER_PASSWORD }}

    - name: Build and Push Docker Image
      uses: docker/build-push-action@v2
      with:
        context: .
        push: true
        tags: ${{ secrets.DOCKER_USERNAME }}/my-app:latest
```

## 4. Maak een Dockerfile aan in je root folder (op dezelfde hoogte als bv. package.json)

![GitHubDockerFile](https://github.com/TizianLange/IT-Landscape/assets/161643724/100b45ed-9b5d-46b9-80b6-ff845340fd06)

## 5. Commit en Push het ".github/workflows/docker-image.yml" bestand via de VSCode Source Control of met volgende commando's:
   * `git add .github/workflows/docker-image.yml`
   * `git commit -m`
   * `git push origin main`

## 6. Nu kan je onder "Actions" in je repository de workflow in actie zien

![GitHubWorkflowInAction](https://github.com/TizianLange/IT-Landscape/assets/161643724/b8bec01a-7a95-45e2-99ec-18ba8dca8971)

