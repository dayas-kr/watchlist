# 🎬 Watchlist

Laravel app for discovering movies & TV shows using the TMDB API.
Search, explore, and manage personal watchlists and custom lists.

---

## ✨ Features

- Search & browse (trending, popular, top-rated)
- Movie, TV, and people details
- Watchlist (add/remove)
- Custom lists (public/private)
- Authentication

---

## 🛠️ Stack

Laravel · Blade · TailwindCSS · Alpine.js · jQuery · TMDB API

---

## ⚙️ Setup

```bash id="ojg41h"
git clone https://github.com/your-username/watchlist.git
cd watchlist

composer install
npm install

cp .env.example .env
php artisan key:generate
```

```env id="xsbfl3"
TMDB_API_KEY=your_api_key
TMDB_ACCESS_TOKEN=your_access_token
```

```bash id="ghc8jv"
php artisan migrate
php artisan serve
npm run dev
```

---

## 📜 License

MIT
