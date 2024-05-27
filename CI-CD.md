# Tutorial

## Benodigdheden
* Een account op Docker Hub
* Een GitHub repository

## 1. Zet je Docker Hub aanmeldgegevens in GitHub Secrets
   * In je GitHub repo; Ga naar "Settings" en open "Secrets and Variables" > "Actions"
   * Duw op "New repository secret"
   * Voeg de volgende secrets toe: * DOCKER_USERNAME : Je gebruikersnaam op Docker Hub
                                   * DOCKER_PASSWORD : Je wachtwoord op Docker Hub

## 2. Maak een "GitHub Actions Workflow"
   1. In je GitHub repository, maak je een folder aan genaamd ".github/workflows"
   2. In deze folder maak je een bestand aan genaamd "docker-image.yml"

## 3. Voeg volgende inhoud toe aan dit bestand en vervang "dockerhub-gebruikersnaam/repository-naam" met je gebruikersnaam en naam van je repository: 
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

## 5. Commit en Push het ".github/workflows/docker-image.yml" bestand via de VSCode Source Control of met volgende commando's:
   * `git add .github/workflows/docker-image.yml`
   * `git commit -m`
   * `git push origin main`

## 6. Nu kan je onder "Actions" in je repository de workflow in actie zien