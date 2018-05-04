## Server starten

Na de API server en database setup kunnen we door middel van de volgende _npm_-commando's de server starten:
``` bash
# development server op poort 3000 (voor bijv. lokaal gebruik)
$ npm run dev

# productie server op poort 80
$ npm run prod
```

## Server gebruik

Standaard draait de server op poort 3000, indien je de development server hebt gestart, of poort 80, wanneer je de productie server hebt gestart.

De API explorer (Swagger) is te vinden via de URL _localhost:3000/explorer_ (of _localhost/explorer_ als de server in productie draait).
In de API explorer zijn alle API _endpoints_ te vinden.