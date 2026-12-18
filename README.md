# 🎬 Disney+ Clone ✨

<p align="center">
  <img src="src/assets/Images/logo.png" alt="Disney+ logo" width="180" />
</p>

<p align="center">
<img src="public/Hero.png" alt="Disney+ Clone interface screenshot" />
</p>

<div align="center">

  <img src="https://img.shields.io/badge/-Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/-React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/-Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/-CSS-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS" />

</div>

---

## 📖 Overview

> **Disney+ Clone** is a responsive streaming landing page inspired by Disney+. It features a trending carousel, production-house cards, category-based movie rows, and a clean dark-blue interface.

Built with **React 18**, **Vite 8**, **Tailwind CSS 3**, and **The Movie Database API**, the application provides a polished streaming experience on desktop and mobile devices.

### 🔍 What You Can Do

| Feature | Details |
| :--- | :--- |
| **Browse Trending Content** | Explore trending movies and TV shows in the hero carousel |
| **Discover Productions** | View Disney, Pixar, Marvel, Star Wars, and National Geographic cards |
| **Watch Brand Previews** | Hover over production-house cards to play local preview videos |
| **Explore Movie Genres** | Browse Action, Adventure, Animation, Comedy, and Crime collections |
| **Navigate on Any Screen** | Use a responsive navigation layout on desktop and mobile |

### 🧭 How It Works

<table>
  <tr>
    <td width="33%" align="center">
      <h3>🎬 1. Discover</h3>
      <p>Open the page and explore the trending movie and TV carousel.</p>
    </td>
    <td width="33%" align="center">
      <h3>🏰 2. Explore Brands</h3>
      <p>Hover over production-house cards to reveal branded preview videos.</p>
    </td>
    <td width="33%" align="center">
      <h3>🍿 3. Browse Genres</h3>
      <p>Scroll through genre collections and discover available movies.</p>
    </td>
  </tr>
</table>

> ⚡ **Built for a smooth experience** — React renders reusable UI sections, Tailwind CSS creates the responsive layout, and TMDB supplies the movie data.

## ✨ Features

- 📱 Responsive desktop and mobile navigation
- 🎞️ Trending movie and TV carousel
- 🏰 Disney, Pixar, Marvel, Star Wars, and National Geographic cards
- ▶️ Local hover preview videos
- 🔥 Action and adventure movie collections
- 🎭 Genre-based movie rows
- 🖼️ Portrait and landscape movie cards
- ↔️ Horizontal scrolling with carousel controls
- 🌙 Consistent dark streaming-platform visual theme
- 🧩 Reusable React components

## 🛠️ Tech Stack

- ⚛️ React 18
- ⚡ Vite
- 🎨 Tailwind CSS 3
- 🧰 PostCSS
- 🎯 React Icons
- 🌐 Axios
- 🟨 JavaScript and JSX
- 🎥 The Movie Database (TMDB) API

## 🚀 Getting Started

### 📋 Prerequisites

- Node.js 18 or newer
- npm
- A modern browser such as Chrome, Edge, Firefox, or Safari
- Visual Studio Code or another code editor

Check the installed versions:

```bash
node --version
npm --version
```

### 📂 Open the Project

```bash
cd D:\Disney
```

The project can also be opened directly through Visual Studio Code.

### 📦 Install Dependencies

Install the exact dependency versions in `package-lock.json`:

```bash
npm ci
```

Use `npm install` instead when adding or updating packages:

```bash
npm install
```

### ▶️ Run the Development Server

```bash
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

Vite automatically reloads the page whenever source files change. Press `Ctrl+C` to stop the server.

To use another port:

```bash
npm run dev -- --port 3000
```

### 🏗️ Build for Production

```bash
npm run build
```

The production files are generated in the `dist` directory.

### 👀 Preview the Production Build

```bash
npm run preview
```

## 🔑 TMDB API Configuration

The TMDB configuration is currently stored in `src/Services/GlobalApi.jsx`.

For a production project, move the API key to a Vite environment variable:

1. Create a `.env` file in the project root:

   ```env
   VITE_TMDB_API_KEY=your_tmdb_api_key
   VITE_TMDB_BASE_URL=https://api.themoviedb.org/3
   ```

2. Update `GlobalApi.jsx` to read `import.meta.env.VITE_TMDB_API_KEY`.

> ⚠️ Never commit real or restricted credentials to source control.

## 🖥️ Local Preview

After starting the development server, open `http://localhost:5173` in a browser. Confirm that the navigation, hero carousel, production-house cards, genre collections, and responsive layout all render correctly.

Before finishing changes, run:

```bash
npm run build
```

## 🔗 Available Sections

| Section | Component | Description |
| :--- | :--- | :--- |
| `Navigation` | `Header.jsx` | Disney+ logo and responsive navigation controls |
| `Trending Carousel` | `Slider.jsx` | Trending movies and TV shows |
| `Production Houses` | `ProductionHouse.jsx` | Brand cards with preview videos |
| `Genre Collections` | `GenreMovieList.jsx` | Genre names and grouped movie lists |
| `Movie Lists` | `MovieList.jsx` | Horizontal movie carousel controls |
| `Movie Cards` | `MovieCard.jsx` | Portrait movie posters |
| `Feature Cards` | `HrMovieCard.jsx` | Wide movie artwork and titles |

