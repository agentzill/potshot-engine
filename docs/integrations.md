# Integrations

potshot-engine has one integration: the inbound pick request from potshot-web.

SoundCloud is not an integration of this repository. Login, playlist reads, and playback all live in [potshot-web](https://github.com/agentzill/potshot-web). This service never calls `api.soundcloud.com` on a listener's behalf, and it never stores a SoundCloud access token.

## Caller

| | |
| --- | --- |
| Who | potshot-web only |
| From | potshot.music |
| To | potshot.ai |
| Purpose | Ask for the next track |

No other client is in the design.

## Request

`POST /v1/next`

```json
{
  "sessionId": "string",
  "tracks": [
    {
      "soundcloudUrl": "https://soundcloud.com/artist/track",
      "title": "optional",
      "artist": "optional"
    }
  ],
  "lastTrackUrl": "https://soundcloud.com/artist/previous",
  "signal": "played"
}
```

| Field | Required | Rule |
| --- | --- | --- |
| `sessionId` | yes | One listening stretch. The engine uses it to stay coherent across picks. |
| `tracks` | yes | The only set the engine may pick from. Each entry needs `soundcloudUrl`. Empty is an error. |
| `lastTrackUrl` | no | The track that just played. The engine does not hand it straight back when another URL is available. |
| `signal` | no | `played`, `skipped`, or `liked`. Absent on the first pick. The first version may ignore it. |

`tracks` is the catalog. potshot-web builds it from the listener's SoundCloud playlists and sends it here. This repository does not fetch playlists.

## Response

```json
{
  "decisionId": "string",
  "track": {
    "soundcloudUrl": "https://soundcloud.com/artist/track",
    "title": "string",
    "artist": "string"
  }
}
```

`track.soundcloudUrl` must be one of the `soundcloudUrl` values in the request. The player loads that URL and nothing else.

## Errors

| Case | Meaning |
| --- | --- |
| No `tracks`, or none of them have a SoundCloud URL | No valid pick. Do not invent a URL. |
| Every supplied URL is the `lastTrackUrl` | No valid next pick. |
| Caller is not potshot-web | Reject. |

## What this integration is not

- It is not a SoundCloud OAuth flow. The authorization-code grant, the refresh token, and `POST /disconnect` belong to potshot-web.
- It is not playback. The SoundCloud widget never talks to this service.
- It is not a catalog search. The engine does not browse SoundCloud for tracks the listener did not already have in the supplied playlists.
