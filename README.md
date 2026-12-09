# afore

A one-page website presenting Jake Ramos to the Afore Capital investment team
for the Principal role.

- **Live page:** https://jakehramos.com/afore/
- **Repository:** https://github.com/jakehramos/afore

**Status:** restructured for skimming (2026-12-09). The wording is the owner's, used
verbatim. Only typographic changes were made: curly quotes, en dashes and
non-breaking spaces.

The page is deliberately hidden from search engines (`noindex, nofollow`). It's
meant to be shared by link, not found by search.

---

## 1. What it is, and how it relates to the essay site

The essay site (`jakehramos/jakehramos.github.io`) owns the domain `jakehramos.com`.
GitHub Pages automatically serves any other repository of the same account at
`jakehramos.com/<repository-name>/`. So this repository, `afore`, appears at
`jakehramos.com/afore/` with **no DNS changes**. The two sites are completely
separate: changing one never affects the other.

The readers are busy investors who will skim for about two minutes, so each part
makes its point in short visible text, with the details in dropdowns that are
closed by default. The design stays in the essay site's family (paper colour,
EB Garamond, generous spacing), with stricter rules:
- All text and links are black. Links are underlined; only hairlines are light grey.
- Every heading of the same level has the same font, size and weight.
- No section numbers, no links inside headings, and "Go-to-market" is always written in full.

## 2. Technology choices

| Concern | Choice | Why |
|---|---|---|
| Page | One plain HTML file (`index.html`) | Nothing to build or install. Readable for decades. |
| Styling | One plain CSS file, design tokens at the top | Change a value once and it changes everywhere. |
| JavaScript | None | Faster, more private and less to break. The memo opens with the browser's built-in `<details>` element. |
| Typeface | EB Garamond, stored in the repository | The same files as the essay site. Free (SIL Open Font License). No outside font service. |
| Hosting | GitHub Pages, via one GitHub Actions workflow | Free, HTTPS included, and it uses only GitHub's own official steps. |

## 3. File structure

```
afore/
├── index.html                The whole page: all text lives here
├── assets/
│   ├── css/main.css           All styling; design tokens at the top
│   ├── css/paper-grain.svg    Faint paper texture (tiny, generated)
│   └── fonts/                 EB Garamond (roman + italic) and its licence, OFL.txt
├── favicon.ico, favicon.svg,
│   apple-touch-icon.png       "JR" icons, the same as the essay site
├── .nojekyll                  Tells GitHub Pages to serve the files as they are
├── .github/workflows/pages.yml  Checks and deploys the page (see section 5)
├── .gitignore                 Keeps OS junk, drafts/ and private/ out of the repository
├── .gitattributes             Consistent line endings
├── README.md                  This file (not published)
└── CLAUDE.md                  Rules for AI sessions (not published)
```

Only `index.html`, `.nojekyll`, the icons and `assets/` are published. README and
CLAUDE.md stay in the repository but never appear on the website.

All links inside the page are **relative** (for example `assets/css/main.css`, not
`/assets/css/main.css`), so the page works under the `/afore/` path.

## 4. How to edit the text

All wording is in `index.html`. Each part is marked with a comment such as
`<!-- Part 2 -->`. To change text:

1. Find the sentence and edit it in place. Keep the surrounding tags
   (`<p>…</p>`, `<li>…</li>` and so on).
2. In text, write `&` as `&amp;` and `<` as `&lt;`. Curly quotes and apostrophes (’ “ ”) are fine.
   `&nbsp;` is a non-breaking space. It keeps pairs like "30&nbsp;MB" or "YC&nbsp;S25" on one line.
3. **Links:** links to other websites are written as
   `<a href="https://…" target="_blank" rel="noopener noreferrer">text</a>`, so they open in a
   new tab without giving that site access to this page. The email link is `mailto:`.
4. Preview locally (section 4.1), then publish (section 5).

Or ask Claude: "In Part 2, change … to …". CLAUDE.md tells it to use your
wording exactly and to preview before publishing.

