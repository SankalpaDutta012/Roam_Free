Here’s a polished **GitHub README.md** for your project **RoamFree**:

---

# 🌍 RoamFree

A comprehensive travel application to **plan and book your adventures**.
Built with **Next.js**, RoamFree helps users **discover destinations, find accommodations, explore maps, and manage itineraries** — all in one place.

---

## ✨ Features

* 🔍 **Location Search** – Search destinations using the **Nominatim Geocoding API**, with instant results for easy selection.
* 🗺️ **Interactive Map** – Powered by **Leaflet**, featuring:

  * Street, Satellite, and Terrain views
  * Fullscreen mode
  * Centered on the selected location
* 📍 **Location Details** – Get detailed information about destinations:

  * Real-time **weather forecast** from OpenWeatherMap
  * Beautiful **photo gallery** powered by Unsplash
* 📱 **Responsive Design** – Optimized for **mobile, tablet, and desktop** devices with smooth transitions and animations.

---

## 🎨 Style Guidelines

The design is inspired by **wanderlust** and travel vibes:

* **Primary:** 🌌 Sky Blue `#87CEEB` – evokes adventure
* **Secondary:** 🏖️ Sand Beige `#F5F5DC` – earthy and natural
* **Accent:** 🌅 Sunset Orange `#FF8300` – highlights & CTAs

Typography is **clean & readable**, paired with **subtle animations** for a polished UX.

---

## 🛠️ Tech Stack

* **Framework:** [Next.js](https://nextjs.org/)
* **UI Components:** [Shadcn UI](https://ui.shadcn.com/) (built on Radix UI primitives)
* **Styling:** [Tailwind CSS](https://tailwindcss.com/) + `clsx` + `tailwind-merge`
* **Mapping:** [Leaflet](https://leafletjs.com/) + Nominatim (OpenStreetMap)
* **APIs:**

  * [OpenWeatherMap](https://openweathermap.org/api) – Weather forecast
  * [Unsplash](https://unsplash.com/developers) – Photo gallery
* **State Management:** React Hooks (`useState`, `useEffect`)
* **Icons:** [Lucide React](https://lucide.dev/)

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository

```bash
git clone [repository-url]
cd roam_free
```

### 2️⃣ Install Dependencies

```bash
npm install
```

### 3️⃣ Set Up Environment Variables

Create a `.env.local` file in the root directory and add:

```bash
# Mapbox Access Token
NEXT_PUBLIC_MAPBOX_ACCESS_TOKEN="pk.YOUR_MAPBOX_ACCESS_TOKEN"

# OpenWeatherMap API Key
NEXT_PUBLIC_OPENWEATHERMAP_API_KEY="YOUR_OPENWEATHERMAP_API_KEY"
```

📌 You can obtain keys from:

* **Mapbox:** [mapbox.com](https://www.mapbox.com/)
* **OpenWeatherMap:** [openweathermap.org/api](https://openweathermap.org/api)

⚠️ The Unsplash API key is currently **hardcoded** in `src/components/photo-gallery.tsx`.

### 4️⃣ Run the Development Server

```bash
npm run dev
```

Open 👉 [http://localhost:9002](http://localhost:9002) in your browser.

