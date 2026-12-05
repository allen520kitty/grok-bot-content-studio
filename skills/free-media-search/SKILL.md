---
name: free-media-search
description: >-
  When you need free, commercially usable stills, b-roll, music, or sound
  effects: search Wikimedia Commons, Openverse, NASA, and Pexels in one pass,
  keep only PD / CC0 / CC BY / Pexels License results, and build an attribution list.
---
# Free, commercially usable media search

Use a small local search script (standard library only, $0). Point it at your own copy of the tool.

## Steps
1. Turn the need into English search terms, one to three words per shot (for example `clean room`, `optical table`, `vibration test`). Try one term first. If the direction is right, search the rest.
2. Search (list only, do not download yet):
   `python3 search.py "clean room" --type image --limit 20 --out <output-folder>`
   - `--type image|video|audio`. `--min-side 1080` is the default. `--sources commons,openverse,nasa,pexels` can limit the sources.
   - Pexels is used only if credentials are already present in the environment. If they are not, skip Pexels. Never print, log, or write those credentials.
3. Open `results.json` in the output folder. Look at thumbnails. For video, pull two frames. Pick by relevance. Pexels results can be broad (a search for "optical table" may return eyeglasses; "clean room" may return housework), so a person has to filter them.
4. Download only the chosen items: `python3 download_picks.py <output-folder> <comma-separated indexes from results.json>`. Files go to `files/`. You can also use `--download N` on `search.py` to take the first N results from each source. `--max-mb` defaults to 200.
5. Deliver: the output folder path, the chosen items (title, source, license, page link, dimensions), and `ATTRIBUTION.md`. CC BY material must be credited when you publish.

## What each source is good for
- Still images: Commons, Openverse, NASA, and Pexels all have some. Commons is usually the most precise for specialist equipment.
- Video: Pexels has the most, often landscape 1080p to 4K, so a vertical film will need a crop. Many NASA clips are only 720p. Commons has few videos.
- Audio: Openverse (often Freesound, CC0 or CC BY, sometimes only a preview mp3) and Commons.

## License rules
- Keep only Public Domain, CC0, CC BY, and the Pexels License. Drop ShareAlike, NonCommercial, NoDerivatives, GFDL, or an unknown license.
- Before using a clip in client work, open the source page in a browser, re-check the license, and keep a screenshot (some Pexels pages block scripts).
- If a logo or brand is visible, do not imply an endorsement. The same applies to NASA material. If a person is recognizable, think about portrait rights. Pexels clips must not be resold as-is.
- Do not sign in to stock sites, do not buy paid clips, and do not pass on paid or restricted third-party data.
