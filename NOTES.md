# NOTES — session handoff

Overwrite at the end of every session. Keep it short. Permanent decisions go in
the `PROJECT.md` decision log; this file is only "where we are right now".

## Goal
Pace v2 (goal-first cycling app prototype) is live on `main`. Current focus:
laying out the portfolio case study on Juliana's Squarespace portfolio.

## What's done
- v2 built, audited and merged (PR #1, 6 Oct 2026). Git workflow, session
  handoff setup and doc references sorted (PRs #2–#5).
- PR #6: `docs/CASE-STUDY.md` draft 2, `docs/USABILITY-TEST-PLAN.md` draft 1,
  `README.md`, screenshots 00–12, sourced persona quote in PROJECT.md.
- PR #7: case study's prototype link opens the welcome screen.
- Repo is public; prototype live at https://rgb-und-cmyk.github.io/pace-prototype/
  (every merge to `main` publishes).
- `docs/case-study-images/` now also has:
  - `13-recap-foldable.png`: recap at a 7.6" unfolded inner screen (1764×2208).
  - `14-concepts-abc.png`: concepts A/B/C side by side, white background.
  - `mockups/` (AI-generated with Gemini): `hero.jpeg`, `persona-alex.jpeg`,
    `the-problem.jpeg`, `recap-phone.jpeg`.
- Each `[IMG: …]` placeholder in the case study now names its file.
- CLAUDE.md lists the case-study files and notes that the repo is public.

## Key decisions and why
- Case study lives on Squarespace; the repo Markdown is the working draft.
- Persona quote swapped for the sourced r/cycling quote (PROJECT.md Quote 4).
- Usability testing is framed as "What's next", not run before publishing.
- Hero and persona images are AI-generated scenes; real screenshots go on the
  screens wherever text is readable.

## Open issues
- `mockups/hero.jpeg` now has the real screens (13 and 06) at 2496×1664, on
  branch `hero-mockup-real-screens`, not committed yet. The case study's hero
  placeholder still says the screens are garbled: update it when the
  case-study text is next touched.
- Persona image is AI-generated: say so in its caption.
- Progress screenshot is placed twice in the case study (goal model and key
  screens): pick one, or use ride detail for the second.
- Contrast-fix before/after image not captured.
- "Designing with AI" lesson paragraph needs Juliana's check.
- CONCEPT.md still has the old, unsourced persona quote.
- Decision log has no entries yet for: public repo + Pages, Squarespace,
  quote swap, AI mock-ups. Log when Juliana asks.
- Still undecided: two-column desktop layout; where power zones appear.

## Next step
Fix the hero screens, then finish the Squarespace layout.
