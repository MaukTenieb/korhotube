# KorhoTube

By Mauk Tenieb & Korhogo. Build guide: [MaukTenieb/method](https://github.com/MaukTenieb/method).

KorhoTube lists the videos of a YouTube channel as JSON, with tags, hashtags, chapters, audio tracks, subtitles, dates, views, likes, category.

KorhoTube asks YouTube the way youtube.com itself does: it calls the InnerTube `browse` endpoint, page after page, through the channel's uploads playlist to its end. The RSS feed lists the latest 15 videos and gives their exact publication dates. Older videos keep YouTube's relative date (`3 years ago`).

One file, `korhotube.mjs`, runs in two places: on the command line and as a Cloudflare Worker.

## Command line (Node 18+)

```
node cli.mjs @handle                      # the whole channel, JSON
node cli.mjs @handle --details            # … and every detail of every video
node cli.mjs @handle --details --csv      # the same as CSV
node cli.mjs https://www.youtube.com/channel/UC… --limit 100
node cli.mjs dQw4w9WgXcQ                  # one video in detail
```

## Details per video

KorhoTube reads three sources and uses each one when it answers. `sources` in the output names the sources that answered. KorhoTube fills a field only from a source that answers.

| Source | Answers from | Gives |
|---|---|---|
| InnerTube `next` | anywhere, servers included | `title`, `description`, `date`, `views`, `likes`, `chapters` (YouTube's markers, else the timecodes written in the description; `chaptersFrom` names the origin), `hashtags`, `channel` |
| The watch page's player data | home connections (servers get YouTube's bot check: `playerBlocked`) | `tags`, `category`, exact `published` and `uploaded` dates, `audio` (dubbing: one track per language), `subtitles`, `seconds`, `countries` |
| YouTube Data API (optional key: `YT_KEY`) | anywhere | `tags`, `category`, `language`, `audioLanguage`, `captions` (true/false) |

KorhoTube asks the Data API when the player data stays out of reach and `YT_KEY` contains a key. On a home computer, `node cli.mjs @handle --details` reads InnerTube and the player data. On a server or in the Worker, YouTube refuses the player data; add a free Data API key (`YT_KEY`) to get tags and category back. Audio tracks and subtitle lists come from the player data alone.

## Cloudflare Worker (free plan)

1. dash.cloudflare.com → Workers & Pages → Create → Worker → Deploy, then Edit code.
2. Paste `korhotube.mjs` in place of the sample, then Deploy.
3. Optional: Settings → Variables → `ALLOWED_ORIGINS` = `https://you.github.io` (comma-separated), so only your sites spend your quota; `YT_KEY` = a YouTube Data API key, for tags and category.

```
GET https://korhotube.<you>.workers.dev/?channel=@handle&limit=500
GET https://korhotube.<you>.workers.dev/?video=ID,ID,ID        (40 at most per call)
```

The free plan allows 50 outgoing requests per call. List the channel first, then ask for details in batches of 40.

The Worker sends CORS headers with each answer, so a web page can call it directly. Cloudflare caches the answers at the edge for an hour.

## Output

```json
{
  "channel": { "id": "UC…", "name": "…", "handle": "@…", "url": "https://www.youtube.com/channel/UC…" },
  "count": 244,
  "fetched": "2026-10-10T05:41:00.000Z",
  "videos": [
    { "id": "…", "title": "…", "seconds": 213, "length": "3:33", "info": "1.2K views • 2 years ago",
      "url": "https://www.youtube.com/watch?v=…", "thumb": "https://i.ytimg.com/vi/…/hqdefault.jpg", "published": "2026-09-30T18:00:00+00:00" }
  ]
}
```

## Daily check

`.github/workflows/check.yml` runs KorhoTube against real channels every day and on each push, and writes the result to `check/`. When YouTube changes its pages, the check turns red.

## Limits

- KorhoTube lists public videos only; members-only, private or unlisted videos stay out.
- YouTube changes its internal format from time to time. The parser looks for every video-like object, whatever the renderer, and so copes with most changes.
- Respect YouTube's terms of service and the creators' rights. KorhoTube lists videos and their metadata, and downloads zero video files.

<!-- network:start -->
## Work

- [Katabase](https://mauktenieb.github.io/katabase/) / [Burrows](https://mauktenieb.github.io/burrows/): the presentation of Mauk Tenieb and the Korhogo world: the Korhogo Fauna, aka Hordalék or the Masks, their albums and clips.
- [Insert Koin](https://mauktenieb.github.io/insertkoin/): an arcade cabinet in the browser and the Kaves of the motel (KorhogOS, the TV, the Video Kave, the DVD player).
  - Korong!: air-puck against the eighteen Masks; each Mask plays by its stats and a signature move.
  - Fauna Chess: fairy chess against the Fauna.
  - Faunarratik: a tale built from the sheets of the Masks. Still alpha test.
  - FaunInvaders: the eighteen Masks march and drop bombs, each Mask in its own way.
  - [SkopoRhogo](https://mauktenieb.github.io/insertkoin/skoporhogo/): the Korhogo Fauna live in an isometric motel room.
  - [Kabine](https://mauktenieb.github.io/kabine/) / [KorhoBot](https://mauktenieb.github.io/korhobot/) / [BotRhogo](https://mauktenieb.github.io/botrhogo/): a KorhoBot game; the Korhogo Fauna play it on the arcade cabinet of SkopoRhogo. You pilot a 55 m robot from its cab against giant monsters, inside a city.
  - [Kamera](https://mauktenieb.github.io/insertkoin/kamera/): the camera and sound recorder, with 1,998 looks from 2010s photo apps. [VCR](https://mauktenieb.github.io/insertkoin/vcr/) opens either this camera or the TV of the room, drawn at random.
  - [Musik](https://mauktenieb.github.io/insertkoin/musik/) / [Zene](https://mauktenieb.github.io/insertkoin/zene/): a sequencer of 15 to 21 steps, the Masks as figurines on a walnut bench, a turntable for sound and video.
  - [StudioRhogo](https://mauktenieb.github.io/studio/): a 32-track studio that syncs a film to the music.
- [MiniTale](https://mauktenieb.github.io/3615/): the Minitel of the Korhogo Fauna: messages, Koins, Kurations, the Hall of Kave.

## C7H5N3O6's Workshop

The tools of the work: [method](https://github.com/MaukTenieb/method) (how Insert Koin and its repos get built, prose rules), [curators](https://github.com/MaukTenieb/curators), [Kabine](https://github.com/MaukTenieb/kabine), [StudioRhogo](https://github.com/MaukTenieb/studio), [Detour](https://github.com/MaukTenieb/detour), [RepoRhogo](https://github.com/MaukTenieb/reporhogo), [KorhoTube](https://github.com/MaukTenieb/korhotube), [KorhoName](https://github.com/MaukTenieb/Korhoname), [FaunaTor](https://github.com/MaukTenieb/faunator), [TorView](https://github.com/MaukTenieb/torview).
<!-- network:end -->

Related: [mauktenieb.github.io](https://mauktenieb.github.io/) · [MaukTenieb/method](https://github.com/MaukTenieb/method)

## Rights

Code under MIT, method under CC BY 4.0, Korhogo material reserved; credit Mauk Tenieb & Korhogo. Details: [LICENSE](LICENSE).
