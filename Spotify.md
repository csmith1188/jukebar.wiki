# Spotify in Jukebar

Jukebar uses the Spotify Web API for search, queue control, and playback state synchronization.

## User Features

- Search Spotify tracks and queue them with Digipog-backed purchase flow
- View currently playing track and upcoming queue in real time
- Buy skip shields for queued songs to block incoming skip attempts
- See recently queued history (with album art) and clear personal history
- Queue from teacher-allowed Spotify playlists with automatic quote/cost handling
- Queue from custom playlists created in the app

## Queue and Playback Behavior

- Queue state is synchronized over Socket.IO for all connected clients.
- Skip actions can be blocked by active shields; blocked attempts consume one shield.
- Internal queue endpoints and state reconciliation keep app state aligned with Spotify playback.
- Teacher/owner users can perform elevated queue operations.

## Playlist Integrations

- **Teacher Playlist Allowlist:** teachers can allow/disallow Spotify playlists for class use.
- **Allowed Playlist Quote:** queue price is computed from playlist track count.
- **Custom Playlists:** class-scoped user playlists support create, add song, remove song, and queue.

## Access and Reliability

- Spotify endpoints are protected by session/auth checks.
- Teacher tools and diagnostics are restricted to permission `>= 4` or owner.
- Dedicated diagnostics endpoints help verify Spotify API health and playback readiness.