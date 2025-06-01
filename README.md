# Final-Project

# RomCom Discovery Platform

This project is a mood-based romantic comedy discovery platform powered by a custom information structure and API. It helps users find rom-coms that match their emotional state, preferences, and streaming platforms. The project explores metadata design, controlled vocabularies, and user-centered structure improvements.

## 🎯 Who It's For (User Story)

This platform is for people who love romantic comedies and want personalized, emotionally-relevant suggestions — especially during life moments like post-breakups or cozy weekends. It helps users navigate overwhelming options by organizing movies based on mood, genre, and availability.

## 🔍 FAIR Assessment of Existing Structure

We reviewed available metadata structures (e.g., TMDb/OMDb) and found that while they offer technical details (title, rating, year), they lack emotional or situational context. They’re also limited in user contribution and mood-based discovery.

## 🛠️ How We Improved the Structure

We:
- Created a custom static JSON dataset (`imdb_data.json`)
- Designed a controlled vocabulary for mood tags, genre tags, platform availability, and user reviews
- Used a RESTful Flask API to expose the data
- Built endpoints for mood-based filtering, title search, and mood tag discovery

## 📂 Project Components

- `app.py`: Flask app to serve API endpoints
- `imdb_data.json`: Sample metadata including mood and genre tags
- `requirements.txt`: Flask dependency
- `demo_video_2.mp4`: Video demo showing API in action
- `presentation.pdf`: Group slides for final presentation

## 🧪 Example API Request

```http
GET /api/movies/mood/Cozy
