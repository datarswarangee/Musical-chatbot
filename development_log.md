# MusicAI – Project Development Documentation
### Version-wise Development History and Technical Progress
**Project:** MusicAI – Personalized Music Recommendation and Conversational System  
**Technology:** Python, Flask, SQLite, HTML, CSS, JavaScript  
**Development status:** Stage 1 completed; Stage 2 planning

---

# 1. Project Overview

MusicAI is a personalized music recommendation application that combines a conversational chatbot with a user-interaction-based recommendation engine.

The application allows users to:
- Register and log in.
- Explore music from different decades.
- Request recommendations using natural language.
- Filter music according to genre and mood.
- Open recommended songs through YouTube.
- Like or skip recommended songs.
- View their liked songs and interaction history.
- Analyze music preferences through a dashboard.
- Create and manage personal playlists.

The long-term objective is to develop an explainable, personalized and experimentally evaluable hybrid music recommendation system.

# 2. Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, Flask |
| Database | SQLite |
| Frontend | HTML, CSS, JavaScript |
| Templating | Jinja2 |
| Recommendation engine | Content-based filtering |
| Chatbot | Rule-based / intent and keyword detection |
| Music access | YouTube links |
| Data visualization | Chart.js (dashboard) |
| Testing | Python automated tests and browser testing |
| Development environment | Windows, VS Code, Claude Code |

# 3. Version-wise Development History

## Version 1 – Initial MusicAI Application

### Step 1: Application foundation

Developed the initial Flask-based music recommendation application.

Primary objectives:
- Establish a working Flask backend.
- Connect the application to SQLite.
- Create the initial frontend.
- Develop a basic music recommendation workflow.

### Step 2: Database development

Introduced the primary database entities:

1. Users
2. Music categories
3. Songs
4. User interaction history

The songs database contains:
- Song title
- Artist
- Release year
- Category
- Genre
- Mood
- YouTube link

### Step 3: Music classification

Introduced music categories:

- 60s
- 70s
- 80s
- 90s
- Early 2000s
- 2010 onwards

Genres:
- Pop
- Rock
- Classical
- Jazz
- Bollywood

Moods:
- Romantic
- Happy
- Sad
- Energetic
- Nostalgic
- Relaxing

### Step 4: Authentication

Implemented:
- User registration.
- Login.
- Password hashing.
- Session-based authentication.
- User-specific interactions.

**Outcome:** A functioning music recommendation application with user accounts and a structured music catalogue.

---

## Version 2 – Conversational Music Recommendation

### Step 1: Chatbot integration

Introduced a conversational interface allowing users to express their music preferences through natural language.

Examples:
- I want to listen to romantic Bollywood songs.
- Play something from the 80s.
- Suggest energetic rock music.
- I want nostalgic songs from the 90s.

### Step 2: Intent and preference detection

Developed `chatbot/chatbot.py`.

The function `analyze_music_request(message)` identifies:

- Intent
- Music category
- Genre
- Mood

### Step 3: Recommendation integration

Connected the chatbot with the recommendation engine.

Implemented fallback filtering when combinations of category, genre and mood do not return enough results.

### Step 4: YouTube integration

Introduced YouTube links in recommendation results.

Users can click the YouTube link to open the corresponding song in a new browser tab.

### Step 5: Frontend improvements

Developed the conversational interface with:
- Chat messages.
- Category selection buttons.
- Text input.
- Send button.
- Automatic scrolling.
- Enter-to-send functionality.
- Song recommendation cards.

**Outcome:** MusicAI evolved from a basic music recommendation website into a conversational music recommendation application.

---

## Version 3 – Personalized Recommendations and User Interactions

### Step 1: Like and Skip functionality

Introduced interaction-based personalization.

Users can:
- Like recommended songs.
- Skip recommended songs.

Interactions are stored in the `user_history` table.

### Step 2: Initial personalized recommendation engine

Developed `recommender/recommender.py`.

The original scoring mechanism considered:

| Preference | Original score |
|---|---:|
| Requested genre | +5 |
| Requested mood | +4 |
| Previously liked genre | +3 per preference count |
| Previously liked mood | +2 per preference count |
| Preferred category | +2 per preference count |
| Preferred artist | +2 per preference count |
| Skipped song | -10 |

The system also:
- Excluded previously liked songs.
- Penalized skipped songs.
- Randomized tied recommendations.
- Used fallback recommendations when necessary.

### Step 3: User-specific recommendation history

