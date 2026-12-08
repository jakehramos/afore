# afore

A one-page website presenting Jake Ramos to the Afore Capital investment team
for the Principal role.

- **Live page:** https://jakehramos.com/afore/
- **Repository:** https://github.com/jakehramos/afore

**Status:** skeleton only (structure, design, security and deployment). All
wording is placeholder text marked `[PLACEHOLDER: …]`, to be written in later steps.

The page is deliberately hidden from search engines (`noindex, nofollow`). It's
meant to be shared by link, not found by search.

---

## 1. What it is, and how it relates to the essay site

The essay site (`jakehramos/jakehramos.github.io`) owns the domain `jakehramos.com`.
GitHub Pages automatically serves any other repository of the same account at
`jakehramos.com/<repository-name>/`. So this repository, `afore`, appears at
`jakehramos.com/afore/` with **no DNS changes**. The two sites are completely
separate: changing one never affects the other.

The design is a close cousin of the essay site: the same paper colour, ink,
EB Garamond typeface and design tokens, plus a little more structure for a pitch
(section numbers, stat tiles, a five-step plan, a pull quote and a callout box).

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

All wording is in `index.html`. Each section is marked with a comment such as
`<!-- 2. Deal Flow -->`. To change text:

1. Find the `[PLACEHOLDER: …]` you want to replace and type the real text in its place.
   Keep the surrounding tags (`<p>…</p>`, `<dd>…</dd>` and so on).
2. In text, write `&` as `&amp;` and `<` as `&lt;`. Curly quotes and apostrophes (’ “ ”) are fine.
3. Preview locally (section 4.1), then publish (section 5).

Or ask Claude: "Replace the Henry story placeholder with: …". CLAUDE.md tells it
to use your wording exactly and to preview before publishing.

**Sections and their anchor links:** Hero (`#top`), 01 The Startup (`#startup`),
02 Deal Flow (`#deal-flow`), 03 Picking Founders (`#founders`), 04 Why Me (`#why-me`),
Contact (`#contact`).

**Design patterns** (CSS class names):
- `.section-num`: the small "01"–"04" label with a short hairline.
- `.memo`: the fold-out "If I'd seen this at pre-seed" memo (`<details>`). Closed by default, tap to open.
- `.stats` / `.stat`: the headline number tiles. One column on phones, three across on wider screens.
- `.steps`: the numbered five-step plan.
- `.pull-quote`: a large italic quotation with a rubric-red rule.
- `.callout`: the shaded "In short" box.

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
      another website, mentions KampusVC, or has lost its `noindex` or security tag.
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

`git revert` adds a new commit instead of erasing history. That is deliberate:
the `main` branch is protected against history rewrites (see section 7).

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
Pages source, HTTPS enforcement, branch ruleset, Actions permissions, secret
scanning with push protection, and disabled wiki and projects.

### Limitations of the free GitHub Pages plan
- **The repository must be public.** All files and the full history are visible to
  anyone. Never commit anything private, including drafts.
- **`noindex` is a request, not a lock.** Anyone with the link can open the page.
- **No custom HTTP security headers** (for example `frame-ancestors`), and no
  server-side access control or analytics.

## 8. GitHub settings (stored on github.com, not in the code)

| Setting | Value | Where on github.com |
|---|---|---|
| Pages source | **GitHub Actions** | Settings → Pages → Build and deployment → Source |
| HTTPS | **Enforce HTTPS** on | Settings → Pages |
| Branch ruleset on `main` | Block force pushes and branch deletion | Settings → Rules → Rulesets |
| Allowed actions | **Only actions created by GitHub** | Settings → Actions → General → Actions permissions |
| Workflow token | **Read repository contents** (read-only); PR creation/approval off | Settings → Actions → General → Workflow permissions |
| Secret scanning + push protection | **On** | Settings → Advanced Security (or Code security) |
| Wiki, Projects | **Off** | Settings → General → Features |

Account-level security (two-factor authentication, private email) is already set
up for the essay site and applies here too.

## 9. Mobile

Designed phone-first. It's checked at 320–430px (phones), 768px (tablet) and
1280px+ (laptop), plus phone landscape:
- A slim sticky bar (45px). On phones the links form one swipeable row, with every link at least 44×44px.
- Tapping a link scrolls smoothly (CSS only) and stops with the heading just below the bar.
- No sideways scrolling at any width. Long words and URLs wrap.
- iPhone notch and home-bar areas are respected, and iOS doesn't inflate text in landscape.
- Text is 19px on phones, rising to 22px on large screens.
