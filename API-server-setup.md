## Vereisten

- Node, versie 4 of hoger
- een MySQL/MariaDB database (met eventueel PHPMyAdmin)

## Installatie

Eerst moeten we het project clonen en de dependencies installeren:
``` bash
# project clonen
$ git clone https://github.com/saxionroosters/api

# directory veranderen
$ cd api

# dependencies installeren
$ npm install
```

Hierna maken we een tekstbestand met de naam ```.env``` aan in de root van het project, met de volgende environment variabelen (pas deze aan naar de waarden van je eigen server):

```
DB_PORT=3306
DB_HOST=localhost
DB_NAME=database
DB_USER=root
DB_PASSWORD=password
```

Tot slot kunnen we hierna de server draaien door middel van de volgende _npm_-commando's:
``` bash
# development server op poort 3000 (voor bijv. lokaal gebruik)
$ npm run dev

# productie server op poort 80
$ npm run prod
```