# 🌤️ Weather Detection App

A modern Weather Detection Web Application built with Next.js (App Router) that provides real-time weather information based on user location. The app displays temperature, weather conditions, wind details, and air quality index (AQI) using a clean, responsive UI powered by Tailwind CSS.

# 🚀 Features

📍 Location-based weather detection

🌡️ Real-time temperature display

🌦️ Weather conditions overview

🌬️ Wind speed & direction

🌫️ Air Quality Index (AQI)

🔁 Dynamic routing using location parameters

⚡ Optimized performance with Next.js App Router

🎨 Responsive UI styled with Tailwind CSS

🖼️ Optimized images using Next.js Image Optimization

# 🛠️ Tech Stack

- Framework: Next.js (App Router)

- Language: JavaScript (ES6+)

- Styling: Tailwind CSS

- API Handling: Next.js API Routes

- Fonts: Geist (local fonts)

- Build Tooling: SWC, Webpack

- Environment Variables: .env

# 📂 Project Structure

```
my-app/
├─ app/                    # App Router pages & layouts
│  ├─ [location]/          # Dynamic location-based routing
│  │  ├─ @weather/         # Weather info
│  │  ├─ @temperature/    # Temperature info
│  │  ├─ @wind/            # Wind info
│  │  ├─ @aqi/             # Air quality info
│  │  ├─ layout.js
│  │  └─ page.js
│  ├─ api/                 # API routes
│  │  └─ location/
│  ├─ globals.css
│  ├─ layout.js
│  └─ page.js
├─ components/             # Reusable UI components
├─ lib/                    # Data fetching & utilities
├─ public/                 # Static assets (icons, images)
├─ html_template/          # Tailwind HTML prototype
├─ .env                    # Environment variables
├─ next.config.mjs
├─ tailwind.config.js
└─ package.json

```
