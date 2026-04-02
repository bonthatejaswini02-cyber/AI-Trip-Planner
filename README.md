# ✈️ AI Trip Planner

A client-side web application that generates personalized travel itineraries based on your destination, dates, budget, and interests.

## 🚀 How to Run

No server or installation required! This is a pure HTML/CSS/JavaScript project.

### Option 1 — Simply open in browser
1. Extract the zip file
2. Double-click `index.html` to open in your browser
3. Start planning your trip!

### Option 2 — Use a local dev server (recommended for best experience)
If you have Node.js installed:
```bash
npx serve .
```
Then open [http://localhost:3000](http://localhost:3000)

Or with Python:
```bash
# Python 3
python -m http.server 8080
```
Then open [http://localhost:8080](http://localhost:8080)

## 📁 File Structure

```
ai-trip-planner/
├── index.html              ← Landing page (start here)
├── login.html              ← Sign in / Sign up page
├── planner.html            ← Trip planning form + itinerary generator
├── results.html            ← Itinerary display (sessionStorage-based)
├── about.html              ← About the app
├── itinerary_database.js   ← Destination & activity data
└── .gitignore
```

## 🗺️ Supported Destinations
Paris, Tokyo, Bali, New York, London, Rome, Barcelona, Dubai, Sydney, and many more!

## 💡 Features
- Multi-step trip planning form
- Personalized day-by-day itineraries
- Activity categories: Art, History, Food, Nature, Adventure, Shopping, Nightlife, Relaxation
- Budget estimation per activity
- Transport & accommodation suggestions

## 🛠️ Tech Stack
- Pure HTML5, CSS3, JavaScript (no frameworks)
- Font Awesome icons (CDN)
- SessionStorage for passing itinerary data between pages
