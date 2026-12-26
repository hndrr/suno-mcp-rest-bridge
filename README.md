# Suno MCP → REST API bridge (TypeScript / Hono)

An **unofficial, single-account local** REST adapter for Suno's **official MCP** endpoint at `https://api.suno.com/mcp`. Supports short samples, custom songs, speech, sound effects and loops, library search, audio and MIDI uploads, covers, mashups, extensions, full-song joining, stem separation, MIDI transcription, song settings, status polling and events, audio analysis and questions, downloads, voices, albums, playlists and workspaces. **No unofficial Suno scraper or third-party Suno API is involved.**

The bridge also supports custom music models and Suno Visuals for images, videos, characters and sequences.

- Node.js, TypeScript, Hono, maintained MCP TypeScript SDK v2 (`@modelcontextprotocol/client`)
- `mcp-remote` handles Suno's browser-based OAuth; tokens are **not** the bridge's `API_KEY`
- Your linked Suno account and **Suno credits** are used; this is not the separate Suno Platform REST API
- Generated clip counts follow Suno's defaults. The current MCP schema does **not** expose `clip_count`; the bridge rejects that removed argument
- All examples below work against `127.0.0.1` **after OAuth authorization**; they do **not** require a paid third-party API key

## Upgrade to 0.3.0

Remove `clip_count` from existing requests: it now returns HTTP 400 with migration guidance. Suno chooses the number of generated songs, so a request can consume credits for multiple clips. Keep every returned `clip_ids` entry and wait for all of them with `POST /api/songs/wait`.

