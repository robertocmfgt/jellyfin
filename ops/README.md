# ops/

Written by the Jellyfin deployment script.

Stores lightweight deployment audit artifacts such as:
- deployed.txt
- deployed.json

## CPU use (2026-12-27)

Jellyfin is a rarely used backup to Plex and must stay close to idle.
The daily "Generate Trickplay Images" task was running 11-12 hours a day at
about 6.6 cores. Previews are saved next to the media, but two media mounts
are read-only, so the same titles failed and were redone every day.

**In this repo:** `docker-compose.yml` sets `cpus: 4.0` and `cpu_shares: 256`.

**In Jellyfin's own config** (`/opt/jellyfin/config`, not in Git):

| Setting | Old | New |
|---|---|---|
| Schedule: Generate Trickplay Images | daily 03:00 (default) | none |
| Schedule: Extract Chapter Images | daily 02:00 (default) | none |
| Schedule: Media Segment Scan | every 12 h (default) | none |
| Schedule: Audio Normalization | every 24 h (default) | none |
| `ExtractTrickplayImagesDuringLibraryScan` (Movies, TV Shows, Concerts) | true | false |
| `ExtractChapterImagesDuringLibraryScan` (Movies, TV Shows, Concerts) | true | false |
| `EnableLUFSScan` (Movies, TV Shows, Concerts, Music) | true | false |

"Scan Media Library" stays daily at 12:00 Central.

**Warnings**

- Do not run "Generate Trickplay Images" by hand: it starts the long job again.
- Leave `EnableTrickplayImageExtraction` and `EnableChapterImageExtraction` on.
  In 10.11.11, turning them off makes Jellyfin delete the saved images the next
  time they are refreshed.

**Undo**

1. `docker stop -t 90 jellyfin`
2. From `/opt/jellyfin/backup-20261227-cpu-fix`, copy `libraries/<name>/options.xml`
   back to `/opt/jellyfin/config/data/root/default/<name>/`.
3. In `/opt/jellyfin/config/ScheduledTasks`, delete the four files that contain
   only `[]`. The default schedules then return.
4. Remove `cpus` and `cpu_shares` from `docker-compose.yml`.
5. `docker compose -f docker-compose.yml -f compose.virgo.yml -f compose.grimsleeper.yml up -d --no-deps jellyfin`