Introduced persistent user interaction records.

This allowed the recommendation engine to learn from previously recorded preferences rather than relying exclusively on the current request.

### Step 4: Recommendation interface

Integrated:
- YouTube links.
- Like buttons.
- Skip buttons.
- Dynamic recommendation cards.

**Outcome:** MusicAI gained its first personalized content-based recommendation engine.

---

## Version 4 – User Experience and Personal Music Library

This phase expanded MusicAI beyond recommendation generation.

### Step 1: My Liked Songs

Created a dedicated liked-songs section.

Features:
- Display liked songs.
- Show song metadata.
- Open YouTube links.
- Remove songs from the liked collection.
- Keep data restricted to the logged-in user.

The implementation uses interaction history to determine current liked status.

### Step 2: Listening History

Created a dedicated listening-history interface.

Features:
- View liked interactions.
- View skipped interactions.
- Display song metadata.
- Display interaction timestamps.
- Filter between All, Liked and Skipped.

The feature uses `user_history`.

Note: this represents recorded interactions, not necessarily actual playback history.

### Step 3: Music Dashboard

Introduced a music analytics dashboard.

Planned and implemented dashboard metrics include:

- Total music interactions.
- Liked songs.
- Skipped songs.
- Preferred genres.
- Preferred moods.
- Preferred music decades.
- Top artists.

Visualizations include:
- Liked versus skipped.
- Genre preferences.
- Mood preferences.
- Decade preferences.
- User activity over time.

Dashboard calculations use the logged-in user's database records.

**Outcome:** Users gained a personal music library, interaction history and preference analytics.

---

## Version 5 – Playlist Creation and Management

### Step 1: Playlist database

Introduced two tables:

`playlists`
- id
- user_id
- name
- description
- created_at

`playlist_songs`
- id
- playlist_id
- song_id
- added_at

### Step 2: Playlist management

Implemented:
- Create playlists.
- View all personal playlists.
- Open individual playlists.
- Delete playlists.

### Step 3: Song management

Implemented:
- Add songs from recommendations and search results.
- Remove songs.
- Prevent duplicate songs within a playlist.
- Display song metadata.
- Open YouTube links.

### Step 4: Security and validation

Implemented user-level ownership checks.

Users cannot access or modify playlists belonging to other accounts.

Invalid IDs and unauthorized requests are handled.

### Step 5: Testing

The playlist automated test suite reported:

**65/65 tests passed.**

**Outcome:** MusicAI gained personal playlist management and expanded its user-interaction capabilities.

---

## Version 6 – Security and Integration Stabilization

Following the implementation of the dashboard and playlist functionality, a security and integration cleanup was undertaken.

Areas identified for attention included:

- Flask secret-key management.
- CSRF protection.
- Safe handling of dynamically inserted HTML.
- Consistent song-ID validation.
- Compatibility across existing features.

The user subsequently confirmed completion of this cleanup.

Existing application functionality was retained.

---

# 4. Recommendation Engine Research and Audit

This phase marked the transition from application development to recommendation-system research.

## Step 1: Existing algorithm audit

The original recommendation engine was inspected.

The audit identified several limitations.

### A. Ineffective scoring terms

Two scoring terms did not influence ranking because SQL filtering had already restricted the candidate songs.

- Requested genre bonus: +5
- Requested mood bonus: +4
- Era preference term: constant within the relevant candidate group.

Consequently, the effective ranking relied primarily on genre, mood and artist preferences.

### B. Catalogue imbalance

The catalogue contained 151 songs.

- Bollywood: 133 songs.
- Other categories combined: 18 songs.

Approximately 88% of the catalogue was Bollywood.

The original genre scoring could therefore disproportionately favour Bollywood recommendations.

### C. Additional limitations

1. Raw preference counts were not normalized.
2. Likes and skips had insufficiently differentiated effects.
3. No recency decay was applied.
4. Many recommendations had tied scores.
5. Artist diversity was not controlled.
6. No deliberate exploration mechanism existed.
7. Other users' behaviour was not considered.
8. Playlist additions were not used as preference signals.
9. Songs displayed to users were not recorded systematically.

## Step 2: Proposed recommendation architecture

Claude proposed a staged improvement strategy.

### Stage A – Improved content-based scoring

- Weighted interaction signals.
- Recency decay.
- Normalized preference scores.
- Attribute rarity weighting.
- Release-year similarity.

### Stage B – Recommendation quality