**Page outline and anchor links:**
- Header (`#top`): title, intro with email, numbered table of contents.
- Part 1, a startup (`#startup`): three labelled lines, then the "More background" dropdown.
- Part 2, deal flow (`#deal-flow`): headline sentence, proof numbers, a paragraph, then the
  "Go-to-market strategy" dropdown (with the flow graphic) and the Cactus Compute example dropdown.
- Part 3, picking founders (`#founders`): headline sentence, the two criteria, then the
  "Example: Aidan Pratt and Autostep" subheading and paragraph.
- Part 4, why me (`#why-me`): three paragraphs with bold lead words, then the links row.

The sticky nav (Startup · Deal Flow · Founders · Why Me) and the table of contents
use the same four links.

**Design patterns** (CSS class names):
- `.toc`: the numbered table of contents under the intro.
- `.section`: one part. A hairline rule above it, then the heading (`.section-title`).
- `.lede`: the headline sentence in Parts 2 and 3. Larger than body text, smaller than the heading.
- `.prose`: body text. Every paragraph and list uses the same spacing.
- `.facts`: Part 1's three labelled lines, separated by hairlines.
- `.proof`: Part 2's two big numbers (`.proof-num`) with labels (`.proof-label`), joined by a
  CSS arrow: UCLA's admission rate, then Bruin AI's. Side by side at every width.
- `.sub-title`: a subheading inside a part (the Autostep example in Part 3).
- `.fold`: a dropdown (`<details>`/`<summary>`). Closed by default, a chevron that turns
  when opened, a tap row at least 48px tall, and always printed open. Keep links out of the
  `<summary>` row: on a phone, tapping a link there would open the link instead of the dropdown.
  To add one, copy an existing `<details class="fold">…</details>` block.
- `.flow`: the loop graphic in the Go-to-market dropdown. Plain HTML boxes; the arrows are
  drawn in CSS. Vertical on phones, a row on screens 768px and wider.
  Screen readers read the hidden sentence (`.visually-hidden`) instead of the boxes.
- `.labelled`: a bulleted list whose items start with a bold label ("Why now:", "Map:" …).
- `.criteria`: the numbered list in Part 3.
- `.links-row`: the links at the end of Part 4, set apart by a hairline.

**Motion** (CSS only, section 14 of `main.css`): the header rises in on load; dropdown
content and bullet points fade in one after another when opened; the flow graphic's
boxes appear in order; Part 1's lines, the proof numbers and Part 3's criteria fade up
as they scroll into view, and the arrow between the two numbers draws itself. All of it
is off for visitors whose device asks for reduced motion, and in print. A "glide open"
height animation for dropdowns was tried and removed: it left opened dropdowns blank
in Edge.

### 4.1 Preview on your computer

In PowerShell:

