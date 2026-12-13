# Changelog

## 0.4.3 — 2026-12-11

- Laravel 13: `illuminate/*` `^11|^12|^13`; tests run on Pest 5 and Testbench 11.

## 0.4.2 — 2026-09-20

- Sets that hearthis lists twice are collapsed. A profile with five sets answered with six, the same
  id twice; the duplicate cost a second request and landed in whatever stored the result.

## 0.4.1 — 2026-09-20

- A schedule is never sent without a timezone. hearthis reads a date with `strtotime()` in its own
  server's timezone, so a string like `2026-07-01 20:00:00` released at the wrong hour. Dates without
  an offset are now resolved in the application's timezone and sent as ISO 8601; an unreadable date
  raises; `0`, `null` and `''` still clear a schedule.
- The README was rewritten as one document instead of a line per release.

## 0.4.0 — 2026-09-20

- Uploads stream from a file handle instead of reading the whole audio into memory (a two-hour set is
  about 200 MB). The binary upload form (`X-Filename` header, metadata in the query) is supported too.
- Sets and groups: creating a set (by name, together with its first track), adding and removing
  tracks, group membership and roles.

## 0.3.0 — 2026-09-20

- Writing: upload, edit any subset of a track's fields, delete, and replace artwork.
- Fixed three reads that answered without error but with the wrong data: search needs a type, the
  feed's length filter is `duration_min`/`duration_max`, and genres need `?source=app`.

## 0.2.1 — 2026-09-20

- `/login/` is a GET and returns `masterkey` and `verify_code`; both spellings are accepted, one
  shape comes back.

## 0.2.0 — 2026-09-20

- The rest of the read API: artist profile, one track by permalink or URL, likes, playlists in full,
  search, the popular and new feeds with a length filter, and all genres with their feeds.
- Tracks carry bpm, musical key, tags and every count.
- `hearthis:login` turns an email and password into the key pair, prompting for the password with
  echo off and writing nothing.

## 0.1.0 — 2026-09-20

- Read a hearthis.at profile's tracks without a key or account, with artwork, release date, duration,
  genre, description and play count; `embedUrl()` for the player.
