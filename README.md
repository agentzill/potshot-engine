# potshot-engine

The recommendation engine for Potshot. It decides the next track and returns one pick. It never plays audio.

Public name: [potshot.ai](https://potshot.ai). Listeners do not play music here.

Sibling repository: [potshot-web](https://github.com/agentzill/potshot-web), the player at [potshot.music](https://potshot.music).

Status: design. This repository has no application code yet.

## Job

- Choose one track.
- Choose only from the SoundCloud track URLs that potshot-web supplies, taken from the listener's connected playlists.
- Return that choice as one pick.
- Own the model that makes the choice. The model can be replaced later without changing potshot-web.

## It does not

- Log into SoundCloud, or hold a listener's SoundCloud token.
- Pull playlists.
- Embed SoundCloud or stream audio.
- Hand the player a list of candidates. It returns one pick.

## Planned parts

Nothing here is built yet. These are the parts the repository is reserved for.

- **catalog.** The allowed set for this listener, supplied by potshot-web. Every entry needs a SoundCloud URL. A track without one cannot be picked.
- **decide.** Turns a request into one pick. This is the only place a recommendation model is called.
- **api.** The only public surface, served at potshot.ai. potshot-web is the only caller.

## The contract

The only thing that crosses from the player is a request for the next pick. The SoundCloud access token never crosses.

The request carries:

- the track URLs from the connected playlists
- a session id
- the track that just played, when there is one
- an optional signal: `played`, `skipped`, or `liked`

The response is one pick:

- `soundcloudUrl`, required, and it must be one of the URLs in the request
- `title`
- `artist`
- `decisionId`, so a later signal can refer to this pick

A response without a SoundCloud URL is invalid. The player does not see runner-up tracks.

The request and response shapes are in [docs/integrations.md](docs/integrations.md).

## Still open

- Which recommendation model sits inside `decide`.
- Whether the first version ignores `skipped` and `liked`. The field is reserved either way.
- Language, framework, and hosting.