```powershell
cd "C:\Users\Jake Ramos\Projects\afore"
python -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000/ in Edge or Chrome. Only this computer can see it.
To check phone sizes, press **F12**, then the **device toolbar** button (or
**Ctrl+Shift+M**), and pick a device such as iPhone SE or iPhone 14 Pro Max. Stop
the preview with **Ctrl+C**.

## 5. How deployment works

1. The `main` branch on GitHub is the **production source of truth**.
2. Every push to `main` runs the workflow **"Check and deploy page"**
   (`.github/workflows/pages.yml`, visible under the repository's **Actions** tab):
   1. **Collect:** copies only the site files into a temporary folder.
   2. **Check:** stops the deploy if the page contains JavaScript, loads anything from
      another website, or has lost its `noindex` or security tag.
   3. **Deploy:** GitHub's official deploy step publishes it, usually 1–2 minutes after the push.
3. If the check fails, **nothing is deployed** and the previous version stays live.
   The failure shows with a red ✗ in the Actions tab, and GitHub emails the account owner.
4. **Manual re-deploy:** Actions tab → "Check and deploy page" → **Run workflow**.
5. Browsers may show the old version for up to about 10 minutes after a deploy
   (GitHub's cache). A hard refresh (Ctrl+F5, or pull to refresh on a phone) helps.

No deploy keys, tokens or secrets are stored in this repository.

## 6. Rolling back

Every change is a "commit", and any commit can be undone safely:

```powershell
git log --oneline                 # find the commit that caused the problem
git revert <commit-id>            # creates a new commit that undoes it
git push                          # the page returns to the earlier state
```

`git revert` adds a new commit instead of erasing history, which keeps every
earlier version recoverable.

To take the page offline entirely: github.com → this repository → **Settings → Pages**
→ **Unpublish site** (or delete the repository).

## 7. Security

### Configured in the code
- **No JavaScript and no third-party resources.** The page loads only its own
  HTML, CSS, fonts and icons.
- **Content Security Policy** (`<meta>` tag): `default-src 'self'; base-uri 'self';
  form-action 'none'; object-src 'none'`. The browser refuses to load anything from
  another site, run plug-ins or submit forms.
- **Referrer policy** `strict-origin-when-cross-origin`, the same as the essay site.
  Sites you link to see only `jakehramos.com`, not the full page address.
- **`noindex, nofollow`**: search engines are asked not to list the page.
- **Least-privilege deployment:** the workflow is read-only by default. Only the
  final deploy job gets the two permissions it needs (`pages: write`, `id-token: write`),
  and only through GitHub's protected `github-pages` environment. Checkout runs with
  `persist-credentials: false`, so no token is left behind on the build machine.
- **Only official GitHub-owned actions** (`actions/checkout`, `actions/configure-pages`,
  `actions/upload-pages-artifact`, `actions/deploy-pages`).
- **Private commit email:** commits use GitHub's `noreply` address, not a personal email.
- **`.gitignore`** blocks `drafts/`, `private/`, secrets and OS junk files.

### Configured on github.com (see section 8)
Pages source and HTTPS enforcement are on. The other recommended settings (branch
ruleset, Actions permissions, secret scanning with push protection, disabled wiki and
projects) are listed in section 8 but not applied.

### Limitations of the free GitHub Pages plan
- **The repository must be public.** All files and the full history are visible to
  anyone. Never commit anything private, including drafts.
- **`noindex` is a request, not a lock.** Anyone with the link can open the page.
- **No custom HTTP security headers** (for example `frame-ancestors`), and no
  server-side access control or analytics.

## 8. GitHub settings (stored on github.com, not in the code)

| Setting | Recommended value | Status (2026-12-09) | Where on github.com |
|---|---|---|---|
| Pages source | **GitHub Actions** | On | Settings → Pages → Build and deployment → Source |
| HTTPS | **Enforce HTTPS** on | On | Settings → Pages |
| Branch ruleset on `main` | Block force pushes and branch deletion | Not applied (owner's choice) | Settings → Rules → Rulesets |
| Allowed actions | **Only actions created by GitHub** | Not applied (owner's choice) | Settings → Actions → General → Actions permissions |
| Workflow token | **Read repository contents** (read-only); PR creation/approval off | Not applied (owner's choice) | Settings → Actions → General → Workflow permissions |
| Secret scanning + push protection | **On** | Not applied (owner's choice) | Settings → Advanced Security (or Code security) |
| Wiki, Projects | **Off** | Not applied (owner's choice) | Settings → General → Features |

The workflow file itself still limits its own permissions and uses only GitHub-owned
actions, whatever these settings say.

Account-level security (two-factor authentication, private email) is already set
up for the essay site and applies here too.

## 9. Mobile

Designed phone-first. It's checked at 320–430px (phones), 768px (tablet) and
1280px+ (laptop), plus phone landscape:
- A slim sticky bar (45px). All four links fit on phones 375px and wider. On narrower
  phones the row swipes sideways. Every link is at least 44×44px.
- The flow graphic stacks vertically on phones; the two proof numbers stay side by side, slightly smaller.
- Tapping a link scrolls smoothly (CSS only) and stops with the heading just below the bar.
- Dropdown rows are full-width and at least 48px tall.
- No sideways scrolling at any width. Long words and URLs wrap.
- iPhone notch and home-bar areas are respected, and iOS doesn't inflate text in landscape.
- Text is 19px on phones, rising to 22px on large screens.
