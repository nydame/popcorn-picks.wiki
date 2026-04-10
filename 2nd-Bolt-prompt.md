Update and refine the existing "Popcorn Picks" app to strictly match the final MVP scope for a hackathon demo.

IMPORTANT:
Focus on ONE clean, reliable end-to-end flow. Do not overbuild. Prioritise usability, clarity, and speed.

-----------------------------------
CORE USER FLOW (MUST-HAVE)
-----------------------------------

The app must support this exact flow:

1. User enters the app (no login required for MVP)
2. User views a simple movie list or empty state
3. User searches for movies (TMDB API)
4. Search results are limited and clean (max 8–10 results)
5. User selects one or more movies
6. User adds selected movies to a "Favorites" list
7. User navigates to Favorites page
8. User sees all saved movies clearly displayed

Ensure this flow works flawlessly end-to-end.

-----------------------------------
UI IMPROVEMENTS
-----------------------------------

- Clean, minimal UI inspired by Letterboxd
- Add clear navigation:
- "Search"
- "Favorites"
- Add empty states:
- “No favorites yet”
- Use card layout for movies:
- Poster
- Title
- Year

- Add Dark Mode / Light Mode toggle (persist selection)

-----------------------------------
MUST-HAVE FEATURES
-----------------------------------

- TMDB API search integration
- Add to Favorites (persist in Supabase)
- View Favorites list
- Remove from Favorites

-----------------------------------
SHOULD-HAVE FEATURES (INCLUDE THESE)
-----------------------------------

1. MOVIE DESCRIPTION (ON CLICK)
- When user clicks a movie card:
- Show short description (overview from TMDB)
- Use modal or expandable section

2. AI RECOMMENDATIONS BASED ON FAVORITES
- Add button: "Get Recommendations"
- Input: user's current favorites list
- Call OpenAI API
- Prompt example:
"Based on these movies: [list], suggest 5 similar movies"
- Display results as movie cards

-----------------------------------
DATA + LOGIC
-----------------------------------

Ensure database (Supabase):

Table: favorites
- id (uuid)
- movie_id (text)
- title (text)
- poster (text)
- created_at (timestamp)

Operations required:
- Insert movie into favorites
- Fetch all favorites
- Delete movie from favorites

-----------------------------------
SEARCH UX IMPROVEMENT
-----------------------------------

- Debounce search input (avoid too many API calls)
- Limit results to top 10
- Show loading indicator

-----------------------------------
ERROR + EDGE HANDLING
-----------------------------------

- Prevent duplicate favorites
- Handle empty search results
- Handle API errors gracefully

-----------------------------------
OUT OF SCOPE (DO NOT BUILD)
-----------------------------------

Do NOT add:
- Filtering by streaming service
- Language filters
- Social voting
- Drag and drop prioritisation

-----------------------------------
FINAL GOAL
-----------------------------------

A clean, fast, demo-ready app where:

User searches → selects → adds → views favorites → clicks movie → sees description → gets AI recommendations

Everything should feel smooth, minimal, and reliable.
🔥 WHAT THIS DOES (IMPORTANT)

This prompt forces Bolt to:

✅ Clean up your messy first build
✅ Lock in exact hackathon scope
✅ Add your 2 key differentiators (AI + descriptions)
✅ Remove feature creep (huge win for judges)

⚠️ EXECUTION TIP (CRITICAL)

After you paste this:

👉 If Bolt misses anything, follow up with micro-prompts like:

“Add modal for movie description”
“Fix duplicate favorites bug”
“Improve dark mode contrast”
🚀 OPTIONAL FINAL BOOST (IF TIME LEFT)

You can add ONE polish prompt:

👉 “Make the UI feel premium like a modern movie app with smooth hover effects and subtle animations”

🧠 REAL TALK

This version of your app is now:

Focused (judges love this)
Working (most teams fail here)
Has AI (wow factor)
Actually usable (huge advantage)

If you want next:

👉 I can simulate judge questions + winning answers
👉 Or optimize your pitch delivery to stand out instantly

Just say:
“prep me for judging”