- Artist diversity.
- Maximal Marginal Relevance (MMR).
- Controlled exploration.
- Era balancing.

### Stage C – Collaborative filtering

- User-item interaction analysis.
- Cosine similarity.
- Similar-song recommendations.
- Hybrid content-based and collaborative recommendations.

Collaborative filtering is deferred until sufficient interaction data is available.

---

# 5. Version 7 – Recommendation Impression Tracking

This is the latest major implementation milestone.

The objective was to record which songs users actually received as recommendations.

This is necessary because a song that was never shown cannot reasonably be treated as a disliked song.

## Step 1: New database architecture

Introduced two tables.

### A. recommendation_requests

Stores one record per recommendation request.

Main fields:
- request_id
- user_id
- created_at

The request ID is globally unique.

### B. recommendation_impressions

Stores individual songs displayed within each request.

Main fields:
- id
- user_id
- song_id
- request_id
- position
- algorithm_version
- source
- requested_category
- requested_genre
- requested_mood
- shown_at

### Step 2: Database constraints

Implemented:

- Foreign keys for users and songs.
- Source restricted to `category` or `chat`.
- Position greater than or equal to 1.
- Unique request-position combination.
- Unique request-song combination.
- Globally unique request IDs through `recommendation_requests`.
- Composite foreign key connecting request ID and user ID.
- Index on `(user_id, shown_at)`.
- Index on `song_id`.

### Step 3: Database migration

Implemented a migration that:

- Preserves existing impression records.
- Preserves impression IDs.
- Preserves existing interaction links.
- Creates missing request records.
- Rebuilds the table where required.
- Performs foreign-key integrity checks.
- Supports repeated execution without unnecessary changes.

A database backup was created before migration:

`database/music_ai.backup-2026-12-04-pre-requests.db`

### Step 4: Foreign-key enforcement

Centralized SQLite connection handling through `get_connection()`.

Foreign-key enforcement is enabled and verified on each connection.

### Step 5: Recommendation impression logging

Implemented tracking for:

- Category-based recommendations.
- Chatbot-based recommendations.

Each displayed song records:
- Its request ID.
- Its position.
- Its source.
- Its user.
- Its timestamp.

### Step 6: Interaction association

Linked user interactions to their corresponding recommendation impressions.

Supported actions:
- Like.
- Skip.
- Playlist addition.

The implementation uses the impression ID associated with the actual clicked recommendation card.

This is important when the same song appears in multiple recommendation requests.

Interactions outside recommendations can have a NULL impression reference.

### Step 7: Browser verification

A browser test using the real `chat.html` confirmed correct impression attribution.

For two cards containing the same song:
- Like sent impression ID 202.
- Skip sent impression ID 101.
- Playlist addition sent impression ID 101.
- A card without an impression ID sent NULL.

### Step 8: Impression-level summary

A test query successfully generated the following summary:

| Outcome | Count |
|---|---:|
| Songs displayed | 48 |
| Liked | 2 |
| Skipped | 2 |
| Added to playlist | 1 |
| No recorded action | 43 |

These are impression-level outcomes.

### Step 9: Automated testing

Reported test results:

| Test suite | Result |
|---|---:|
| Schema tests | 48/48 |
| Impression tests | 76/76 |
| Playlist tests | 65/65 |
| Observed application database connections | 26 |

The regression testing also covered:
- Registration and login.
- Chat.
- Category recommendations.
- Like/Skip.
- My Liked Songs.
- Listening History.
- Dashboard.
- Playlist creation and management.

The recommendation algorithm remained unchanged.

**Outcome:** MusicAI now has a foundation for recommendation evaluation and interaction-aware learning.

---

# 6. Current Technical Architecture

The application currently contains the following major components.

## Backend

| File / Component | Responsibility |
|---|---|
| `app.py` | Flask routes and application workflow |
| `database/database.py` | SQLite connections, queries and database initialization |
| `recommender/recommender.py` | Recommendation scoring and selection |
| `chatbot/chatbot.py` | Natural-language music request analysis |
| `seed_songs.py` | Initial song catalogue population |

## Frontend

| Component | Responsibility |
|---|---|
| `chat.html` | Conversational recommendation interface |
| `liked_songs.html` | Liked songs |
| `listening_history.html` | Interaction history |
| `dashboard.html` | Music analytics |
| `playlists.html` | Playlist overview |
| `playlist_detail.html` | Individual playlist contents |
| `style.css` | Application styling |
| JavaScript | Chat, recommendation and interaction handling |

