# Gold Movies — Client

> React front end for a movie catalog: browse movies in a carousel, watch trailers and read or write reviews, served by a Java Spring Boot and MongoDB API.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![React Bootstrap](https://img.shields.io/badge/React%20Bootstrap-2-7952B3?logo=bootstrap&logoColor=white)
![MUI](https://img.shields.io/badge/MUI-5-007FFF?logo=mui&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-1-5A29E4?logo=axios&logoColor=white)

<p align="center">
  <img src="./public/image/capa.png" width="90%" alt="Home page with the movie carousel">
</p>

---

## Features

- **Movie carousel** with backdrop, poster and title for every movie returned by the API.
- **Trailers** played in the page from YouTube with React Player.
- **Reviews** per movie: list the existing ones and post a new review.
- **Client-side routing** with React Router (home, trailer and reviews pages).

The *Login*, *Register* and *Watch List* items in the header are placeholders and are not implemented.

## Tech Stack

| Area | Technologies |
|---|---|
| UI | React 18, React Bootstrap, Bootstrap 5, MUI, Font Awesome |
| Components | react-material-ui-carousel, React Player |
| Routing and HTTP | React Router 6, Axios |
| Build | Create React App (react-scripts) |
| Back end | Java 17, Spring Boot, Spring Data MongoDB (separate repository) |

## API

The client expects the API at `http://localhost:8080` (set in `src/api/axiosConfig.js`).

| Method | Endpoint | Used for |
|---|---|---|
| `GET` | `/api/v1/movies` | Carousel on the home page |
| `GET` | `/api/v1/movies/{imdbId}` | Movie details and its reviews |
| `POST` | `/api/v1/reviews` | New review, body `{ "reviewBody": "...", "imdbId": "..." }` |

## Running Locally

Requirements: Node.js 18 or newer and the API running on port 8080.

```bash
npm install
npm start          # http://localhost:3000
npm run build      # production build in build/
```

## Project Structure

```text
src/
├── api/axiosConfig.js      # Axios instance and API base URL
├── App.jsx                 # Routes and data loading
├── home/Home.jsx
└── components/
    ├── header/             # Navigation bar
    ├── hero/               # Movie carousel
    ├── trailer/            # YouTube trailer player
    ├── reviews/            # Review list
    └── reviewForm/         # Review form
```

## Acknowledgements

Built while following the freeCodeCamp course *Full Stack Development with Java Spring Boot, React, and MongoDB*.
