Build a smart AI-powered movie watchlist web app called "Popcorn Picks".

CORE IDEA:
A user can search for movies using TMDB API, add them to a watchlist, rate them, and get AI-powered recommendations.

REQUIREMENTS:

FRONTEND:
- Clean modern UI (like Letterboxd + AI feel)
- Dark mode + Light mode toggle
- Responsive design

SCREENS:

1. SEARCH PAGE
- Search bar (calls TMDB API)
- Display movie results (poster, title, year)
- Button: "Add to Watchlist"

2. WATCHLIST PAGE
- List of saved movies
- Show:
  - Poster
  - Title
  - Rating (1–5 stars)
- Actions:
  - Update rating
  - Remove movie

3. AI RECOMMENDATION SECTION
- Input field: "Describe what you want"
- Button: "Get Recommendations"
- Display list of suggested movies

BACKEND:

Use Supabase for database.

TABLES:

watchlist:
- id (uuid)
- movie_id (text)
- title (text)
- poster (text)
- rating (int)
- created_at (timestamp)

INTEGRATIONS:

- TMDB API for movie search
- OpenAI API for recommendations

FUNCTIONALITY:

- Add movie to watchlist
- Update rating
- Remove movie
- Fetch and display movies from DB
- Call OpenAI to generate movie suggestions

UX:

- Minimal clicks
- Fast interactions
- Smooth transitions

GOAL:

User can:
Search → Add → View → Rate → Get AI Recommendations

Build this as a complete working MVP.
