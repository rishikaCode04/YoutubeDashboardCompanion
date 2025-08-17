# YouTube Companion Dashboard

A full-stack mini-dashboard to manage one of your uploaded (unlisted) YouTube videos. Upload your video to YouTube **manually (not via API)**, then use this app to:
- View video details
- Add comments and replies
- Update title & description
- Delete your own comment
- Create searchable/taggable notes (stored in DB)
- Capture all event logs

## Tech Stack
- **Backend:** Node.js, Express, googleapis, SQLite (better-sqlite3)
- **Frontend:** React + Vite
- **Auth:** Google OAuth2 (YouTube Data API v3 scopes)

## Quick Start

### 1) Enable APIs & OAuth
- In Google Cloud Console:
  - Create OAuth credentials (Web application).
  - Add Authorized redirect URI: `http://localhost:4000/api/auth/google/callback`
  - Enable **YouTube Data API v3**.
- Create `/server/.env` from `.env.example`.

### 2) Install & Run
```bash
# Terminal 1
cd server
npm install
cp .env.example .env  # then fill values
npm run dev

# Terminal 2
cd client
npm install
npm run dev
```

Open http://localhost:5173

## Environment Variables (server/.env)
- `PORT=4000`
- `CLIENT_ORIGIN=http://localhost:5173`
- `GOOGLE_CLIENT_ID=...`
- `GOOGLE_CLIENT_SECRET=...`
- `GOOGLE_REDIRECT_URI=http://localhost:4000/api/auth/google/callback`
- `GOOGLE_SCOPES=https://www.googleapis.com/auth/youtube.force-ssl https://www.googleapis.com/auth/youtube.readonly`

## API Endpoints

### Auth
- `GET /api/auth/google/start` → Redirect to Google OAuth
- `GET /api/auth/google/callback` → OAuth callback
- `POST /api/auth/logout` → End session
- `GET /api/me` → Current user profile (minimal)

### Video
- `GET /api/video/:videoId` → Fetch details (snippet, statistics, status, contentDetails)
- `PATCH /api/video/:videoId` → Update title and description
  - Body: `{ "title": "New Title", "description": "New description" }`

### Comments
- `GET /api/video/:videoId/comments` → List threads (with replies)
- `POST /api/video/:videoId/comments` → Add **top-level** comment
  - Body: `{ "text": "Nice video!" }`
- `POST /api/video/:videoId/comments/:commentId/replies` → Reply to a comment
  - Body: `{ "text": "Thanks!" }`
- `DELETE /api/comments/:commentId` → Delete a comment

### Notes
- `GET /api/notes?videoId=xxx&q=term&tag=ideas` → List (filter by video, search text, or tag)
- `POST /api/notes` → Create
  - Body: `{ "videoId": "abc123", "content": "Idea...", "tags": ["ideas","script"] }`
- `PATCH /api/notes/:id` → Update (content/tags)
  - Body: `{ "content": "Updated...", "tags": ["newtag"] }`
- `DELETE /api/notes/:id` → Delete

### Event Logs
- `GET /api/logs` → Latest 500 logs for your user

## Database Schema (SQLite)

```
users(
  id TEXT PRIMARY KEY,          -- Google user id
  email TEXT,
  name TEXT,
  picture TEXT,
  access_token TEXT,
  refresh_token TEXT,
  token_expiry INTEGER          -- ms since epoch
)

notes(
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id TEXT,                 -- FK to users.id
  video_id TEXT,
  content TEXT,
  tags TEXT,                    -- comma-separated
  created_at INTEGER,
  updated_at INTEGER
)

event_logs(
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id TEXT,
  action TEXT,
  payload TEXT,                 -- JSON string
  ip TEXT,
  created_at INTEGER
)
```

> All significant actions (auth, fetch/update video, comments CRUD, notes CRUD) are logged to `event_logs`.

## Frontend Overview

- OAuth: button to sign-in via Google (`/api/auth/google/start`).
- Video ID input to select your uploaded video (unlisted or not).
- Display video info (title, description, stats).
- Edit title/description and save.
- Comments panel: list threads, add top-level comment, reply, delete.
- Notes panel: add/edit/delete notes; filter by tag or text query.
- EventLog panel: view recent events.

## Important Notes

- Upload your video to YouTube **manually** first. Then paste its Video ID into the app.
- Ensure the authorized Gmail has access to the video and that scopes include `youtube.force-ssl`.
- Some comment operations may take a few seconds to propagate.

## License
MIT
