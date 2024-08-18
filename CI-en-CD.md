# CI/CD: Automatisering voor Betrouwbare en Veilige Software
### CI/CD (Continuous Integration/Continuous Delivery of Continuous Deployment) is een softwareontwikkelingsproces dat softwareteams helpt met geautomatiseerd bouwen, testen en uitrollen van applicaties. Het overbrugt de kloof tussen development en operations (DevOps).

# Wat is CI/CD?
### CI/CD combineert Continuous Integration (CI) en Continuous Delivery/Deployment (CD). CI automatiseert het bouwen, testen en integreren van software in een gedeelde repository. CD automatiseert de tests en releases van code naar productie.

# Een CI/CD Pipeline opzetten voor github
### Zorg eerst dat je volgende dingen geïnstalleerd hebt:
* [Docker Desktop](https://docs.docker.com/get-docker/).
* [Git Client](https://git-scm.com/downloads).
* Een IDE zoals [Visual Studio Code](https://code.visualstudio.com/).

# Stap 1: Clone de repository:
### Ga naar je terminal (in dit geval PowerShell) en voer het volgende commando uit:
`git clone https://github.com/docker/getting-started-app.git
`
# Stap 2: Maak een nieuwe Dockerfile:
### Navigeer naar de getting-started-app directory:
### Maak een nieuwe DockerFile (dit kan ook via de File Explorer) 
`New-Item -Path . -Name "Dockerfile" -ItemType "file"
`
### Open de Dockerfile in je text editor en voeg de volgende inhoud toe:
```yaml
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000
```
# Stap 3: build de Docker Container:
`docker build -t getting-started .
`
# Stap 4: Run de Docker Container:
### Run de container met het docker run commando:
`docker run -dp 127.0.0.1:3000:3000 getting-started
`
# Stap 5: Kijk na of de app draait:
### Ga naar [Localhost:3000](http://localhost:3000/) en probeer items toe te voegen, als dit werkt heb je tot nu toe alles goed gedaan.
# Stap 6: Kijk na of de container draait:
### Gebruik dit commando:
`docker ps
`
### je zou dit moeten zien staan dan.
![image](https://github.com/KeanutLS/project/assets/114578445/df887014-a693-45fc-b8f1-2d25fa74b70a)

# Stap 7: Publiceren van Docker-images naar Docker Hub en GitHub Packages

## Publiceren naar github packages:
### Maak een workflow bestand .github/workflows/docker-publish.yml

kopieer de code van de [file](https://github.com/KeanutLS/project/blob/main/.github/workflows/docker-publish.yml) en plak deze in het bestand, vergeet zeker niet te specificeren waar de dockerfile zich bevind, anders zouden er errors kunnen komen. (dit kun je in de vorige file vinden onder de "context" en "file")  als je nu iets zou pushen in je repository en je kijkt naar de action tab van je github repository dan zou je je workflow vinden

![image](https://github.com/user-attachments/assets/3b0bdbd1-5039-4b4e-809f-a1f044dab901)

