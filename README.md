<div align="center">

# MoviesApp

### A movie browsing app built with React, Redux Toolkit and the TMDB API

Browse popular movies, search by title and open a details page for any film. Movie data comes live from The Movie Database (TMDB).

[![React](https://img.shields.io/badge/React-18.2-149ECA?logo=react&logoColor=white)](https://react.dev)
[![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?logo=redux&logoColor=white)](https://redux-toolkit.js.org)
[![React Router](https://img.shields.io/badge/React_Router-CA4245?logo=reactrouter&logoColor=white)](https://reactrouter.com)
[![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)](https://vitejs.dev)
[![TMDB API](https://img.shields.io/badge/TMDB-API-01B4E4?logo=themoviedatabase&logoColor=white)](https://developer.themoviedb.org)
[![Live on Netlify](https://img.shields.io/badge/Live_on-Netlify-00C7B7?logo=netlify&logoColor=white)](https://654528cd053cee2be22af925--extraordinary-moonbeam-c50d99.netlify.app/)

**[Live demo](https://654528cd053cee2be22af925--extraordinary-moonbeam-c50d99.netlify.app/)** ·
**[Portfolio](https://new-portfolio-ashy-xi.vercel.app/)** ·
**[LinkedIn](https://www.linkedin.com/in/eslamraafat-dev/)** ·
**[Email](mailto:eslamraafat736@gmail.com)**

<br>

<img src="docs/screenshots/desktop.jpg" alt="MoviesApp home page on desktop: hero banner and movie grid" width="100%">

</div>

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/mobile.jpg" alt="MoviesApp home page on an iPhone 13 viewport"></td>
    <td width="67%"><img src="docs/screenshots/details.jpg" alt="Movie details page for The Dark Knight"></td>
  </tr>
  <tr>
    <td align="center"><sub>Mobile (iPhone 13)</sub></td>
    <td align="center"><sub>Movie details page (<code>/movie-details/:id</code>)</sub></td>
  </tr>
</table>

---

## Overview

A **practice project** from my 2023 front-end training. I built it to learn how to fetch data from a REST API with **Redux Toolkit async thunks**, keep loading state in a slice, and move between list and details pages with React Router. The layout is a dark "online cinema" UI with a hero banner, filter bar and poster grid.

## Features

- **Hero banner** for a featured film, with genre, year, runtime and quality tags.
- **Popular movies grid** loaded from TMDB, each card showing the poster, genre and release date.
- **Filter bar** with category and year dropdowns and Featured / Popular / Newest tabs.
- **Search:** the header search box queries TMDB's movie search endpoint.
- **"See more"** button that opens the full movies page (`/movies`), which loads further pages of popular movies.
- **Movie details page** with poster, rating, release date, popularity and overview.
- **Redux Toolkit store:** async thunks for the movie list, genres and search, with an `isLoading` flag.
- **Responsive layout** with a hamburger menu on small screens.

The "Live" link and "Sign In" button in the header are visual only.

## Tech stack

| Area | Tools |
| --- | --- |
| UI | React 18.2 |
| State | Redux Toolkit (`createSlice`, `createAsyncThunk`) |
| Routing | React Router (`/`, `/movies`, `/movie-details/:id`) |
| Build | Vite |
| Data | TMDB REST API (popular movies, genres, search) |
| Styling | Custom CSS with CSS variables |
| Hosting | Netlify |

## Project structure

This repository contains the **Vite production build** that is deployed to Netlify; the React source isn't committed here.

```
Movies/
├── index.html          # Vite entry page
├── assets/             # bundled JS and CSS
├── images/             # local posters, category and banner images
├── favicon.ico
└── docs/screenshots/
```

## Getting started

The build uses absolute asset paths (`/assets/...`), so serve it from the root of a local server:

```bash
git clone https://github.com/Eslamraafat1/Movies.git
cd Movies
npx serve -s .     # -s sends unknown routes to index.html
```

You need an internet connection, because movie data and posters come from TMDB.

## Deployment

Deployed on **Netlify**. The demo link above is a Netlify deploy URL.

## Credits

Movie data and images are provided by [TMDB](https://www.themoviedb.org). This product uses the TMDB API but is not endorsed or certified by TMDB.

---

## Author

**Eslam Raafat**, Front-End Developer (React · Next.js · TypeScript)

**[Portfolio](https://new-portfolio-ashy-xi.vercel.app/)** ·
**[LinkedIn](https://www.linkedin.com/in/eslamraafat-dev/)** ·
**[GitHub](https://github.com/Eslamraafat1)** ·
**[Email](mailto:eslamraafat736@gmail.com)**
