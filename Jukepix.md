# JukePix Integration

JukePix connects Jukebar to Formpix using the API, so now-playing data and visual effects can be rendered on the external panels.

## Required Environment Variables

- `JUKEPIX_ENABLED` - enables/disables bridge availability (default: `false`)
- `JUKEPIX_URL` - base URL for JukePix/Formpix API
- `JUKEPIX_API_KEY` - API key used for authenticated requests
- `JUKEPIX_LENGTH` - display/panel length value used by visual rendering

## Runtime Controls

- Teachers can toggle JukePix on/off from the app.
- Status can be checked from dedicated JukePix status endpoints.
- Visual defaults can be read, updated, and reset.
- Per-song and per-artist overrides can be created, updated, removed, and resolved.
- Available sound options for skip/shield behavior are exposed via settings endpoints.

## Configuration Model

JukePix settings are split into:

- **Global defaults** for baseline behavior
- **Overrides** for targeted artist/song customizations

This allows classes to keep a consistent visual baseline while applying custom effects to specific content.

## Troubleshooting

- Confirm `JUKEPIX_ENABLED=true` and valid `JUKEPIX_URL`/`JUKEPIX_API_KEY`.
- Verify teacher permissions when using protected settings controls.
- Use diagnostics/status routes to validate connectivity before testing overrides.