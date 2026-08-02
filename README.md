# Personal academic website — starter

## Structure
- `index.html`, `research.html`, `publications.html`, `presentations.html`,
  `education.html`, `skills.html`, `teaching.html`, `awards.html`, `blog.html`
- `css/style.css` — all styling, one shared file
- `js/main.js` — mobile nav toggle + scroll-reveal animation
- `assets/` — put your headshot and CV PDF here (referenced in the footer as `assets/CV.pdf`)

## What's a placeholder
Anything inside a dashed box (search each file for `class="placeholder"`) or
wrapped in `[brackets]` is a stand-in — replace with your real content next.
Entry rows (publications, presentations, education, awards, teaching) are
plain HTML blocks — copy/paste one and edit it to add another item.

## Preview locally
No build step needed — just open `index.html` in a browser. To see it
exactly as it'll behave when hosted (relative links, etc.), run a tiny local
server instead of opening the file directly:

    python3 -m http.server 8000

then visit http://localhost:8000

## Deploy for free with GitHub Pages
1. Create a new GitHub repo, e.g. `yourname.github.io` (this exact naming
   gives you the URL `https://yourname.github.io` directly).
2. Push these files to the repo's root (not a subfolder).
3. In the repo: Settings → Pages → Deploy from branch → `main` → `/ (root)`.
4. Your site goes live at `https://yourname.github.io` within a minute or two.
5. Any time you edit a file and push, the live site updates automatically.

## Updating content later
Each page is independent — edit the relevant `.html` file directly. The nav
bar, footer, and fonts/colors are all controlled from `css/style.css`, so a
palette or type change there applies sitewide.
