# Wordpress
Ik heb deze CMS gekozen omdat ik al eerder van wordpress gehoord had en niet van de anderen.
### WordPress is een tool waarmee je gemakkelijk websites kunt maken en beheren. Hier handleiding om WordPress te installeren en te gebruiken via Docker:

***


* ## Stap 1: Download en installeer Docker
Ga naar de Docker-website: [docker.com](docker.com) en download Docker.
Volg de instructies om Docker te installeren.

* ## Stap 2: Maak een map voor je WordPress-site
Maak een nieuwe map op je computer waar je je WordPress-bestand wilt opslaan.

![CVfolder](https://github.com/KeanutLS/project/assets/114578445/0fa72dba-8999-4764-9167-37bee3d6ef13)

* ## Stap 3: Maak een bestand genaamd docker-compose.yml
Open je teksteditor (in dit geval Visual Studio Code).
Kopieer en plak de volgende code in het bestand:

```yaml
version: '3.3'

services:
  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    volumes:
      - wordpress_files:/var/www/html
    ports:
      - "80:80"
    restart: always
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: my_wordpress_db_password
      WORDPRESS_DB_NAME: wordpress

  db:
    image: mysql:5.7
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: my_db_root_password
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: my_wordpress_db_password
volumes:
  wordpress_files:
  db_data:
```


Vergeet zeker je wachtwoord en gebruikersnaam niet te veranderen!

***

* ## Stap 4: Start WordPress
Open een terminal of opdrachtprompt.
Navigeer naar de map waarin je docker-compose.yml bestand staat.

Voer het volgende commando uit:

`docker-compose up -d
`
* ## Stap 5: Ga naar je WordPress-site
Open een webbrowser en ga naar http://localhost:8000.
Volg de instructies op het scherm om WordPress in te stellen. Gebruik de databasegegevens die je hebt ingesteld in het docker-compose.yml bestand.



* ## Stap 6: begin met het maken van je site. 
Ga eerst naar deze link: [http://localhost:8000/wp-admin](http://localhost:8000/wp-admin) en log in met je gegevens.

om aan je site te beginnen klik je op de naam van je site als je op het dashboard bent gekomen

![WordPress Site](https://github.com/KeanutLS/project/assets/114578445/429881ef-5e10-4d25-aa0b-79890e49d7e6)

Dit kan via al voorafgemaakt blokken of je kan je eigen HTML en css schrijven. Dit heb ik gedaan omdat ik het zo altijd al heb gedaan.

Dit is het einde van de tutorial over hoe je je eigen site kan maken via WordPress.

Hier is nog even mijn eigen gemaakte CV
![CV wordpress](https://github.com/KeanutLS/project/assets/114578445/42ac87cd-2afd-4d21-aaf7-49619552d0d5)
