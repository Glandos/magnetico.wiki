I've noticed that magneticod rate of new torrents per second drops slowly over time. Here is my setup:
```
sqlite, 500 leechs, 500 neighbours
```
I have 19M known torrents, so I suspect this was caused by the huge size of this. However, I noticed the same behavior on a completely new VPS, with nearly the same setup:
```
sqlite, 500 leechs, 2000 neighbours
```
The initial rate was far better (around 1 torrent/s), but it slowly decreases anyway.
## Database optimisation
In may of these optimisations, I noticed that magnetico database is made for both **writing** (with magneticod), and **reading** (for magneticow). However, a lot of indexes and triggers are only useful for search torrents.

So I usually have one database used by magneticod that scrapes the DHT, and another one used by `magneticow` for torrent search. I use [magnetico_merge](https://framagit.org/Glandos/magnetico_merge/) to copy new torrents to the search database.

### Stripped files
The goal was to strip the `files` tables whenever known files where already copied. Simple as `DELETE FROM files WHERE torrent_id <= '100882'; VACUUM`.
- **Pros** Simple. Database size is really reduced.
- **Cons** No effect on rate erosion.

### Stripped database
Going further: I removed everything not needed to scrape torrents:
```sql
DROP INDEX modified_on_index;
DROP INDEX readme_index;
DROP TRIGGER torrents_idx_ad_t;
DROP TRIGGER torrents_idx_ai_t;
DROP TRIGGER torrents_idx_au_t;
DROP TRIGGER torrents_modified_on_default_t;

ALTER TABLE files DROP COLUMN content;
ALTER TABLE files DROP COLUMN is_readme;

ALTER TABLE torrents DROP COLUMN modified_on;
ALTER TABLE torrents DROP COLUMN n_seeders;
ALTER TABLE torrents DROP COLUMN n_leechers;
ALTER TABLE torrents DROP COLUMN updated_on;

DROP TABLE torrents_idx;
```
- **Pros** database is faster than ever. As small as possible.
- **Cons** database is really non standard. It has no effect on rate erosion.

## CPU profiling
After that, I want to double check that database was a bottleneck. Since there is a nice `--profile=cpu` option, I ran that on my huge-database-with-slow-cpu server. The result is clear: less than 1% is spent in `AddNewTorrent` and `DoesTorrentExist`. Even with a not-optimized database. So even if my previous attempts were useful for disk usage, they were nearly useless regarding CPU.
![image](https://user-images.githubusercontent.com/297578/172120840-b9c8f55e-2d27-44aa-8d10-da9379b13744.png)

**Clue** Maybe update to new dependencies from anacrolix: https://github.com/anacrolix/dht and https://github.com/anacrolix/torrent but the [`bencode.reflectValue`](https://github.com/anacrolix/torrent/blame/master/bencode/encode.go) hasn't been touched for years.

And still, **is the CPU the real bottleneck**?

## Rate of existing torrents
One thing that magnetico is never reporting is ignored torrents because they already exists. So I wrote a small script:
```py
#!/usr/bin/env python3

import sys
import json
from datetime import datetime


def stat_loop(stats: list[float], prefix=""):
    if len(stats) == 0:
        return
    first = stats[0]
    break_index = 0
    for (ts, index) in enumerate(stats):
        if ts > first + 60:
            break_index = index
            break

    if break_index == 0:
        break_index = len(stats)
    rate = break_index / 60
    print(f"{prefix}At {datetime.now()}: {rate:.3} torrents per second")
    return stats[break_index:]


def main():
    seen_hashes = set()
    new_stats = []
    seen_stats = []
    for line in sys.stdin:
        info = json.loads(line)
        torrent_hash = info.get("infoHash")
        now = datetime.now().timestamp()
        if torrent_hash in seen_hashes:
            # print(f"X", end='', flush=True)
            seen_stats.append(now)
            if now - seen_stats[0] > 60:
                # print()
                seen_stats = stat_loop(seen_stats, "Duplicated: ")
        else:
            seen_hashes.add(torrent_hash)
            # print('.', end='', flush=True)
            new_stats.append(now)
            if now - new_stats[0] > 60:
                # print()
                new_stats = stat_loop(new_stats, "New: ")


if __name__ == "__main__":
    main()
```
to be used with `--database=stdout: | python stdout_torrents.py`

Over all my tests, I noticed that when I merge a newly created torrent database of ~100k torrents in my 19M torrents database, nearly all of them were new. But, is there a "bubbling" effect, where my magneticod instance is trapped within its own neighbours?

…to be continued.