## Database

| Table | Purpose |
|---|---|
| `users` | User accounts |
| `music_categories` | Music eras/categories |
| `songs` | Music catalogue |
| `user_history` | Like/Skip interaction history |
| `playlists` | User playlists |
| `playlist_songs` | Current playlist membership |
| `recommendation_requests` | Recommendation request records |
| `recommendation_impressions` | Songs displayed in recommendations |

---

# 7. Current Development Status

| Development area | Status |
|---|---|
| Flask application | Completed |
| User authentication | Implemented |
| Music catalogue | Implemented |
| Category-based recommendations | Implemented |
| Conversational chatbot | Implemented |
| YouTube integration | Implemented |
| Like/Skip | Implemented |
| Personalized content-based recommendations | Implemented |
| My Liked Songs | Implemented |
| Listening History | Implemented |
| Music Dashboard | Implemented |
| Playlist management | Implemented |
| Security and integration cleanup | Reported complete |
| Recommendation audit | Completed |
| Recommendation request tracking | Implemented |
| Recommendation impression tracking | Implemented |
| Interaction-impression association | Implemented |
| Stage 2 improved scoring | Awaiting implementation |
| MMR and exploration | Planned |
| Collaborative filtering | Deferred |

---

# 8. Remaining Development Roadmap

## Stage 2 – Improved Content-Based Recommendation Engine

Priority: Current next milestone.

Proposed interaction weights:

| Interaction | Initial weight |
|---|---:|
| Playlist addition | +1.5 |
| Like | +1.0 |
| Skip | -0.4 |
| Unlike | -1.0 |

Proposed recency decay:

`weight = 2^(-age_in_days / 60)`

Other improvements:
- Smoothed normalized preference scores.
- Genre and mood preference learning.
- Artist preference learning.
- Era and release-year preference learning.
- Inverse-frequency attribute weighting.
- Cold-start handling.

The existing recommender should remain available as the baseline.

## Stage 3 – Recommendation Quality and Diversity

Planned improvements:

- MMR-based recommendation ranking.
- Artist diversity.
- Controlled exploration.
- Catalogue coverage.
- Novelty.
- Era balancing.

## Stage 4 – Recommendation Evaluation

Planned metrics:

- Precision@K
- Recall@K
- Hit Rate@K
- NDCG@K
- MRR
- Intra-list diversity
- Catalogue coverage
- Novelty

Comparisons:
1. Random recommendation baseline.
2. Most-popular recommendation baseline.
3. Original content-based algorithm.
4. Improved content-based algorithm.

The current dataset is too small for statistically meaningful performance claims.

## Stage 5 – Collaborative Filtering

To be implemented when sufficient user-interaction data is available.

Planned techniques:
- User-item interaction matrix.
- Item-item cosine similarity.
- Similar-song recommendations.
- Hybrid recommendation scoring.

Proposed hybrid structure:

`Final Score = (1 - λ) × Content Score + λ × Collaborative Score`

The collaborative contribution should increase as reliable interaction data becomes available.

---

# 9. Known Limitations and Research Considerations

1. The music catalogue is currently small and heavily Bollywood-oriented.
2. Genre and mood labels require further refinement.
3. Playlist membership records current state, not every historical addition.
4. Actual song playback is not yet equivalent to a recorded like or skip.
5. The number of users and interactions is currently insufficient for reliable statistical evaluation.
6. Collaborative filtering should not be introduced prematurely.
7. Recommendation impressions should be retained to distinguish displayed, liked, skipped and unseen songs.
8. Historical interactions should be handled carefully to avoid double-counting.

A future append-only playlist addition event table may be useful if historical playlist-addition analysis is required.

---

# 10. Overall Project Achievement

MusicAI has progressed through three broad development phases:

### Phase I – Application Development
Built the Flask application, music database, authentication, chatbot and initial recommendation engine.

### Phase II – User Personalization and Experience
Implemented interaction tracking, liked songs, listening history, analytics dashboard and playlist management.

### Phase III – Recommendation Research Infrastructure
Audited the original recommendation algorithm, identified ranking limitations, introduced recommendation request/impression tracking and linked user interactions to displayed recommendations.

The project is now transitioning from a functional music recommendation application into a data-driven recommendation-system research project.

**Current milestone: Version 7 – Recommendation Impression Tracking completed.**

**Next milestone: Stage 2 – Improved Content-Based Recommendation Scoring.**
