---
name: teaser
description: Makes a short, honest preview of a tool or module before release, for the people who will use it (the team, staff, users), from the approved design. Writes one self-contained HTML teaser page and a 30-second video script, with made-up data only. Use when someone asks for a teaser, a sneak peek, a launch preview or a portfolio preview of a tool, or when Joaquin reaches the teaser step after 03-design.md.
---

# Teaser: a preview of the tool before release

A teaser shows the people who will use a tool what is coming and why it matters to them, before it ships. It is built from the approved design only, so it promises nothing the team hasn't agreed to build. It is general enough to reuse later in a public portfolio.

**Outputs** (in the project's `docs/pipeline/`):
1. `03-teaser.html` - one self-contained HTML page. Start from `templates/teaser.html`.
2. `03-teaser-script.md` - a 30-second video script. Start from `templates/teaser-script.md`.

## Read first
- `01b-requirements.md` and `01-planning.md` - who it's for, the problem in their words, what's in scope.
- `03a-ux.md` - Camille's flows and screens.
- `03-design.md` - the tokens, components and each screen's look.
- `00-status.md` - for any release timing the person has given. No date given means "Coming soon".

## Steps
1. **Pick the story.** One user, one problem, one change. Write the hook as one line in plain words: what the user can now do, not what the tool is.
2. **Pick 3 to 5 screens** from `03a-ux.md` that tell that story in order (usually: where they start, the main action, the result). Skip settings, admin and error screens unless they are the point.
3. **Copy `templates/teaser.html`** to `docs/pipeline/03-teaser.html`. Set the variables at the top of the `<style>` block: `--product-name` and the brand colours from `03-design.md`. Put the product name in `<title>` too (CSS can't reach it).
4. **Fill the sections in order:** hook; the problem in the users' words (from the requirements, not invented quotes from real people); what changes for them (3 short before/after points); the key screens; who it's for; what's coming and when.
5. **Recreate each screen in HTML and CSS** with the design's tokens, components and layout. No screenshots, no images of text. Each screen is a `<figure>` whose `<figcaption>` says what the screen shows, so screen-reader users get the same story. The mock inside is decoration (`aria-hidden="true"`) and must hold no focusable controls.
6. **Fill the mocks with made-up data** (see Rules).
7. **Write the script** in `03-teaser-script.md`: 4 to 6 scenes adding up to 30 seconds, each with what's on screen, the on-screen text and the voice-over. About 70 words of voice-over in total. Use the same screens and words as the page.
8. **Check it** against the checklist below and note the results in Joaquin's handoff (or your reply, when called directly).

## Rules
- **Made-up data only.** No real client, company, person, email, phone number, address, figure, ID or key. Use obviously invented names, round sample numbers and `example.com` addresses. If the design files contain real data, replace it.
- **Nothing beyond the approved design.** Only screens, features and states that `03a-ux.md` and `03-design.md` show. No extra features, no claims about speed, savings or results that nobody measured.
- **Plain, specific words.** Say what the user does and what changes. No hype filler ("revolutionary", "game-changing", "seamless", "next-level", "supercharge", "unlock").
- **Plain backgrounds.** Solid colours and simple borders. No glow effects, dot-grid backgrounds or gradient blobs.
- **Self-contained.** One HTML file: inline CSS, no external scripts, no tracking, no remote images. System fonts, or at most one web font. No JavaScript is needed; if you add any, it must be inline and the page must work without it.
- **Works for everyone.** Works on phones (no fixed widths, no sideways scroll at 320px), in light and dark mode (`prefers-color-scheme`), text contrast at least 4.5:1 (3:1 for large text), a visible keyboard focus style, a skip link, one `<h1>`, headings in order, landmarks (`header`, `main`, `footer`), and respects `prefers-reduced-motion`.
- **A draft, not a release.** Nothing is posted, sent or published until the person reviews it. Work made for an employer or client needs their OK before it goes on a public site or portfolio. Say this in the handoff.

## Checklist (before handing over)
- [ ] Every name, email, number and company in the page and script is made up.
- [ ] Every screen and feature shown is in the approved design; nothing extra.
- [ ] Product name and brand colours are set in the CSS variables at the top, and in `<title>`.
- [ ] The page opens from the file on its own, with no network requests.
- [ ] Readable at 320px wide with no sideways scroll; light and dark mode both checked.
- [ ] Contrast meets 4.5:1 for body text in both modes; focus is visible; skip link works.
- [ ] Each screen has a caption that tells its part of the story in words.
- [ ] No hype words; no glow, dot-grid or gradient-blob backgrounds.
- [ ] The script runs about 30 seconds and matches the page.
- [ ] The handoff says it's a draft and needs the person's review (and the employer's OK for a public portfolio).
