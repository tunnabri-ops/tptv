# tptv

tptv is a small data repository of live-sports match listings and movie data, kept in the `streams/` folder and refreshed by a scheduled GitHub Actions workflow (`.github/workflows/main.yml`). It holds SonyLiv and FanCode live-match data as JSON (`streams/kajju_sonyliv.json` and `streams/drmlive_fancode.json`), a movie and TV data file (`streams/movie_api.json`), and two M3U playlist files (`streams/drmlive_sonyliv.m3u` and `streams/drmlive_fancode.m3u`) that currently contain only the `#EXTM3U` header and no channel entries. The JSON match files list upcoming events with titles, teams, start times and poster art, but most entries carry no playable stream URL.

## Links

- [streams/ (match and movie data)](https://github.com/tunnabri-ops/tptv/tree/main/streams)
- [BDIX-IPTV (maintained playlist)](https://github.com/tunnabri-ops/BDIX-IPTV)
- [iptv-bangladesh (maintained playlist)](https://github.com/tunnabri-ops/iptv-bangladesh)