## 🎨 Customization

- Update theme colors and background values in `src/index.css`.
- Change Tailwind utilities directly in the React components.
- Replace brand artwork in `src/assets/Images/`.
- Replace preview videos in `src/assets/Videos/`.
- Update the app composition in `src/App.jsx`.
- Update the genre list in `src/Constant/GenresList.jsx`.
- Change TMDB requests in `src/Services/GlobalApi.jsx`.
- Replace the preview screenshot at `public/Hero.png`.

## 🌐 Browser Support

- 🌐 Google Chrome
- 🔷 Microsoft Edge
- 🦊 Mozilla Firefox
- 🧭 Safari
- ⚙️ Other modern browsers with ES module support

## 🔍 Troubleshooting

> 💡 **Quick tip:** Check the terminal and browser console first. Most setup issues are related to dependencies, ports, asset paths, API responses, or network connectivity.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📦 Dependencies Cannot Be Installed</h3>
      <p><strong>Symptoms:</strong> npm reports missing packages or exits with installation errors.</p>
      <p><strong>Try this:</strong></p>
      <p>Confirm that Node.js and npm are installed, open the terminal inside the project folder, and reinstall the dependencies using the package lock file.</p>
      <p>Also remove an interrupted <code>node_modules</code> folder before retrying.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🚪 Port 5173 Is Already in Use</h3>
      <p><strong>Symptoms:</strong> Vite cannot start on the default local address.</p>
      <p><strong>Try this:</strong></p>
      <p>Start the development server with port 3000 instead. Open <code>http://localhost:3000</code>, or use the alternate URL printed in the terminal.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🖼️ Images Do Not Load</h3>
      <p><strong>Symptoms:</strong> Blank image areas or broken asset icons appear in the page.</p>
      <p><strong>Check these items:</strong></p>
      <ul>
        <li>Imported asset paths match files in <code>src/assets/</code>.</li>
        <li>File and directory capitalization is exact.</li>
        <li>Vite is restarted after moving or renaming assets.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🎬 Movies Do Not Appear</h3>
      <p><strong>Symptoms:</strong> The carousel or genre rows remain empty.</p>
      <p><strong>Check these items:</strong></p>
      <ul>
        <li>The TMDB API key is valid.</li>
        <li>The browser has network access to TMDB.</li>
        <li>The browser console does not contain a request error.</li>
      </ul>
    </td>
  </tr>
</table>

### ✅ Setup Health Checklist

| Check | Expected Result |
| :--- | :--- |
| 🟢 Node.js | Installed and available in the terminal |
| 🟢 npm | Installed with Node.js |
| 🟢 Dependencies | `node_modules/` is created successfully |
| 🟢 Development Server | Vite prints a local URL |
| 🟢 Browser Page | Logo, carousel, cards, and genre rows are visible |
| 🟢 Production Build | `npm run build` finishes successfully |

## 📁 Project Structure

```text
Disney/
├── public/
│   ├── Hero.png
│   └── vite.svg
├── src/
│   ├── assets/
│   │   ├── Images/
│   │   ├── Videos/
│   │   └── react.svg
│   ├── Componets/
│   │   ├── Header.jsx
│   │   ├── HeaderItem.jsx
│   │   ├── Slider.jsx
│   │   ├── ProductionHouse.jsx
│   │   ├── GenreMovieList.jsx
│   │   ├── MovieList.jsx
│   │   ├── MovieCard.jsx
│   │   └── HrMovieCard.jsx
│   ├── Constant/
│   │   └── GenresList.jsx
│   ├── Services/
│   │   └── GlobalApi.jsx
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── package.json
├── package-lock.json
├── vite.config.js
└── README.md
```

## 🗺️ Roadmap

| Status | Planned Enhancement |
| :---: | :--- |
| 🟢 | Improve keyboard and touch navigation |
| 🟢 | Replace placeholder profile artwork |
| 🟡 | Implement working search |
| 🟡 | Add movie details and watch pages |
| 🟡 | Add authenticated watch lists |
| 🔵 | Move TMDB requests behind an environment-safe backend |
| 🔵 | Add automated component and end-to-end tests |

<div align="center">

**🟢 Ready to build • 🟡 In exploration • 🔵 Planned for the future**

</div>

## 📝 Development Notes

> A lightweight, component-driven streaming interface built to stay simple, responsive, and easy to extend.

| Area | Implementation |
| :--- | :--- |
| 🎬 **Content** | Trending and genre content is fetched from TMDB |
| 🎨 **Design System** | Tailwind CSS defines layouts, spacing, breakpoints, and typography |
| 🖼️ **Assets** | Brand logos, character imagery, and preview videos are stored locally |
| 📱 **Responsive Layout** | Tailwind breakpoints reorganize content across screen sizes |
| 🧩 **Architecture** | Major page areas are separated into reusable React components |
| 🔌 **Integration** | Movie data is loaded directly through Axios from TMDB |

<div align="center">

**Fast ⚡ • Modular 🧩 • Responsive 📱 • Easy to customize 🎨**

</div>

## 🙏 Credits

- Movie and TV data supplied by [The Movie Database (TMDB)](https://www.themoviedb.org/)
- Disney, Pixar, Marvel, Star Wars, and National Geographic names and logos belong to their respective owners
