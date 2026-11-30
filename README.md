# BTA — Business Trip Advisor

A web application for employees who travel on business: it shows accommodation, transport, weather and nearby places for a destination city, and lets colleagues leave ratings and tips for future trips. Built in 2019 by a six-person team as a Comtrade internship project.

![React](https://img.shields.io/badge/React-16-61DAFB?logo=react&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-5-CA4245?logo=reactrouter&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-database-4479A1?logo=mysql&logoColor=white)

![BTA screenshots](forReadme/combine_images.jpg)

![More BTA screenshots](forReadme/combine_images2.jpg)

## Features

- Login with a JSON Web Token (valid for 12 hours, kept in `localStorage`) and protected routes for the main app and the admin panel.
- Current-location view: browser geolocation, a HERE map, current weather and six nearby places.
- City view: pick a city to see its map, weather forecast, hotels, transport options and "City life" categories.
- Feedback with a 0–10 rating and comments for cities, hotels and transport.
- Admin panel for users, cities, accommodation, transport providers, transportation and feedback.
- Express REST API on top of MySQL with token-protected CRUD endpoints.

## Tech stack

| Area | Technologies |
| --- | --- |
| Front end | React 16 (ejected Create React App, webpack 3), React Router 5, Axios, Font Awesome, CSS Modules |
| Back end | Node.js, Express 4, `mysql`, `jsonwebtoken`, `cors`, `morgan` |
| External services | HERE Maps and Places, Apixu weather API, a RapidAPI scraping service for hotel previews |

## Getting started

Prerequisites: Node.js with npm, and a MySQL database with the BTA tables. No database schema or dump is included in the repository.

```bash
git clone https://github.com/Danilo3110/bta.git
cd bta
npm install
```

Start the API (listens on `http://localhost:3001`):

```bash
node backend/server.js
```

Start the front end:

```bash
npm start
```

> **Note:** the app was ejected from Create React App, but the generated `config/` and `scripts/` folders are listed in `.gitignore` and are not in the repository. `npm start`, `npm run build` and `npm test` will not run from a fresh clone until those folders are restored.

### Configuration

- Database connection settings: `backend/config/config.js`. They originally pointed to a free hosted MySQL service; use your own database instead.
- The front end calls the API at `http://localhost:3001` (`src/apis/btaApi.js`).
- The HERE, Apixu and RapidAPI integrations were set up with 2019-era keys directly in the source files. These services and keys may no longer work, so the maps, weather, nearby places and hotel previews may need new keys.

## Project structure

```text
backend/
  config/         MySQL connection settings
  routes/         REST endpoints (users, locations, accommodations, providers, transportations, feedback, login)
  server.js       Express server (port 3001)
  verifyToken.js  JWT middleware
forReadme/        Screenshots used in this README
public/           index.html (loads the HERE Maps scripts), manifest, favicon
src/
  apis/           API helpers (BTA backend, HERE geocoder, hotel scraper)
  components/
    Login/
    Main/         Nav, ChooseCity, CurrentLocation, City, Hotels, FeedbackContainer, AdminPanel
  utils/          Axios auth header helper
  ProtectedRoute.js
```

## Background

Built in 2019 by a team of six as a project in the Comtrade internship program (the upstream organization is [ComtradePraksa](https://github.com/ComtradePraksa/bta); *praksa* is Serbian for internship). This repository is Danilo Lukić's fork, kept as a record of early work and not actively maintained. The original Heroku demo is no longer online.

## Authors

- [Danilo Lukić](https://github.com/Danilo3110)
- [Darko Mingovski](https://github.com/darkomingovski)
- [Aleksandar Lekić](https://github.com/LAleksandar)
- [Bojan Ćuk](https://github.com/bojan30)
- [Martina Trajković](https://github.com/MartinaTrajkovic)
- [Irena Šestak](https://github.com/9999starlight)

## License

No license has been specified; all rights reserved by the authors.
