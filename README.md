<img src="https://kometa.wiki/en/nightly/assets/images/icons/logo-full.png" alt="Kometa" width="500">

# Kometa Configuration

[![Kometa](https://img.shields.io/badge/Kometa-Nightly-blue?style=flat-square&logo=docker)](https://github.com/Kometa-Team/Kometa)
[![Plex](https://img.shields.io/badge/Plex-Ready-orange?style=flat-square&logo=plex)](https://plex.tv)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

A curated and battle-tested [Kometa](https://github.com/Kometa-Team/Kometa) (formerly *Plex Meta Manager*) configuration for organizing, decorating, and managing Plex Movie and TV Show libraries.

---

## Highlights

- **Smart & Dynamic Collections**: Curated studio hubs (Marvel, Disney, A24), franchise timelines, decade retrospectives, and rating charts (MDBList, IMDb).
- **Overlays**: Status ribbons and banners for movies and TV series (Upcoming, Returning, New Episode, Season Finale, Recently Added) powered by custom typography and [UMTK / TSSK](https://github.com/netplexflix/Upcoming-Movies-TV-Shows-for-Kometa).
- **Custom Multi-Part TV Structures**: Dedicated metadata definitions for complex episode/season hierarchies (e.g., `money_heist.yml`).
- **Artwork & Poster Management**: Integrated with [MediUX](https://mediux.pro/) and [AURA](https://github.com/mediux-team/AURA) for automated high-res poster syncing.
- **Cross-Library Playlists**: Pre-configured cross-media playlists across Movies and TV Shows.

---

## Quick Start / Setup

### 1. Clone the repository
```bash
git clone https://github.com/itsFelixH/kometa-config.git
cd kometa-config
```

### 2. Create your `config.yml`
Copy the included template:
```bash
cp config.yml.template config.yml
```

Edit `config.yml` with your own credentials:
- **Plex**: `url` and `token` ([How to find your Plex token](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/))
- **TMDb**: `apikey` (Free from [TheMovieDatabase](https://www.themoviedb.org/settings/api))
- **MDBList**: `apikey` (Free from [MDBList](https://mdblist.com/preferences/))
- **GitHub**: `token` (Optional, prevents GitHub API rate limits)

### 3. Verify Library Names
Open `config.yml` and ensure the library names under `libraries:` match your Plex server (defaults are `Movies` and `TV Shows`).

### 4. Run Kometa
Mount the repository folder into your Kometa container as `/config`:

```yaml
# docker-compose.yml example
services:
  kometa:
    image: kometateam/kometa:nightly
    container_name: kometa
    environment:
      - TZ=Europe/Berlin
      # Two runs per day: 05:00 full reconcile, 16:30 scoped (see Run Schedule below)
      - KOMETA_TIMES=05:00,16:30
    volumes:
      - /path/to/kometa-config:/config:rw
    restart: unless-stopped
```

To run a one-time execution:
```bash
docker run --rm -it -v "$(pwd):/config" kometateam/kometa:nightly --run
```

---

## Run Schedule & Library Modes

`KOMETA_TIMES` starts Kometa twice a day; the per-library `schedule` list decides **what** each of those runs processes. Library schedule modes are evaluated top-down and **the first matching entry wins** — if nothing matches, the whole library is skipped, so every list ends with a `daily -> full` catch-all.

| Run (TZ=Europe/Berlin) | Library mode | What it does |
|---|---|---|
| 05:00 | `full` (fallback) | Everything: sync-collection pruning, list rebuilds, badge expiry, out-of-scope overlay removal |
| 16:30 (`hourly(16)`) | `added(1d)` | Only items added in the last day (in a show library also shows with a new episode) — same-evening badges for media that landed during the day |

```yaml
  Movies:
    schedule:
      - schedule: hourly(16)
        mode: added(1d)
      - schedule: daily
        mode: full
```

> [!IMPORTANT]
> Scoped runs are **not** a replacement for the full run. `should_sync_collection()` returns false whenever a scope is active, so collection members are never removed, collection item order is not re-sorted, and out-of-scope items receive no overlay work at all (a `RECENTLY ADDED` badge therefore only disappears on the 05:00 run). Keep the `full` run daily.

- `--mode` / `KOMETA_MODE` overrides the configured mode for a single run, `--ignore-schedules` forces `full`.
- Because a manual `-r` run between 16:00 and 16:59 hits the `hourly(16)` entry, use `-r -is` (or `-r --mode full`) when you want a complete reconcile by hand.
- The 16:30 run reads the UMTK/TSSK YMLs that UMTK regenerates at 16:00 (and `fix-umtk-overlays.sh` sanitises at 16:05). Without that second UMTK pass the per-title files — `TSSK_TV_UPCOMING_EPISODE_OVERLAYS.yml`, `UMTK_MOVIES_UPCOMING_OVERLAYS.yml`, the `Coming Soon` labels — would still describe last night's Radarr/Sonarr state, so an episode that downloaded during the day keeps yesterday's `NEXT EPISODE <day>` badge. Only the `added: 14` overlays (`RECENTLY ADDED`) are evaluated live per run and never need UMTK.

---

## Repository Structure

```
├── config.yml.template     # Ready-to-use sanitized configuration template
├── movies.yml              # Movie collection rules, smart filters & rating charts
├── tv.yml                  # TV show collections, networks & franchise definitions
├── playlists.yml           # Cross-library playlists
├── overlays/
│   ├── recently-added-movies.yml  # RECENTLY ADDED badge for movies (14-day window)
│   └── recently-added-tv.yml      # RECENTLY ADDED badge for TV late imports (14-day window)
├── fonts/                  # Custom typography for overlay badges
│   ├── Avenir_95_Black.ttf
│   └── Juventus-Fans-Bold.ttf
└── metadata/
    ├── movies.yml          # Custom movie poster and metadata overrides
    └── tv/
        └── money_heist.yml # Special multi-part episode ordering & title mappings
```

---

## Collection Rules & Features

### Movies (`movies.yml`)
- **Studio & Network**: Disney, Pixar, Marvel, DC, Studio Ghibli, DreamWorks, A24, etc.
- **Streaming Hubs**: `Disney+` is a `smart_filter` over the two Disney studio tags. `Netflix` cannot be — Plex stores a movie production company (not its streaming platform) in `studio`, so only 1 of 456 films carried `studio: Netflix` while 85 are on Netflix DE. It is built with `tmdb_discover` (`with_watch_providers: 8`, `watch_region: DE`, `limit: 3000` = the full result set; ~14 min, Sunday-only schedule).
- **Genre Gotcha**: comma-separated genres inside `all:` are ANDed by Plex — `genre: Science Fiction, Thriller, Mystery` matched 3 of 456 films (0 once `unplayed` + `audience_rating.gte` were applied), so `Mind-Bending` wraps them in `any:` for a union (17 films).
- **Franchises**: enabled only for series with **more than 7 owned movies** — MCU (39), DC Universe (13, DCEU + new DCU), Fast & Furious (11), Star Wars (11 incl. Rogue One/Solo), Wizarding World (11, Potter + Beasts), Mission: Impossible (8). Franchises keep no `visible_*` keys, so they surface in the library's Collections grid and never touch the Home hub band. Smaller series (Jurassic Park 7, Die Hard/Indiana Jones/Bond/Transformers 5) stay commented out until the library grows.
- **Decades**: 80s, 90s, 2000s, 2010s, 2020s smart collections.
- **Dynamic Charts**: Top rated, award winners, and trending lists via MDBList & IMDb.

### TV Shows (`tv.yml`)
- **Networks & Streaming Hubs**: Netflix, HBO, Apple TV+, Disney+, Amazon Prime, Hulu, BBC, etc.
- **Genre & Category Hubs**: Anime, Miniseries, Documentaries, Reality.
- **Franchises**: Star Wars, Marvel, Star Trek, Doctor Who.
- **Status Hubs**: Returning Series, In Production, Ended.

### Recently Added Badges (`overlays/recently-added-tv.yml` + `overlays/recently-added-movies.yml`)
Both libraries share one rule - `plex_all: true` with `filters: {added: 14, label.not: Coming Soon}`, a `#EB3233` backdrop (950x90, bottom, offset 20) and white 70pt `text(RECENTLY ADDED)`.
- **TV Shows, two writers, one bar**: `overlays/recently-added-tv.yml` (weight 22, groups `TSSK_backdrop` / `TSSK_text`) badges **late imports** - a show whose files landed in Plex within the last 14 days although it premiered long before, the case no Sonarr-side rule can see. UMTK's `UMTK_TV_NEW_SHOWS_OVERLAYS.yml` (weight 23, `recent_days_new_show` = 14 d) badges **premieres** (S01E01 aired and downloaded inside the window). Both share their group, so a show matching both still carries a single bar (UMTK wins on weight). TSSK's Plex-driven twin `TSSK_TV_NEW_SHOW_OVERLAYS.yml` (weight 25) matched 0 items on this stack and was retired 2027-01-02 (`process_new_shows: false` in UMTK's `tssk_config.yml`).
- **Placeholders keep their frame**: UMTK pre-creates placeholder shows weeks before airing and labels them `Coming Soon`, which `label.not` excludes. The `UMTK_TV_UPCOMING_SHOWS` `PREMIERES <date>` frame sits at weight 100 in the same groups, so even a placeholder whose label has not synced yet outranks the weight-22 badge.
- **Movies**: UMTK has no movie equivalent, so `overlays/recently-added-movies.yml` defines the same badge locally - weight 50 against UMTK's 100/300 coming-soon frames.
- **Coming Soon wins**: items still carrying the UMTK `Coming Soon` label (movies such as *Avengers: Doomsday*, *Dune: Part Three*) keep their red `COMING SOON` / `EXPECTED <date>` frame, and TV placeholders keep their `PREMIERES <date>` frame. Each library shares its overlay groups (`UMTK_backdrop` / `UMTK_text` for movies, `TSSK_backdrop` / `TSSK_text` for TV), so an item can never carry two banners.
- **Self-cleaning**: overlays are re-evaluated on every run, so the badge disappears once an item ages out of the window or loses the label - an item that still matches another overlay is re-rendered without it (`Overlay Removed: <name>`), and an item that matches nothing is restored from its backup poster by the `Removing Overlays for the ... Library` pass, which picks up every `Overlay`-labelled item outside the current match set (verified on *Blade Runner 2099*: badged with a 45-day window, clean again at 14 days). Keep the 14-day value in step with `recent_days_new_show` in the UMTK `config/config.yml`. Note that the 16:30 run is scoped to `added(1d)`, so an expiring badge is cleared by the next 05:00 `full` run, not in the evening.
- **Apply immediately**: `docker exec kometa python3 kometa.py -c /config/config.yml --run --overlays-only --run-libraries Movies --no-countdown` (use `--run-libraries "TV Shows"` for the TV badge)

### Overlay Re-Composition (`reset_overlays: [plex]`)
AURA and Kometa write the **same** poster. AURA applies its MediUX artwork on every download job and again in its daily 04:11 `Refresh Media Items and Collections`; that silently replaces the poster Kometa composited, while Kometa keeps logging `Overlay Update Not Needed` — its re-render check (`overlay_change_reason()` in `modules/overlays.py`) compares only the overlay definitions/text, the `Overlay` label and local assets, never the poster itself. A clobbered badge therefore stayed missing until UMTK next changed its date text (observed on *Dune: Part Three* and *The Beekeeper 2*, 2 of the 6 UMTK movie placeholders).

Both libraries declare:

```yaml
    reset_overlays: [plex]
```

`plex` makes Kometa re-download the poster currently selected in Plex and compose the overlays on top of it. Kometa's own overlay uploads carry an EXIF `overlay` tag and are skipped by `item_posters()`, so the base is always AURA's latest artwork. Cost: one poster upload per overlay-managed item per run (79 items — 6 movies + 73 TV shows — at 05:00 and 16:30; the movie pass took 8 s).

| Setting | Base poster used |
|---|---|
| `reset_overlays: [plex]` | the live Plex poster, i.e. AURA's latest artwork — **in use** |
| `reset_overlays: [tmdb]` | the TMDb poster, discarding AURA's artwork |
| `reapply_overlays: true` | Kometa's saved base poster, stale once AURA re-applies |

- **Apply immediately**: `docker exec kometa python3 kometa.py -c /config/config.yml --run --overlays-only --run-libraries Movies --no-countdown`
- **AURA-side alternative** (not used): put the UMTK placeholders on AURA's ignore list so AURA never sets a poster for them.

---

## Complementary Tools

- [Kometa Official Documentation](https://kometa.wiki/) — Official wiki & reference guide
- [UMTK / TSSK](https://github.com/netplexflix/Upcoming-Movies-TV-Shows-for-Kometa) — Upcoming media placeholders & status overlays
- [AURA](https://github.com/mediux-team/AURA) — Automated MediUX artwork management
- [ImageMaid](https://github.com/Kometa-Team/ImageMaid) — Automated Plex metadata image cleaner and database optimization

---

## License

Distributed under the MIT License.
