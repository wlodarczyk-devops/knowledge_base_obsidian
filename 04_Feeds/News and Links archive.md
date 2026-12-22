---
type: feed-hub
source: "[[News and Links digest (Nieuport)]]"
url: https://github.com/Nieuport/news-and-links
imported: 2026-12-21
last_file: 2026-12-21
---

# News and Links archive

Full import of the **"Unusual review of news from the Internet"** digest ([[News and Links digest (Nieuport)]]): **1,155 daily files with 6,176 links**, from 2020-06-14 to 2026-12-21. Each file in `news-and-links/<year>/` lists about 5 links (title + URL), mostly security research, reverse engineering, malware analysis and low-level programming.

| Year | Files |
|---|---|
| 2020 (from June) | 81 |
| 2021 | 175 |
| 2022 | 180 |
| 2023 | 180 |
| 2024 | 182 |
| 2025 | 181 |
| 2026 | 176 |

**Most-linked sites:** github.com (628), youtube.com (208), righto.com (46), Google Project Zero (36), NCC Group research (35), Trail of Bits (31), Quarkslab (29), Synacktiv (26).

## How to search it
- **In Obsidian:** `Cmd+Shift+F`, then type e.g. `path:04_Feeds ghidra`. Every file and line that mentions Ghidra appears, and you can click through.
- **With Claude:** ask *"What's in the links archive about Kerberos attacks?"* or *"Find the best links on fuzzing from 2024–2026 and make a reading list."*
- **Promote a link:** when one is worth keeping, ask Claude to *"turn this link into a source note"*. It fetches the article, writes a note in `01_Sources/` and links it to your topics.

## Keeping it up to date
The digest gets a new file about every 2 days. Ask Claude to *"refresh the news-and-links feed"* to pull in the new files (see `CLAUDE.md`).
