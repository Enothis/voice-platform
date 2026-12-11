# Plex Live TV + xTeVe restore point (Dec 11, 2026)

Known-good state of the xTeVe + Plex Live TV setup: NFL channels, NBA team and game channels, NBA locals, local-station logos.

## What is here
- `xepg.sanitized.json`: all 1490 xTeVe channel entries (293 active) with mapping, EPG match, group, channel number and logo. Stream URLs and provider credentials are removed on purpose.
- `active_channels.csv`: the 293 active channels in channel-number order.
- `settings.sanitized.json`: xTeVe settings with logins and source URLs removed.
- `../locals/nba_local_*.png`: the 28 NBA local-station logos that Plex loads from GitHub raw.

The full backup (stream URLs, local logos, EPG files) is NOT in GitHub because the stream URLs hold the provider login. It is the zip `xteve_backup_20261211_1519.zip` in the PC Downloads folder.

## Layout to keep
- Rockets 3701 first, then teams by division (3701-3730). NBA TV USA 3731. NBA games 3801-3814. Altitude 3901, Bally SUN ALT 3902.
- NBA locals 4201-4228 ordered by state (CA, FL, OK, OR, TN, TX, UT), then ABC/CBS/NBC/FOX. Houston local stays 4001.
- NFL Network CA is deactivated.
- Locals EPG: file `X6TYGDLNCVLHUW09T4ST.xml`, ids like `KDFW-DT.us_locals1`.
- Plex only shows logos from public URLs, never http://127.0.0.1. Local-station logos come from this repo's `locals/` folder through raw.githubusercontent.com.

## Restore
1. Stop xTeVe. In xTeVe go to Settings, Backup, Restore, and upload `xteve_backup_20261211_1519.zip`. Or unzip it over the xTeVe config folder.
2. Start xTeVe at http://127.0.0.1:34400/web/ and open Mapping. Confirm 293 active channels.
3. In Plex go to Live TV and DVR, open the xTeVe tuner, and refresh the guide. Plex rebuilds in about 5 minutes. If channels are missing, open the "N enabled" link and re-enable and re-match them.
4. A red tuner dot means the virtual tuner is idle, not an error.

## If only this repo is available (no zip)
Re-add the stream URLs from the provider playlist, then import `xepg.sanitized.json` entries by channel number. The logos load from GitHub automatically.
