# Wordpress
Ik heb deze CMS gekozen omdat ik al eerder van wordpress gehoord had en niet van de anderen.
### WordPress is een tool waarmee je gemakkelijk websites kunt maken en beheren. Hier handleiding om WordPress te installeren en te gebruiken via Docker:


* Stap 1: Download en installeer Docker
Ga naar de Docker-website: [docker.com](docker.com) en download Docker.
Volg de instructies om Docker te installeren.

* Stap 2: Maak een map voor je WordPress-site
Maak een nieuwe map op je computer waar je je WordPress-bestand wilt opslaan.

* Stap 3: Maak een bestand genaamd docker-compose.yml
Open je tekseditor (in dit geval Visual Studio Code).
Kopieer en plak de volgende code in het bestand:

version: '3.3'

### version: '3.3'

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

Vergeet zeker je wachtwoord en gebruikersnaam niet te veranderen!