Suno tool refusals used to return HTTP 502 in every case. They now return 4xx for the codes listed under [REST endpoints](#rest-endpoints), so update any client that treats only 502 as a Suno error.

## Setup

Use Node.js 22.x (22.24.0+), 24.x (24.24.0+) or 26.x (26.15.0+). For an existing installation, update Node.js on the host and restart the bridge. Run `node --version` in the shell that starts it to verify the update.

```bash
npm install
cp .env.example .env
node -e 'console.log(require("node:crypto").randomBytes(32).toString("hex"))'
```

Replace `API_KEY=replace_with_a_random_key` in `.env` with the generated value. This protects **your REST bridge**; it is *not* a Suno key.

```bash
npm run auth  # opens the browser to authorize Suno; lists available tools
npm run dev   # http://127.0.0.1:8787
```

Open <http://127.0.0.1:8787/> for a JSON API directory; this bridge does not include a browser UI. Use <http://127.0.0.1:8787/health> to check the local server without authentication. Requests to `/api/*` require `Authorization: Bearer YOUR_LOCAL_API_KEY`. Restart `npm run dev` after code changes.

The OAuth credentials are stored locally by `mcp-remote` (typically under `~/.mcp-auth`). **Do not share** that directory or `.env`. Your Suno account must be authorized and have the required permissions. Tools may not be granted on every account / plan.

For the following shell examples, replace `YOUR_LOCAL_API_KEY` with the value from `.env`:

```bash
export BASE=http://127.0.0.1:8787
export API_KEY=YOUR_LOCAL_API_KEY
```

## REST endpoints

| Method | Path | Suno MCP tool | Description |
|---|---|---|---|
| GET | `/` | — | API directory and authentication instructions |
| GET | `/health` | — | Local server health (not an OAuth check) |
| GET | `/preview?ids=ID1,ID2` | — | Web page with a Suno player for each song; no authentication |
| GET | `/api/tools` | tools/list | Discover actual tool names and input schemas |
| GET | `/api/account` | `account-me` | Signed-in user's public profile |
| GET | `/api/account/upgrade` | `account-upgrade` | Link to upgrade the plan or buy credits |
| GET | `/api/usage` | `account-usage` | Plan/credits |
| GET | `/api/audio/costs` | `audio-costs` | Credit costs for audio operations. Takes no query parameters. |
| GET | `/api/models` | `account-usage` | Model labels this account may send as `model` |
| GET | `/api/custom-models` | `custom-models-list` | List custom models for use as `custom_model_id` |
| POST | `/api/songs` | `audio-create` | Generate audio; clip count follows Suno's defaults |
| POST | `/api/samples` | `audio-create` | Generate **15–60s** samples, defaults to **15s** and strict duration |
| POST | `/api/speech` | `speech-create` | Generate speech from a `script` or a `prompt`; always uses the default model |
| POST | `/api/sounds` | `sounds-create` | Generate two sound effects, one-shots or loops |
| POST | `/api/songs/wait` | `audio-wait` | Wait for one `id` or up to twelve `ids` |
| POST | `/api/songs/wait-all` | `audio-wait` | Wait for up to 20 `ids`, repeating until they settle |
| GET | `/api/songs/events?ids=ID1,ID2` | `audio-wait` | Server-Sent Events stream of clip status changes |
| GET | `/api/songs/:id` | `audio-retrieve` | Get clip status / song info |
| PATCH | `/api/songs/:id` | `audio-edit` | Edit `title`, `lyrics`, `caption` or `cover_image_id` |
| PATCH | `/api/songs/:id/settings` | `audio-settings` | Publish/unpublish or change `can_remix` |
| POST | `/api/songs/:id/midi` | `audio-midi` | Start or poll MIDI transcription; may spend credits |
| POST | `/api/songs/:id/stems` | `audio-stems-create` | Start a paid stem split; returns a group ID |
| GET | `/api/songs/:id/stems/:group_id` | `audio-stems-retrieve` | Retrieve the group's stems and both takes |
| GET | `/api/songs/:id/wait?until=playable` | `audio-wait` | Wait up to ~50 seconds until playable or complete |
| GET | `/api/songs/:id/analysis` | `audio-analysis` | Tags, beats, tempo, key and sections; poll until `status` leaves `processing` |
| POST | `/api/songs/:id/listen` | `audio-listen` | Ask a question about a finished clip; returns a listen ID |
| GET | `/api/listens/:id/wait` | `audio-listen-wait` | Wait up to ~50 seconds for the answer, using the listen ID |
| GET | `/api/songs/:id/lyrics-alignment` | `audio-lyrics-alignment` | Timing for each sung word; poll until `status` leaves `processing` |
| POST | `/api/songs/:id/download` | `audio-download` | Get an MP3 or WAV URL; may spend a download credit |
| POST, DELETE | `/api/songs/:id/like` | `audio-like`, `audio-unlike` | Like or unlike a song; POST accepts `{"dislike":true}` for a dislike |
| GET | `/api/library` | `library-list` or `library-search` | List/filter your library; `query=` searches title/style |
| GET | `/api/library/liked` | `library-liked` | Songs you liked |
| GET | `/api/voices` | `voices-list` | List your voices to use as `voice_id` |
| POST | `/api/voices/start` | `voices-start` | Get a suno.com URL where you create a voice |
| GET | `/api/albums` | `albums-list` | List or search albums |
| GET | `/api/albums/:id/songs` | `albums-list-clips` | List an album's songs |
| GET, POST | `/api/playlists` | `playlists-list`, `playlists-create` | List or create playlists |
| GET, POST, DELETE | `/api/playlists/:id/songs` | `playlists-list-clips`, `playlists-add-clips`, `playlists-remove-clips` | List, add or remove a playlist's songs |
| GET, POST | `/api/workspaces` | `workspaces-list`, `workspaces-create` | List or create workspaces |
| PATCH | `/api/workspaces/:id/songs` | `workspaces-update-clips` | Move songs with `add` and `remove`; check `skipped` in the response |
| POST | `/api/uploads/file` | upload create + HTTPS PUT + upload complete | Upload one multipart `file` in a request |
| POST | `/api/uploads/sessions` | `audio-upload-create` | Start an upload session, or process an attached `file` or `files` |
| POST | `/api/uploads/:id/complete` | `audio-upload-complete` | Finalize a manual upload |
| POST | `/api/midi/uploads/sessions` | `midi-upload-create` | Start a signed multipart POST upload, or finish an attached MIDI file |
| POST | `/api/midi/uploads/:id/complete` | `midi-upload-complete` | Validate a manually uploaded MIDI score |
| POST | `/api/songs/:id/cover` | `audio-covers-create` | Cover an existing completed clip |
| POST | `/api/songs/:id/mashup` | `audio-mashups-create` | Blend two completed clips |
| POST | `/api/songs/:id/extend` | `audio-extensions-create` | Extend from `continue_at` seconds |
| POST | `/api/songs/:id/full-song` | `audio-full-song` | Join extension chain; no generation credits for joining |
| GET | `/api/visuals/models` | `visuals-models` | List image and video models |
| GET | `/api/visuals/library` | `visuals-library` | Browse or filter Visuals assets |
| GET | `/api/visuals/show` | `visuals-show` | Inspect visual generations and assets |
| POST | `/api/visuals/wait` | `visuals-wait` | Wait for Visuals results by `ids` |
| POST | `/api/visuals/assets/:id/download` | `visuals-download` | Get download information for an asset |
| GET | `/api/visuals/characters` | `characters-list` | List characters with an optional `presets` filter |
| POST | `/api/visuals/characters/:id/save` | `characters-save` | Save a character |
| POST | `/api/visuals/images` | `image-create` | Generate an image or quote its cost |
| POST | `/api/visuals/videos` | `video-create` | Generate a video or quote its cost |
| POST | `/api/visuals/videos/assemble` | `video-assemble` | Assemble existing clips into a video |
| GET, POST | `/api/visuals/sequences` | `sequence-list`, `sequence-create` | List or create sequences |
| GET, PATCH | `/api/visuals/sequences/:id` | `sequence-get`, `sequence-update` | Read or edit a sequence |
| POST | `/api/visuals/sequences/:id/generate` | `sequence-generate` | Generate sequence keyframes or clips, or quote their cost |
| POST | `/api/visuals/sequences/:id/export` | `sequence-export` | Export a sequence |
| POST | `/api/visuals/uploads/consent` | `visuals-upload-consent` | Record explicit upload decisions |
| POST | `/api/visuals/uploads/sessions` | `visuals-upload-create` | Start a signed upload or process an MCP attachment |
| POST | `/api/visuals/uploads/:id/complete` | `visuals-upload-complete` | Finalize a signed upload |
| POST | `/api/tools/:name/call` | allowlisted tool | Raw arguments for explicitly allowlisted MCP tools |

MCP tool names may use hyphens or underscores; the adapter accepts both. The `ALLOWED_TOOLS` setting governs the **generic endpoint only**: dedicated routes above are available to an authorized caller independently. Inspect `/api/tools` for the list granted to your account.

Text-only MCP responses expose their structured payload or a single decoded JSON payload directly; supplementary guidance prose is intentionally omitted from these JSON responses. When a response includes audio, images or resources, the bridge returns the original `content` array and any `structuredContent` field together so clients can retain every block. These are the [MCP tool result content types](https://modelcontextprotocol.io/specification/2025-06-18/server/tools#tool-result).

When a Suno tool refuses a request, the response body is `{"error":"Suno MCP tool failed","details":...}`, with Suno's own error in `details`. It's usually an object with a `code`, but it can be any JSON value, such as `null`, a string or an array, so check its type before reading `details.code`. The HTTP status follows that code:

| `details.code` | HTTP status |
|---|---|
| `invalid_request` | 400 |
| `insufficient_credits` | 402 |
| `forbidden`, `feature_not_on_plan`, `user_principal_required` | 403 |
| `not_found` | 404 |
| `idempotency_key_reused`, `idempotency_in_progress` | 409 |
| `not_ready` | 422 |
| `rate_limited`, `quota_exceeded`, `concurrency_limit_exceeded` | 429 |
| Any other or missing code, or `details` that isn't an object | 502 |

Connection failures also return 502, without `details`. Suno's MCP errors don't include an HTTP status, so a code missing from this table stays 502 even if Suno's documentation lists a different status for it; check `details.code` in that case.

## 1. Make a short sample (15 seconds)

```bash
curl -sS -X POST "$BASE/api/samples" \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"description":"Bright hi-fi future pop with female vocals", "duration":15, "idempotency_key":"sample-001"}'
```

`duration` may be 15–60 seconds on this route. Defaults are 15 seconds, `duration_strict: true` and `duration_guidance: true`. The number of clips is determined by Suno; `clip_count` is no longer accepted on song, sample, cover, mashup or extension requests (HTTP 400). A single request may generate multiple songs and spend credits for each. **Suno MCP cannot generate a 5–10-second clip directly** through `duration`; generate at least 15 seconds and trim it separately if needed. A strict cap can result in an abrupt ending if the music has not naturally concluded.

Keep every ID in the creation response's `clip_ids` (or its `id` for a single clip), then wait for them together:

```bash
curl -sS -X POST "$BASE/api/songs/wait" \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"ids":["FIRST_CLIP_ID","SECOND_CLIP_ID"], "until":"complete"}'
```

Supply exactly one of `id` or `ids`; `ids` accepts one to twelve clip IDs. Split larger lists into separate requests. `until` defaults to `playable`; `complete` waits for the finished files. The response passes through Suno's `clips` array for a batch; inspect every clip's status and any error. If clips are still pending after about 50 seconds, repeat the wait request. The existing `GET /api/songs/:id/wait` route remains available for a single clip.

IDs are trimmed, and duplicate batch IDs are sent upstream only once. The twelve-ID request limit applies before deduplication.

To customize the prompt instead of description, use `lyrics` and `style`; **do not combine** `description` with `lyrics` or `style`:

```bash
curl -sS -X POST "$BASE/api/samples" \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"lyrics":"[Instrumental]", "style":"bright synth pop, clean guitars", "instrumental":true, "duration":30, "idempotency_key":"sample-002"}'
```

### Max Mode

Set the top-level `max_mode` field to `true` to enable Suno's Max Mode on song, sample, cover, extension or mashup requests. Suno describes this as an option for improving consistency in longer songs and keeping covers closer to the original; **it consumes more credits than standard generation**. See the [official v6 FAQ](https://help.suno.com/en/articles/13924481).

```bash
curl -sS -X POST "$BASE/api/songs" \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"description":"Bright hi-fi pop with consistent female vocals", "max_mode":true, "idempotency_key":"song-max-001"}'
```

The field accepts JSON booleans only. Explicit `false` is forwarded unchanged; omitting it leaves the field out of the Suno request. It is independent of `controls` and does not change the duration or select a model. Availability and credit costs are determined by Suno.

### Variety and multiple references

Song, sample, cover, mashup and extension requests accept `controls.variety`: an integer from **0 (Off), 1 (Normal), 2 (High), 3 (Extra) to 4 (Max)**. It controls how far Suno reinterprets the style tags. Omit it to use Suno's default. Variety does not itself require a paid feature for a suno.com sign-in.

`POST /api/songs` and `/api/samples` also accept up to ten distinct `reference_audio_ids`:

```json
{
  "description": "Chop the vocal hook from Sunrise into a lo-fi beat",
  "reference_audio_ids": ["SOURCE_CLIP_ID"],
  "controls": {"variety": 2},
  "idempotency_key": "remix-001"
}
```

Use `description` to explain the remix, sampling, remastering or stem changes, referring to songs by title. References require Simple mode: no `lyrics`, `style` or `negative_style`, even with `instrumental: true`. The songs must be finished and owned by the signed-in user or available for them to remix. IDs are trimmed and duplicates rejected; permissions are checked by Suno.

## 2. Upload an audio reference

### One-request multipart convenience endpoint

```bash
curl -sS -X POST "$BASE/api/uploads/file" \
  -H "Authorization: Bearer $API_KEY" \
  -F "file=@./reference.wav" -F "title=My reference"
```

**Do not specify `Content-Type` yourself**; curl adds the multipart boundary. The adapter requests an upload session from the MCP, PUTs the raw file bytes directly to Suno's one-hour signed storage URL, and calls the complete tool. The response includes `session_id`, `clip_id` (if Suno provided one) and `result`. Poll `/api/songs/:clip_id` until **`status: complete`** before using it in Cover/Mashup/Extend. `processing` is normal immediately after upload.

Audio size limits and supported formats are controlled by Suno. This local bridge additionally limits multipart requests to `MAX_UPLOAD_MB` (default 32 MiB), buffering that amount in memory. Change `.env` if necessary, but a larger bridge limit doesn't change Suno's limits. For large files, prefer the manual two-step flow below.

### Manual upload, without proxying file bytes through this bridge

```bash
# 1. Starts a session. JSON response contains an id and an expiring upload_url.
curl -sS -X POST "$BASE/api/uploads/sessions" \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"title":"Guitar riff"}'

# 2. PUT the source file to the returned signed URL (do not share it).
curl -T ./reference.wav 'PASTE_UPLOAD_URL_HERE'

# 3. Mark that upload session complete (use its id from step 1).
curl -sS -X POST "$BASE/api/uploads/UPLOAD_SESSION_ID/complete" \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{}'
```

You can also open `upload_page_url` in your browser instead of doing step 2 with curl. The session URLs are valid for **one file and one hour**; if expired, create a new session. Keep these URLs private: they are temporary upload credentials.

### Attached-file metadata

If your client already has an attachment's download URL and file ID, `POST /api/uploads/sessions` also accepts `file: {"download_url":"https://files.example.net/reference.wav","file_id":"ATTACHMENT_ID"}` with optional `file_name` and `mime_type` inside `file`, plus an optional top-level `title`. The bridge checks attachment field types and preserves additional provider metadata; Suno validates whether the attachment can actually be retrieved. Suno retrieves the attachment directly and the bridge returns the processing clip with HTTP 202; no separate PUT or completion call is needed. To attach several files at once, send `files` instead: an array of 1–10 objects of the same shape. It also returns HTTP 202. Without `file` or `files`, the endpoint returns a session with HTTP 201 as above. Use actual attachment metadata, and keep its download URL private. Local files can continue to use `/api/uploads/file`.

## 3. Cover the reference

Use a **completed clip ID** from upload or your Suno library:

```bash
curl -sS -X POST "$BASE/api/songs/SOURCE_CLIP_ID/cover" \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{
    "style":"Bright hi-fi future pop, tight drums",
    "duration":30,
    "controls":{"audio_influence":0.7},
    "idempotency_key":"cover-001"
  }'
```

`audio_influence` (0–1) controls how closely the result follows the reference; it **requires an advanced-controls grant** on your Suno plan. Omit it if the server returns 403. **Important:** Cover does **not** carry over source lyrics: without explicit `lyrics` (or a `voice_id`), it creates an instrumental cover.

An optional `title` (up to 256 characters) is forwarded, matching the current input schema. Suno's tool description still says covers inherit their source title, so whether a supplied title takes effect has not been verified.

## 4. Mash up two completed clips

```bash
curl -sS -X POST "$BASE/api/songs/SOURCE_A/mashup" \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"additional_audio_id":"SOURCE_B", "style":"glossy electronic pop", "duration":30, "idempotency_key":"mashup-001"}'
```

Mashup takes **exactly two** sources. The inputs can be uploaded clips or songs the user is allowed to remix.

## 5. Extend and join

```bash
curl -sS -X POST "$BASE/api/songs/SOURCE_CLIP_ID/extend" \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"continue_at":18.5, "duration":30, "style":"bright indie pop", "idempotency_key":"extend-001"}'
```

`extend` generates **only the continuation**. When complete, join the desired extension chain (the last extension's clip ID):

```bash
curl -sS -X POST "$BASE/api/songs/FINAL_EXTENSION_ID/full-song" \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"idempotency_key":"full-song-001"}'
```

Joining itself doesn't use generation credits. Use the new clip ID from the result to retrieve the merged song.

## 6. Find a reference in your existing Suno library

```bash
curl -sS "$BASE/api/library?limit=10" -H "Authorization: Bearer $API_KEY"
curl -sS "$BASE/api/library?query=Bright&limit=10" -H "Authorization: Bearer $API_KEY"
curl -sS "$BASE/api/library?origin=upload&limit=10" -H "Authorization: Bearer $API_KEY"
curl -sS "$BASE/api/songs/CLIP_ID" -H "Authorization: Bearer $API_KEY"
curl -sS "$BASE/api/songs/CLIP_ID/wait?until=playable" -H "Authorization: Bearer $API_KEY"
```

`library-list` requires Suno OAuth `library:read`, and `library-search` requires `library:search`. Some feature grants (voice, advanced controls, uploads, remixes) depend on your plan / server grants. The Suno MCP is beta, so inspect `/api/tools` if a route fails because the corresponding tool isn't granted.

## 7. Choose a model

```bash
curl -sS "$BASE/api/models" -H "Authorization: Bearer $API_KEY"
```

Send one of the returned labels as `model` when you generate. The bridge checks it first and returns 400 with the allowed labels if this account doesn't hold it, so no credits are spent. If you omit `model`, Suno uses your plan's default, which the MCP doesn't name; set `model` explicitly when results must stay on one model.

Use `GET /api/custom-models` to find custom model IDs. It accepts `collection=own` (default) or `collection=shared`, plus `query`, `cursor` and `limit` (1–100). Send the selected ID as `custom_model_id` in a song, sample, cover, extension or mashup request.

## 8. Generate and wait in one request

Add `?wait=playable` or `?wait=complete` to `/api/songs`, `/api/samples`, `/api/speech`, `/api/sounds`, `/cover`, `/mashup` or `/extend`:

```bash
curl -sS -X POST "$BASE/api/songs?wait=complete&timeout=300" \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"description":"Bright hi-fi future pop", "idempotency_key":"song-001"}'
```

The response has `created` (Suno's creation result), plus `clips`, `pending`, and `timed_out`. It returns 200 when every clip has settled and 202 otherwise. `timeout` is 1–600 seconds and defaults to 300; a wait can overrun it by up to about 50 seconds because a call already in progress is allowed to finish.

Credits are spent once Suno accepts the creation, so a wait that times out or fails doesn't fail the request: it returns 202 with `created` and, if the wait failed, `wait_error`. Keep waiting with the IDs in `pending`. A settled clip can still have failed, so check each clip's `status` and `error`.

## 9. Wait for more than twelve clips

`POST /api/songs/wait-all` takes up to 20 `ids`, an optional `until` and an optional `timeout`, and returns `clips`, `pending` and `timed_out` as above. It splits the IDs into batches of twelve and repeats until they settle. If the wait fails before any clip is read, it returns the upstream error status.

To follow progress instead of holding a request open, use the event stream:

```bash
curl -N "$BASE/api/songs/events?ids=FIRST_CLIP_ID,SECOND_CLIP_ID&until=complete" \
  -H "Authorization: Bearer $API_KEY"
```

| Event | Data | Meaning |
|---|---|---|
| `clip` | The clip object | A clip was first seen or its status changed |
| `done` | `{"pending":[...],"timed_out":false}` | The stream ends: every clip settled, or `timeout` passed |
| `failed` | The error body | The stream ends: a wait call failed |

The stream polls for this connection only. The bridge keeps no job state, so a reconnecting client starts again from each clip's current status. The browser `EventSource` API can't send the `Authorization` header, so use `fetch` from a browser.

## 10. Guard your credits

- `MIN_CREDITS_REMAINING` (`.env`): applies to `/api/songs`, `/api/samples`, `/api/speech`, `/api/sounds`, `/cover`, `/mashup`, `/extend`, `/stems` and `/midi`. Returns 402 instead of generating when the song-credit balance is below this value. It reads the balance before each request and doesn't know what the request will cost, so the balance can still end up below the value. If the balance can't be read, the request is refused with 502. A retry with the same `idempotency_key` is refused too once the balance is too low.
- **`idempotency_key` is always required** by Suno on audio generation, joining (`/full-song`), stem separation, Visual generation/assembly and sequence creation/updates. Send a unique key per logical request and reuse the same key when retrying after a timeout to avoid double charges; missing keys return HTTP 400 before contacting Suno.

## 11. Download a song

```bash
curl -sS -X POST "$BASE/api/songs/CLIP_ID/download" \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"format":"wav"}'
```

If the answer is `requires_credit`, the download would spend a download credit. Repeat the request with `"confirm":true` only after the user approves; the bridge never sends `confirm` on its own. If the answer is `processing`, repeat the request. The bridge returns Suno's URL and doesn't proxy the file. To only listen to a result, use `embed_url` instead, which needs no download credit; see [Listen without download credits](#12-listen-without-download-credits).

## 12. Listen without download credits

Wherever a response has a `song_url`, the bridge adds an `embed_url` for Suno's embeddable player, which plays the song without spending a download credit:

```json
{
  "id": "CLIP_ID",
  "song_url": "https://suno.com/song/CLIP_ID",
  "embed_url": "https://suno.com/embed/CLIP_ID"
}
```

To compare several songs, open `/preview?ids=ID1,ID2` in a browser. It takes up to 20 song IDs and shows a player for each one. `?wait=` and `wait-all` responses, and the `done` event, include this link as `preview_url` for every clip that has an `embed_url`. It's a relative path, so add the bridge's address. `/api/tools/:name/call` returns Suno's raw result, without `embed_url`.

The page has no authentication because a browser navigation can't send the Bearer header. It contains only the IDs from its own URL and never calls Suno, but setting `HOST=0.0.0.0` makes it reachable like the rest of the server.

- **Treat these links as share links.** The embed player opens without signing in, **even for a private song**, so anyone who has the URL or the clip ID can listen.
- **The embed page isn't part of Suno's MCP.** It may change or stop working without notice, and the bridge can't detect that. The rest of the API doesn't depend on it.
- **Wait for `complete` before listening.** `song_url` and `embed_url` appear once a song is `streaming`, but the embed player failed to play both times we tried at that stage, in a signed-out browser, and played once the same song was `complete`. So use `?wait=complete` for a link to open right away, or reopen a `?wait=playable` link after the song completes. Signed-in browsers weren't tested.
- **It's for listening.** To get the file, use `/download`. The bridge doesn't extract audio from the embed page, and the file the player loads isn't a readable MP4: its data is encrypted or obfuscated.

## Ask about audio

Ask about a finished clip's instruments, structure, mix, tempo or key:

```bash
curl -sS -X POST "$BASE/api/songs/CLIP_ID/listen" \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"question":"Describe the instruments. End with a JSON block with bpm and key."}'

curl -sS "$BASE/api/listens/LISTEN_ID/wait" -H "Authorization: Bearer $API_KEY"
```

The POST returns HTTP 202 with a listen ID. Use that returned ID, not the clip ID, in the wait URL. The wait returns HTTP 200 with Suno's status and answer; repeat it if `status` is still `processing`. Answers, including any requested JSON block, remain text in `answer`. This feature consumes no generation credits and requires a suno.com sign-in. Suno permits five unanswered questions at once and 200 questions per UTC day; answers remain readable for one day.

## Generate sound effects and loops

```bash
curl -sS -X POST "$BASE/api/sounds?wait=complete" \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"description":"Boom bap drums", "loop":true, "tempo":90, "key":"Am", "idempotency_key":"drums-001"}'
```

Requires a suno.com sign-in on Pro or higher. Suno generates two clips at one credit each. `description` (1–500 characters) and `idempotency_key` are required; optional fields are `loop`, integer `tempo` (1–300 BPM), `key` and `title`. Keys use sharp notation, e.g. `C#` or `C#m`. Suno chooses the model and duration. The existing credit guards and generation-wait options apply, and every returned `clip_ids` entry is preserved. Without `?wait`, the response is HTTP 202; use the song retrieval and wait routes for each clip.

## Generate from a MIDI score

Start with `POST /api/midi/uploads/sessions` and an empty body or `{}` (HTTP 201). Suno returns `midi_upload_id`, `upload_url` and `upload_fields`. Within ten minutes, **POST multipart/form-data** to that URL, adding every returned `upload_fields` entry before the final `file` field containing your `.mid` or `.midi` file. MIDI uploads use a signed POST, unlike audio uploads' raw PUT. The score must contain notes and be under 256 KB. Keep the URL and fields private: they are temporary credentials.

Then finalize it using that upload's ID:

```bash
curl -sS -X POST "$BASE/api/midi/uploads/MIDI_UPLOAD_ID/complete" \
  -H "Authorization: Bearer $API_KEY"
```

Completion returns HTTP 200. Pass its `midi_upload_id` to `/api/songs` or `/api/samples`:

```bash
curl -sS -X POST "$BASE/api/songs?wait=complete" \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"midi_upload_id":"MIDI_UPLOAD_ID","description":"A synthwave track that plays my melody","idempotency_key":"melody-001"}'
```

The score alone is also sufficient: `description` is optional. MIDI requires Simple mode, so `lyrics`, `style` and `negative_style` are rejected. Suno currently requires `v6-wild` and chooses it when `model` is omitted. An explicit model is checked against the account’s available models; Suno decides whether it supports MIDI, so newly supported models remain usable without a bridge update. A score counts as one reference, leaving room for at most nine `reference_audio_ids`. Credits, idempotency requirements and generation-wait options apply as for other songs. Suno holds MIDI-based songs in `queued` until its copyright check passes, so they do not stream early. On `/api/samples`, the normal 15-second strict-duration defaults are forwarded; whether Suno honors them for a MIDI score has not been verified with a paid generation.

When your client has chat attachment metadata, send `{"file":{"download_url":"…","file_id":"…"}}` to `/api/midi/uploads/sessions`, optionally including `file_name`, `mime_type` and provider metadata inside `file`. Suno uploads and validates it directly; the bridge returns the finished upload with HTTP 200. No separate file transfer or completion call is needed. These MIDI features require a suno.com sign-in.

## Separate stems and transcribe MIDI

```bash
curl -sS -X POST "$BASE/api/songs/CLIP_ID/stems" \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"mode":"two","idempotency_key":"stems-001"}'
```

This returns HTTP 202. Use the returned group's `id` in `GET /api/songs/CLIP_ID/stems/GROUP_ID` until its `status` leaves `pending`. `two` produces two takes of vocals and instrumental (four clips); `twelve` produces two takes of twelve parts (24 clips). `partial` means only some stems succeeded; inspect every stem. Each `audio_id` is an ordinary clip ID. The source must be a finished song in the signed-in user's library; a stem cannot be split again.

Suno currently describes costs of 10 credits for `two` and 50 for `twelve`, charged per successful take. Confirm the desired mode and cost before starting. The bridge applies `MIN_CREDITS_REMAINING` and requires `idempotency_key`; reuse the same key to retry a split safely. Stem groups use their own retrieval route, so `?wait=` is rejected on stem creation. Retrieval does not start another split.

For transcription, repeatedly call `POST /api/songs/CLIP_ID/midi` with an empty body or `{}`. It returns HTTP 200 with `status: processing` while working, `ok` with the MIDI `url` and `instruments` when ready, or `failed` if it could not finish. Suno requires a Studio-enabled Premier plan and currently describes a 10-credit charge for a new transcription, with free retrieval of an existing transcription and no transcription charge for its generative Get Stems clips. Confirm the cost before the first call; inspect `/api/tools` for current requirements. The bridge checks `MIN_CREDITS_REMAINING` on each call. There is no `idempotency_key` input for this tool; Suno caches transcription by clip ID. A still-generating source returns `not_ready` (HTTP 422); wait for completion before retrying.

## Edit song details, cover art and settings

`PATCH /api/songs/CLIP_ID` accepts one or more of `title`, `lyrics`, `caption` and `cover_image_id`. A caption can be up to 500 characters. An empty caption clears the description on the song's suno.com page.

To replace the current image or video cover, choose one of your own ready images from `GET /api/visuals/library`. Send its asset ID (`ast_` followed by a lowercase UUID) as `cover_image_id`. This requires both `library:write` and `visuals` scopes.

```json
{"cover_image_id":"ast_01234567-89ab-4def-8123-456789abcdef"}
```

`PATCH /api/songs/CLIP_ID/settings` takes `visibility` (`public` or `private`), `can_remix` (a JSON boolean), or both. Omitted settings stay unchanged; explicit `false` is preserved. `public` publishes the song for others to find, so send it only when the user asks. These settings require ownership and a suno.com token with `library:write`.

Suno can defer publication of a streaming song: preserve `publish_pending: true` and inspect its returned visibility. It applies `can_remix` first, so if publishing then fails, inspect the error's `details` for a change already made; the bridge does not retry automatically.

## Generate and wait for Visuals

Use `GET /api/visuals/models` for model selection. Image creation, video creation and sequence generation accept `dry_run: true` to return Suno's estimate with HTTP 200. To generate, omit `dry_run` or send `false`. A generation request returns HTTP 202 with Suno's result. Use the returned generation ID as a string in `POST /api/visuals/wait`.

```bash
curl -sS "$BASE/api/visuals/images" \
  -H "Authorization: Bearer $API_KEY" -H 'Content-Type: application/json' \
  -d '{"prompt":"Paper moons over a city","aspect":"16:9","dry_run":true,"idempotency_key":"paper-moons-quote-001"}'

curl -sS "$BASE/api/visuals/images" \
  -H "Authorization: Bearer $API_KEY" -H 'Content-Type: application/json' \
  -d '{"prompt":"Paper moons over a city","aspect":"16:9","idempotency_key":"paper-moons-001"}'

curl -sS "$BASE/api/visuals/wait" \
  -H "Authorization: Bearer $API_KEY" -H 'Content-Type: application/json' \
  -d '{"ids":"GENERATION_ID","view":"summary"}'
```

Video creation and assembly accept `aspect` values `21:9`, `16:9`, `4:3`, `1:1`, `3:4` and `9:16`; image creation and sequences accept only `1:1`, `9:16` and `16:9`. Video creation also accepts `reference_asset_ids`, up to nine distinct asset ID strings.

Only `POST /api/visuals/videos` and `POST /api/visuals/sequences/:id/generate` accept the optional top-level `speed` field. Set it to `"turbo"` or `"standard"`, or omit it to let Suno choose.

Suno requires `idempotency_key` on image/video/sequence generation (including `dry_run: true` quotes), video assembly, and sequence creation/updates. Suno validates the selected Visual model and handles the separate [Visual credit balance](https://help.suno.com/en/articles/14661185).

### Upload an image or video

1. If Suno requests upload consent, send the user's explicit decisions to `POST /api/visuals/uploads/consent`. Use Suno's `consent_key` and `version` and the user's `outcome` in the `decisions` array.
2. Send the file size in bytes and media type to `POST /api/visuals/uploads/sessions`, for example `{"bytes":1024,"content_type":"image/png"}` for a 1024-byte PNG.
3. Follow the returned signed upload instructions to transfer the bytes directly to storage. Then call `POST /api/visuals/uploads/UPLOAD_ID/complete` using the returned session ID.

For an MCP attachment, send `{"file":{"download_url":"ATTACHMENT_URL","file_id":"ATTACHMENT_ID"}}` to the sessions endpoint, or `files` with an array of 1–10 such objects. Suno handles the attachment transfer and the bridge returns HTTP 202 with Suno's result.

## Important limitations and security

1. **Local PoC only.** Listens on `127.0.0.1` by default. Do not turn this into an Internet-facing endpoint merely by setting `HOST=0.0.0.0`. Production use requires HTTPS, strong auth, per-user OAuth, encrypted durable token storage, rate limits/quotas, upload-size and concurrency controls.
2. **Single-request audio uploads are buffered only in RAM** up to `MAX_UPLOAD_MB`; no temp files are written. The endpoint uses an HTTPS PUT and rejects redirects. It never forwards file bytes as the MCP tool JSON body.
3. **Chargeable operations are not automatically retried.** Supply a unique `idempotency_key` to safely repeat the *same* generation request if the upstream request timed out; reusing a key with different parameters will fail.
4. **Generation is asynchronous**: creation returns clip ID(s). Process every returned ID; `/api/songs/wait` accepts batches of up to twelve. Remixes require the source clip's status to be `complete`.
5. This project does not expose waveform editor, 5-second generator, or a server-side MP3 download proxy.

For maintenance instructions, see [MAINTENANCE.md](MAINTENANCE.md).

Official references: [Suno MCP](https://suno.com/mcp) · [Suno MCP FAQ](https://help.suno.com/en/articles/14486145) · [MCP TypeScript SDK v2](https://ts.sdk.modelcontextprotocol.io/v2/) · [mcp-remote](https://github.com/punkpeye/mcp-remote)
