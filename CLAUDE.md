# Knowledge base (Obsidian vault)

This folder is a personal knowledge base, opened in Obsidian. All notes are Markdown.

## Folders
- `00_Inbox/` – raw, unprocessed material the user drops in (clipped articles, PDFs, pasted links, quick notes).
- `01_Sources/` – one processed note per source, using `99_Templates/Source.md`.
- `02_Topics/` – synthesized topic notes that combine many sources, using `99_Templates/Topic.md`.
- `03_Attachments/` – PDFs, images and other binary files.
- `04_Feeds/` – bulk imported link feeds, kept as raw data (not processed into source notes unless asked).
  - `04_Feeds/news-and-links/<year>/YYYY-MM-DD.md` – mirror of https://github.com/Nieuport/news-and-links (`docs/` on the `gh-pages` branch). Hub: `04_Feeds/News and Links archive.md`.
- `99_Templates/` – note templates. Do not modify unless asked.

## Workflows

**"Process the inbox"**
For each item in `00_Inbox/`:
1. Read it (for a bare URL, fetch the page; for a PDF, read the PDF).
2. Create a note in `01_Sources/` from the Source template, with a clear human-readable file name (no dates in names).
3. Move binary files (PDFs, images) to `03_Attachments/` and link them from the source note with `![[file.pdf]]`.
4. Fill `topics:` and link each topic as `[[Topic Name]]`. Create or update the matching note in `02_Topics/`.
5. Delete the processed inbox item only after its source note exists.
Report what was created/updated at the end.

**"Summarize topic X"**
Read every note linking to or tagged with X, then write/update `02_Topics/X.md`. Every claim should reference the source note it came from with `[[...]]`.

**"Refresh the news-and-links feed"**
1. Shallow-clone the repo's `gh-pages` branch into a fresh temporary directory (outside the vault).
2. For each `docs/YYYY.MM.DD.md` file (some names have an extra dot, e.g. `2021.05.04..md`), write `04_Feeds/news-and-links/YYYY/YYYY-MM-DD.md` with this frontmatter followed by the original content unchanged:
   `type: feed`, `feed: "[[News and Links archive]]"`, `date: YYYY-MM-DD`, `links: <count of [title](http…) links>`, `original: https://github.com/Nieuport/news-and-links/blob/gh-pages/docs/<original file name>`.
3. Update the file counts, `last_file` and totals in `04_Feeds/News and Links archive.md`. Report how many new files and links were added.

**Searching feeds**
When answering questions, also search `04_Feeds/` (grep titles/URLs). Cite feed hits by their date file, e.g. `[[2024-03-12]]`, and give the original URL.

**Questions about the knowledge base**
Answer from the notes first and cite them as `[[Note name]]`. Say clearly when the notes don't cover something, and only then use outside knowledge, labelled as such.

## Conventions
- Use Obsidian wiki links `[[Note Name]]`, not Markdown links, between notes.
- DevOps/Cloud reading map: topic notes prefixed `devops_` in `02_Topics/` (hub: `devops_Start Here`). When new material fits one of them, add it there too. Feed entries are listed as `[[YYYY-MM-DD]] [Title](url)`.
- Never invent sources, quotes or URLs.
- Don't touch the `.obsidian/` folder.
