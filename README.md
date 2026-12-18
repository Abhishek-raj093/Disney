# Disney+ Clone

A responsive Disney+ inspired movie and streaming interface built with React, Vite, and Tailwind CSS. The app displays trending content, production-house brands, and movie categories using data from The Movie Database (TMDB).

![Disney+ Clone interface](./public/Hero.png)

## Features

- Trending movie and TV carousel with next and previous controls
- Disney, Pixar, Marvel, Star Wars, and National Geographic brand cards
- Hover preview videos for each production house
- Movie lists grouped by genre
- Wide and portrait movie card layouts
- Responsive desktop and mobile navigation
- Horizontal scrolling lists

## Tech Stack

- React 18
- Vite
- Tailwind CSS
- Axios
- React Icons
- The Movie Database (TMDB) API

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm

### Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd Disney
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open the local URL printed by Vite, typically `http://localhost:5173`.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server |
| `npm run build` | Creates a production build in `dist/` |
| `npm run preview` | Serves the production build locally |

## TMDB API Configuration

The app currently uses a TMDB API key stored in `src/Services/GlobalApi.jsx`. For a production project, move the key to a Vite environment variable:

1. Create a `.env` file:

   ```env
   VITE_TMDB_API_KEY=your_tmdb_api_key
   VITE_TMDB_BASE_URL=https://api.themoviedb.org/3
   ```

2. Use `import.meta.env.VITE_TMDB_API_KEY` in `GlobalApi.jsx`.

Do not expose private or restricted credentials in client-side code. Create a restricted API key and never commit real secrets to source control.

## Project Structure

```text
Disney/
├── public/
│   └── Hero.png
├── src/
│   ├── assets/
│   │   ├── Images/
│   │   └── Videos/
│   ├── Componets/
│   │   ├── Header.jsx
│   │   ├── Slider.jsx
│   │   ├── ProductionHouse.jsx
│   │   ├── GenreMovieList.jsx
│   │   └── MovieList.jsx
│   ├── Constant/
│   │   └── GenresList.jsx
│   ├── Services/
│   │   └── GlobalApi.jsx
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── package.json
└── vite.config.js
```

## Build

Create an optimized production build:

```bash
npm run build
```

Preview the build locally:

```bash
npm run preview
```

## Credits

- Movie and TV data supplied by [The Movie Database (TMDB)](https://www.themoviedb.org/)
- Disney, Pixar, Marvel, Star Wars, and National Geographic names and logos belong to their respective owners
