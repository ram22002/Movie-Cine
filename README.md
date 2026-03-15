# 🎬 Movie-Cine

Movie-Cine is a highly optimized, responsive Netflix-lite movie discovery application powered by the **TMDB (The Movie Database) API**. It originally started as a **React/Vite** application, and now features a fully standalone **Next.js 15 (App Router)** version for enhanced SEO and Server-Side Rendering (SSR). Both versions are styled with modern **Tailwind CSS v4**.

### 🌐 Live Demos:
- **Next.js Version:** [https://movie-cine-uh9s.vercel.app/](https://movie-cine-uh9s.vercel.app/)
- **Vite/React Version:** [https://movie-cine-three.vercel.app/](https://movie-cine-three.vercel.app/)

![Next.js](https://img.shields.io/badge/Next-black?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)

# Screenshot:

![Movie-Cine Preview Screenshot](screenshot.png) <!-- Replace with actual screenshot when hosted -->

---

## ✨ Features

### 🚀 Core Foundations

- **TMDB API Integration**: Dynamically fetches the "Popular Movies" and handles complex query searches.
- **Modern Cinematic UI**: Beautiful, grid-based aesthetic pulling inspiration directly from Netflix's premium dark mode, utilizing Tailwind CSS glassmorphism, gradients, and custom scrollbars.
- **Search Functionality**: A responsive navigation bar to instantaneously look up millions of titles.

### ⚡ Performance Mastery

- **Infinite Scrolling API**: Replaces tedious pagination buttons. Powered by the React `IntersectionObserver` API, Movie-Cine intelligently loads the next "page" of 20 movies automatically the moment you scroll to the bottom of your screen to prevent crashing the DOM.
- **Search Debouncing**: Custom `useDebounce` hook waits exactly `500ms` after you finish typing before triggering the TMDB Search API—saving hundreds of wasted bandwidth-heavy network requests!
- **Favorites & LocalStorage**: Easily "Heart" any movie card. Movie-Cine saves your selections offline inside your browser's persistent `Local Storage`.
- **Next.js Server Components**: The Next.js version utilizes Server Components for SSR data fetching and caching, ensuring proper metadata for SEO and faster initial page loads.
- **Netflix-Style Video Player**: Clicking a movie triggers an immersive, full-screen React Portal modal containing the movie's cinematic trailer seamlessly embedded from YouTube (supporting international/Bollywood movie tags!), alongside deep-details like ratings, runtimes, cast, and genres.

---

## 🛠️ Tech Stack

- **Frontend Frameworks:** Next.js 15 (App Router) & React JS (v19)
- **Build Tools:** Next.js compiler & Vite
- **Styling:** Tailwind CSS (v4)
- **Routing:** Next.js App Router & React Router v7 (`react-router-dom`)
- **Icons:** React Icons (`react-icons/fa`)
- **Data Source:** TMDB API via standard Fetch API

---

## 💻 Getting Started Locally

### 1. Next.js Version (Recommended)

1. **Clone the repository** (or download the files).
2. **Navigate to the Next.js directory**:
   ```bash
   cd cine-stream-next
   ```
3. **Install dependency packages**:
   ```bash
   npm install
   ```
4. **Environment Variables Configs**:
   - Inside the `cine-stream-next` folder, create a file named `.env.local`
   - Add your Bearer Token:
   ```env
   TMDB_BEARER_TOKEN=insert_your_actual_token_here
   ```
5. **Start the Development Server**:
   ```bash
   npm run dev
   ```
   (Open `http://localhost:3000` to view it in the browser)


### 2. Vite/React Version

1. **Clone the repository** (or download the files).
2. **Install dependency packages in the root directory**:
   ```bash
   npm install
   ```
3. **Get a Free TMDB API Key**:
   - Sign up at [The Movie Database (TMDB)](https://www.themoviedb.org/).
   - Navigate to Settings > API, and register to receive an API Key.
4. **Environment Variables Configs**:
   - Inside the root folder, create a file named `.env.local`
   - Add your secret key using the Vite prefix:
   ```env
   VITE_TMDB_API_KEY=insert_your_actual_key_here
   ```
5. **Start the Development Server**:
   ```bash
   npm run dev
   ```
   (Open `http://localhost:5173` to view it in the browser)

---

## 🌐 Vercel Deployment

Both versions are ready to drop onto Vercel!

1. Upload the folder to your GitHub repository.
2. Sign in to [Vercel](https://vercel.com/) and click **Add New Project**.
3. Import your GitHub repository.
4. **Configure the build based on your preferred version**:
   - **For Next.js**: Set **Framework Preset** to `Next.js` and **Root Directory** to `cine-stream-next`. Add `TMDB_BEARER_TOKEN` to Environment Variables.
   - **For Vite/React**: Set **Framework Preset** to `Vite` and **Root Directory** to `./`. Add `VITE_TMDB_API_KEY` to Environment Variables.
5. Click **Deploy!**

---

_Mission Completed - Built for the Ultimate Performance!_ 🍿
