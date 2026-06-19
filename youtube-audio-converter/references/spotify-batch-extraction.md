# Spotify Batch Extraction via SpotifyClient

## When to use this pattern

When the user asks to extract a large number of tracks (50+) from Spotify —
liked songs, playlists, albums — prefer calling SpotifyClient directly from
execute_code rather than routing through `hermes chat -q`.

## Why

`hermes chat -q` spawns a full agent session per call, and the LLM formats
the output as prose + markdown that you then have to parse. For paginated
APIs (50 items per page), this means N agent calls with N LLM responses to
parse.

Direct SpotifyClient calls:
- Run in ~3 seconds for 736 tracks (15 API pages)
- Return structured JSON — no parsing needed
- Avoid token consumption on intermediate LLM calls

## How

```python
import sys
sys.path.insert(0, "/Users/kim/.hermes/hermes-agent")

from plugins.spotify.client import SpotifyClient

client = SpotifyClient()
all_tracks = []
offset = 0
limit = 50

while True:
    data = client.get_saved_tracks(limit=limit, offset=offset)
    items = data.get("items", [])
    if not items:
        break
    for item in items:
        track = item.get("track", {})
        if not track:
            continue
        artists = ", ".join(a.get("name", "") for a in track.get("artists", []))
        all_tracks.append({
            "title": track.get("name", ""),
            "artist": artists,
            "album": track.get("album", {}).get("name", ""),
            "duration_ms": track.get("duration_ms"),
            "spotify_id": track.get("id", ""),
            "spotify_uri": track.get("uri", ""),
        })
    offset += limit
    total = data.get("total", 0)
    if len(all_tracks) >= total:
        break

import json
with open("/Users/kim/liked_tracks.json", "w", encoding="utf-8") as f:
    json.dump(all_tracks, f, ensure_ascii=False, indent=2)
```

## Other SpotifyClient methods

- `client.get_playlist(playlist_id=id, market=None)` — full playlist with tracks
- `client.get_album_tracks(album_id=id, limit=50, offset=0)` — album tracks
- `client.get_my_playlists(limit=50, offset=0)` — user's playlists
- `client.search(query=q, search_types=["track"], limit=50)` — catalog search

## Auth prerequisite

Spotify must be authenticated first:
```bash
hermes auth spotify login --client-id <your_client_id>
```

The interactive `hermes auth spotify` (without subcommand) requires PTY and
fails in non-interactive terminal calls. Always use `login --client-id`.

## Path note

The SpotifyClient source lives at:
`~/.hermes/hermes-agent/plugins/spotify/client.py`

The import path depends on the Hermes install location. Check with:
```bash
ls ~/.hermes/hermes-agent/plugins/spotify/client.py
```