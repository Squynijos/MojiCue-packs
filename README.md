# MojiCue linguistic packs

Static, downloadable language-pack artifacts used by the [MojiCue](https://github.com/Squynijos/MojiCue)
Chrome extension. This repository contains only pack documentation, attribution and licence
notices; the pack payloads are attached to the GitHub Releases of this repository.

## Release `linguistic-packs-v2` (current)

- `core-1.1.0.pack.json` — Kuromoji 0.1.2 / IPADIC dictionary files and the compound-expression
  catalogue (required for interactive subtitle analysis), 23,818,138 bytes, SHA-256
  `1ed337d74af362a416cd0ab5e2a809e674f789f4acb335db0a5a064955db19a5`.
- `dict-full-1.1.0.pack.json` — complete bilingual JMdict extract with per-form common markers
  (~219,544 entries, English and French glosses), 31,545,927 bytes, SHA-256
  `b4de1d338dd481ed8c1b082eab883b08136e68dc5c672b0681306ef2019b4292`.

The MojiCue extension verifies each downloaded file against the SHA-256 checksum pinned in its
catalogue before installing it locally. After installation, MojiCue works offline.

## Previous release

`linguistic-packs-v1` (core 1.0.0, compact dictionary 1.0.0, complete dictionary 1.0.0) is kept
for older extension builds. MojiCue 1.1.0+ uses only `linguistic-packs-v2`.

## Licences and attribution

- Kuromoji 0.1.2 and IPADIC: Apache License 2.0; see `licenses/KUROMOJI-LICENSE-2.0.txt` and
  `licenses/KUROMOJI-IPADIC-NOTICE.md`.
- JMdict via `jmdict-simplified` (release `3.6.2+20261221203755`): CC BY-SA 4.0, Electronic
  Dictionary Research and Development Group; see `licenses/JMDICT-NOTICE.txt` and
  `THIRD_PARTY_NOTICES.md`.
- Bundled JavaScript dependencies used by Kuromoji (async, doublearray, zlib.js): MIT; see
  `licenses/ASYNC-LICENSE.txt`, `licenses/DOUBLEARRAY-LICENSE.txt` and `licenses/ZLIBJS-LICENSE.txt`.
