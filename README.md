# Crossroads — Season 3 player (GitHub Pages)

A shareable web player for the Season 3 episodes of Crossroads so far.
The page lives in this folder; the audio files stay in the Season 2
deploy folder (`crossroads-season-2` repo) and are loaded by absolute URL,
so no MP3s are duplicated. This is the no-Spotify route for Hanna's mom,
who doesn't use Spotify.

Season 3 starts with Episode 63, "The Sister I Almost Lost" (the Season 3 Special, Poppy, 2026-11-28, 50:27), and
Episode 64, "The Field Trip" (Florence, 2026-11-28, 19:40), and Episode 65,
"The Welcome Party" (Florence, 2026-11-29, 12:03; v5 QC PASS 2026-11-30 — both v4
crackle lines fixed, one marginal watch item "Oh, okay." @03:28), and Episode 66,
"The For Sale Sign" (Florence, 2026-11-30, 26:41; v3 QC PASS 2026-11-30 — both v2
crackle lines fixed, "It makes sense that you're grieving that." @07:04 and
"That's something." @22:52; v3 also drops v2's doubled sign-off). Season 2
ended at Episode 62 (Hanna, 2026-11-28: all episodes after the Special
are Season 3).

## What's in this folder

- `index.html` — the player page (episode list, Play All, seek, back-to-back
  auto-advance, remembers where you stopped). Adapted from the tested
  Season 2 player; JS syntax checked. Resume position is saved under the
  `crossroads-s3` localStorage key, separate from the other players.
- `cover.jpg` — the show cover art (800 px), copied from Season 2.

## How to publish it (GitHub Pages)

Repo `crossroads-season-3` on the CrossroadsAdventist account
(`gh repo create CrossroadsAdventist/crossroads-season-3 --public`,
push `main`, then Settings → Pages → Branch `main`, `/ (root)`).
Live at: `https://crossroadsadventist.github.io/crossroads-season-3/`

Test before sharing: Episode 63 plays, seeking works, Episode 63
auto-advances to Episode 64, and the page opens on a phone with no
sign-in — the same checks that passed for Seasons 1 and 2.

## Continuous mode (Keep playing with screen off)

The "Keep playing with screen off" button plays the ~2-hour chunk
recordings from the
[`crossroads-continuous`](https://github.com/CrossroadsAdventist/crossroads-continuous)
repo. This page embeds only the two chunks that hold Season 3 episodes
so far — part 9 [60, 61, 62, 63] and part 10 [64] — relabelled season
`s3`, so Play All jumps straight into Ep63 at 4205.94 s of part 9.
NOTE for future chunks: the poller only picks up chunks whose `season`
is `s3`, so when the next Season 3 chunk is built in the continuous
repo it must be marked season `s3` (the builder currently marks
everything Season 2). Do NOT rebuild part 9 / part 10 — they are shared
with the Season 2 page's chunk mode and the combined player.

## Updating it later

To add a future Season 3 episode, finish the episode in the
`crossroads-season-2` deploy folder first (that repo stays the single
home of the MP3s — drop the master there and add its entry to the
Season 2 repo's file list, but NOT to its player EPISODES list), then
add its entry to the EPISODES list in this folder's `index.html` with
the audio as an absolute URL to the Season 2 Pages site, regenerate
`episodes.json` (`python3 gen_episodes_json.py player-deploy-s3`),
commit and push. Then rebuild the Season 3 continuous chunk (see the
rebuild rule in the `crossroads-continuous` repo README — only the last
chunk is rebuilt, append-only) and re-run `build_combined.py` for the
All-Episodes page.

## Other places to listen

- Spotify: https://open.spotify.com/show/4kSRaNLoz4u34nFCMUw7KV
  (Episode 63: https://open.spotify.com/episode/1TPwBieFaL6EMPHiGfsHPv ;
   Episode 64: https://open.spotify.com/episode/1rLBC8rPpS2tKVZ0y4YxBH)
- Google Drive folder (full-quality files):
  https://drive.google.com/drive/folders/1zNoCW9XyDUiQQUxf0HjsmCOz8lzkna_N
- Season 1 player (Episodes 1–21):
  https://crossroadsadventist.github.io/crossroads-season-1/
- Season 2 player (Episodes 22–62):
  https://crossroadsadventist.github.io/crossroads-season-2/
- All Episodes player (Episodes 1–66):
  https://crossroadsadventist.github.io/crossroads/
