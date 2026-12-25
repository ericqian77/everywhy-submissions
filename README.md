# everywhy-submissions

Community course submissions for [everywhy.ai](https://everywhy.ai) — the public inbox. Every PR here is a submission awaiting review; accepted content gets promoted to the everywhy.ai main site.

## How to submit

**Path 1 (recommended) — one HTTP call, no GitHub account needed:**

```bash
curl -X POST https://submit.everywhy.ai/v1/courses \
  -F "html=@your-course.html" \
  -F "meta=@course.json"
```

The API validates your course instantly (format, self-containment, safety checks) and returns errors synchronously. If it passes, a PR is created here automatically and you get back a submission ID + status URL:

```bash
curl https://submit.everywhy.ai/v1/submissions/<id>
```

Optional: add `-F "contact=your-handle"` if you want a public contact reference on the submission.

**Path 2 — manual PR (for git users):**

Fork this repo, add your files under `submissions/<author>-<slug>/` as exactly two files named `course.html` and `course.json`, open a PR. CI runs the same validator.

## What to submit

One course = one self-contained HTML + one `course.json`, per the [everywhy course format spec](https://github.com/ericqian77/everywhy-skill/blob/main/SPEC.md). The easiest way to produce a valid course is the [everywhy-skill](https://github.com/ericqian77/everywhy-skill) — an agent-ready recipe for Claude Code / Codex / Cursor.

## Review

1. **Automatic checks** run on every PR: the format validator, and a render check that plays the course at phone and laptop width with reduced motion on and off. The results table is in the run's summary; screenshots are in its `render-screenshots` artifact.
2. **Review**: the subject matter is re-derived independently, the course is walked in a browser, and it is scored on the [review scorecard](https://github.com/ericqian77/everywhy-skill/blob/main/references/review-scorecard.md) (five rows, 0 to 2 each). The score and its reasons are posted on the PR.
3. **9/10 or more** (and no zero in correctness, plainness or pacing): the site owner approves, the course is published on everywhy.ai with your `author` name on it, and the PR is closed with a link to the live page.
4. **Under 9**: you get a numbered list of concrete changes. Fix them and submit again; the new submission replaces this PR.

`author` and `contact` are public. Use a nickname or handle, never a child's real name or an email address.

## License

By submitting, you agree to license your content under **CC BY-SA 4.0** (attribution + share-alike), consistent with all content on everywhy.ai. Your `author` field is your attribution.

---

`scripts/validate-course.js` and `scripts/check-render.js` are generated from the everywhy site's own tooling (the same copies ship in [everywhy-skill](https://github.com/ericqian77/everywhy-skill)); run them locally before submitting:

```bash
node scripts/validate-course.js your-course.html course.json
node scripts/check-render.js your-course.html --shots shots/   # needs Playwright
```
