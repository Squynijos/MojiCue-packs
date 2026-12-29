# MojiCue linguistic packs

Static, downloadable language-pack artifacts used by the [MojiCue](https://github.com/Squynijos/MojiCue)
Chrome extension. This repository contains only pack documentation, attribution and licence
notices; the pack payloads are attached to the GitHub Releases of this repository.

## Release `linguistic-packs-v1`

- `core-1.0.0.pack.json` — Kuromoji 0.1.2 / IPADIC dictionary files and the compound-expression
  catalogue (required for interactive subtitle analysis).
- `dict-compact-1.0.0.pack.json` — compact JMdict extract (~40,855 entries; English and French
  glosses, homograph coverage).
- `dict-full-1.0.0.pack.json` — complete JMdict extract (~219,544 entries with a kana reading).

The MojiCue extension verifies each downloaded file against the SHA-256 checksum pinned in its
catalogue before installing it locally. After installation, MojiCue works offline.

## Licences and attribution

- Kuromoji 0.1.2 and IPADIC: Apache License 2.0; see `licenses/KUROMOJI-LICENSE-2.0.txt` and
  `licenses/KUROMOJI-IPADIC-NOTICE.md`.
- JMdict via `jmdict-simplified` (release `3.6.2+20261221203755`): CC BY-SA 4.0, Electronic
  Dictionary Research and Development Group; see `licenses/JMDICT-NOTICE.txt` and
  `THIRD_PARTY_NOTICES.md`.
- Bundled JavaScript dependencies used by Kuromoji (async, doublearray, zlib.js): MIT; see
  `licenses/ASYNC-LICENSE.txt`, `licenses/DOUBLEARRAY-LICENSE.txt` and `licenses/ZLIBJS-LICENSE.txt`.
