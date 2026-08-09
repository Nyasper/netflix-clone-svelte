# 🎬 Netflix Clone

A full-featured Netflix clone built with **Svelte 5** and **SvelteKit**, featuring a modern UI, video playback, search, and a personal watchlist — all powered by a real movies/TV API.

---

## 📖 Description

This project is a personal take on a Netflix-style streaming platform, developed while following a Udemy course but implemented from scratch with my own design decisions and architectural choices. It replicates the core Netflix experience: browsing a catalogue, viewing movie details in a modal, playing trailers, searching content, and managing a personal list.

---

## 🎓 Based On

This project was built using as a foundation the Udemy course **[SvelteKit Masterclass – Build 20 Complete SvelteKit Projects](https://www.udemy.com/course/sveltekit-masterclass-build-20-complete-sveltekit-projects/)**.

However, the original course project was built with **Svelte 4**, so I took the opportunity to fully migrate and adapt it to **Svelte 5**, adopting the new runes-based reactivity model (`$state`, `$derived`, `$effect`, etc.) and updating the codebase to reflect my own design and implementation decisions.

---

## ✨ Features

- 🏠 **Home Page** – Hero banner with featured content and categorized movie/show rows
- 🔍 **Search** – Real-time search across movies and TV shows
- 🎥 **Video Player** – Full-featured video playback using [Plyr](https://plyr.io/)
- 📋 **My List** – Add and manage a personal watchlist
- 🪟 **Preview Modal** – Quick-peek modal with movie details, trailer preview, and action buttons
- 📱 **Responsive Design** – Fully responsive layout across all screen sizes

---

## 🛠️ Tech Stack

| Technology                                        | Purpose                                               |
| ------------------------------------------------- | ----------------------------------------------------- |
| [SvelteKit 2](https://kit.svelte.dev/)            | Full-stack framework & routing                        |
| [Svelte 5](https://svelte.dev/)                   | UI components with runes                              |
| [TypeScript](https://www.typescriptlang.org/)     | Type safety                                           |
| [Tailwind CSS 4](https://tailwindcss.com/)        | Utility-first styling                                 |
| [Plyr](https://plyr.io/)                          | Video player                                          |
| [Lucide Svelte](https://lucide.dev/)              | Icon library                                          |
| [Bun](https://bun.sh/)                            | As the package manager                                |
| [Vite](https://vite.dev/)                         | Build tool & dev server                               |
| [Cloudflare Pages](https://pages.cloudflare.com/) | Hosting & serverless functions (`adapter-cloudflare`) |

---

## 🚀 Getting Started

### Prerequisites

- Node.js ≥ 22 or Bun(recommended)
- A TMDB API key (see [Environment Variables](#environment-variables))

### Installation

```bash
# Clone the repository
git clone https://github.com/Nyasper/netflix-clone-svelte.git
cd netflix-clone-svelte

# Install dependencies
bun install
```

### Environment Variables

Create a `.env` file in the root of the project and add your API key:

```env
TMDB_API_KEY=your_tmdb_api_key_here
```

> You can get a free API key from [The Movie Database (TMDB)](https://www.themoviedb.org/settings/api).

The key is read at runtime from the server (Cloudflare Pages secret via `$env/dynamic/private`) and is **never** exposed to the client.

### Running the Development Server

```bash
bun run dev
```

Then open [http://localhost:5173](http://localhost:5173) in your browser.

### Build for Production

```bash
bun run build
bun run preview
```

The build outputs a single Cloudflare Pages function to `.svelte-kit/cloudflare`.

---

## 🚀 Deploying to Cloudflare Pages

Deployment is handled automatically by the GitHub Actions workflow (`.github/workflows/deploy-cloudflare.yml`) on every push to `main`.

### Required GitHub repository secrets

| Secret                  | Description                                 |
| ----------------------- | ------------------------------------------- |
| `GENERIC_CF_COUNT_API_KEY` | Cloudflare API token with Pages edit access |
| `GENERIC_CF_COUNT_ID`      | Your Cloudflare account ID                  |
| `TMDB_API_KEY`          | Your TMDB API key                           |

The workflow builds the app, pushes `TMDB_API_KEY` as a Cloudflare Pages secret, and publishes the `netflix-clone-svelte` project.

---

## 📁 Project Structure

```
src/
├── lib/
│   ├── components/     # Reusable UI components (Modal, Player, Navbar, etc.)
│   ├── server/         # Server-side API helpers
│   ├── stores/         # Svelte stores (my list, etc.)
│   ├── types/          # TypeScript type definitions
│   └── helpers.ts      # Shared utility functions
└── routes/
    ├── +page.svelte    # Home page
    ├── search/         # Search page
    ├── watch/          # Video player page
    ├── myList/         # Personal watchlist page
    └── api/            # SvelteKit API endpoints
```

---

## 📸 Screenshots

### Hero Section

![Hero Section](screenshots/hero_section.png)

### Movie Catalogue

![Movie Catalogue](screenshots/catalogue.png)

### Preview Modal

![Preview Modal](screenshots/preview_modal.png)

### Watch Page

![Watch Page](screenshots/watch.png)

---
