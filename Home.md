Jukebar is a Node.js classroom jukebox that connects Spotify playback, Formbar authentication, and Digipog-based purchases into one shared real-time experience.

## Core Features

- Spotify search and queueing with shared playback state
- Session-based Formbar login and permission-aware access control
- Digipog purchases for songs, skips, skip shields, ban-vote starts, and playlist actions
- Teacher moderation tools (song bans, user bans, transaction review, diagnostics)
- Weekly leaderboard with automatic reset
- Socket.IO updates for queue/playback activity across connected clients
- JukePix bridge for visual displays with global defaults and per-track/artist overrides

## Main User Areas

- `/spotify` (or `/`) - main playback and queue interface
- `/leaderboard` - weekly ranking and reset visibility
- `/teacher` - moderation, bans, playlists, queue history, and settings controls

## Wiki Pages

- [[Spotify]] - how playback, queueing, and protections work
- [[Digipogs]] - payment model and default costs
- [[Jukepix]] - integration and configuration details
