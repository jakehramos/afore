# CLAUDE.md

Rules for AI sessions working in this repository. Details are in [README.md](README.md).

- **Preserve the owner's wording exactly.** When the owner supplies text for the page,
  paste it verbatim into `index.html`. Don't rewrite, polish, shorten or "improve" it.
  Only fix HTML escaping (for example `&` → `&amp;`). Suggest edits separately if asked.
- **Preview locally first, always.** Serve the folder (`python -m http.server 8000 --bind 127.0.0.1`)
  and check phone (375px, 390–430px), tablet (768px) and laptop (1280px+) widths,
  plus phone landscape. There must be no sideways scrolling at any width from 320px up.
- **Never push or publish without the owner's explicit `DEPLOY`.** The repository is
  public: a push to `main` publishes the page. Approval covers one deploy only.
- **Explain outcomes in plain English.** The owner is non-technical. After a deploy,
  confirm the run in the Actions tab and give the live link: https://jakehramos.com/afore/
- **Keep KampusVC off the page.** Don't mention it anywhere in the site files.
  (The deploy workflow also blocks it.)
- **No JavaScript and no third-party resources.** No scripts, frameworks, build steps,
  analytics, web fonts, CDNs or embeds. Everything the page loads comes from this repository.
- Keep the security tags in `index.html` (Content Security Policy, referrer, `noindex`).
- Commit as `jakehramos <97527427+jakehramos@users.noreply.github.com>`. Never use a personal email.
- Don't touch the essay site repository (`jakehramos/jakehramos.github.io`).
- The page text is final and the owner's own. Change it only with wording the owner gives you.
  If you spot a typo or a broken link, tell the owner instead of fixing it silently.
