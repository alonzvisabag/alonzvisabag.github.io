# Portfolio — Alon Zvi Sabag

## Project
Plain HTML/CSS portfolio site hosted on GitHub Pages at https://alonzvisabag.github.io

## Structure
- `index.html` — the main page: hero with draggable word stickers, a running band of "מילים של מבוגרים", a bento grid of work (the Instagram card opens the posts as stories; the last card draws "הצלחה" live with the font-lab engine), and the cover letter as an ICQ-style chat
- `assets/` — pieces the main page loads: `shared.js`/`shared.css` (the opening CV that folds into a paper plane, once per browser), `icq.js`/`icq.css` (the chat), `words.js` (the word list)
- `old-site.html` — the previous main page, kept for reference (noindex)
- `portfolio/` — project pages (`far.html`, `sixty.html`, shared `case.css`), phone videos and stills in `portfolio/media/`
- `demo/` — demos of the two gift sites with invented names and blurred photos (noindex)
- `roni/`, `galit/` — the real gift sites (private, noindex)
- `inside-joke-show/` — a pitch site for Noah Wolf's comedy series "The Inside Joke Show" (English, for producers; logo cut-outs in `img/`), noindex while in preview; `inside-jokes/` only forwards old links to it
- `font-lab/` — "בית היציקה", a Hebrew font builder (sliders for each part of the letters, per-letter tweaks in a word), linked from the main page; `engine.js` is the letter engine both pages use. A copy of it also lives as a Claude artifact. noindex
- `study/` — "לומדים", Alon's study-games app (noindex, installable to the iPhone home screen). `app.js` holds 9 games; each course is a file in `study/courses/` (`neuro-b.js` = נוירופסיכולוגיה ב׳: topics with cards, mcq, tf, open, pairs, seq, and article briefs), and extra files like `neuro-b-cases.js` add questions to topics by id through `COURSE_ADDS`. New material each week = a new topic or more questions. Never commit the lecturers' slides or the articles themselves, only questions and briefs written from them
- `sapa/` — the download page for Sapa, Alon's Windows app that turns the phone into a remote for the computer (`Sapa.exe`, noindex). The page carries no name and no link to the main site (Alon's choice, for privacy). It has terms of use in a dialog under the download button; its privacy clause and the "איך מוחקים" folders (`%LOCALAPPDATA%\Sapa`, `%USERPROFILE%\.sapa`) were written from the app's code (version 0.1.1). The download buttons point to the latest GitHub Release (so downloads are counted); `.github/workflows/sapa-release.yml` opens one from `sapa/Sapa.exe` whenever `sapa/version.txt` changes, and no other release in this repo may be marked latest. Whenever `Sapa.exe` changes, read the new code (it is a zip: `unzip -l sapa/Sapa.exe`, source in `app/`) and update the privacy clause and the folders if what the app sends, stores or where it stores it changed, and tell Alon
- `image-1-nobg.png` … `image-10-nobg.png` and the Hebrew-named Instagram post images — artwork in the root folder (not a subfolder)

## Owner
- Name: Alon Zvi Sabag
- Email: alonzvi99@gmail.com
- GitHub: alonzvisabag

## Notes
- Images are in the root directory (not `/images/`) because GitHub upload via web UI doesn't support folders easily
- Hebrew image file names are set from JS with `encodeURIComponent` (`data-src` attributes)
- Fonts loaded from Google Fonts: Rubik (variable); the project pages also use Alef
