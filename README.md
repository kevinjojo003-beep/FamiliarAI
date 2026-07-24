# Familiar AI — waitlist site

The landing and waitlist page for Familiar AI.

**Familiar is decision memory for founders and their teams.** It connects to GitHub, Slack and your own scribbles, reconstructs the decisions you actually made — what was chosen, what was rejected, and why — and answers with citations back to the PR and thread.

Live at [familiarai.in](https://familiarai.in)

---

## What's here

```
index.html      the entire site — HTML, CSS and JS in one file
SETUP.md        Supabase table SQL and setup notes
README.md       this file
```

One file, no build step, no dependencies. Fonts load from Google Fonts; everything else is inline.

## Running it locally

Open `index.html` in a browser. That's it.

If you want a local server (useful for testing the form against Supabase without CORS surprises):

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploying

Any static host works. Drag the folder onto Netlify Drop or Cloudflare Pages, then add `familiarai.in` as a custom domain and paste the DNS record they give you at your registrar.

GitHub Pages works too — enable it in Settings → Pages, set the source to the branch root, and add the custom domain there.

## The waitlist form

Signups are written to a Supabase `waitlist` table via the REST API. The config lives at the top of the `<script>` block in `index.html`:

```js
const SUPABASE_URL  = 'https://gfscwqsxvfpzcrkhfdyx.supabase.co';
const SUPABASE_ANON = 'sb_publishable_...';
```

**Run the SQL in `SETUP.md` before the form will work.** It creates the table and the row-level security policy.

### Why the key is safe in the browser

Row-level security is enabled with an insert-only policy for anonymous users and **no select policy**. The publishable key can add rows; it cannot read anyone's email address. That's the intended design — but it depends on the RLS policy being in place, so don't skip the SQL step.

### Reading signups

Supabase → Table Editor → `waitlist`, or:

```sql
select created_at, email, role, company, frustration
from waitlist
order by created_at desc;
```

The `frustration` column is the most useful one. Those are people describing the problem in their own words — interview leads, not just email addresses.

## Testing before you share the link

1. Submit a real address. Confirm the row appears in Supabase.
2. Submit the same address again. You should still see the success state — duplicates are handled.
3. Temporarily break `SUPABASE_URL`, submit, and confirm you get the error message rather than a false success.

Step 3 matters. An earlier version of this page showed "You're in" regardless of what happened, and silently lost every signup.

## Editing content

Everything is in `index.html`, in document order:

| Section | `id` | What it holds |
|---|---|---|
| Hero | `top` | Headline, subhead, CTAs |
| Problem | `problem` | Decay chain, the three Atlassian stats |
| Demo | `demo` | Interactive Q&A — answers live in the `DEMO` array in the script |
| Differentiator | `different` | What we store vs. what search retrieves |
| Why now | `ai-era` | The 2025/26 AI-context research |
| Founders / team | `two` | Free personal layer, paid team layer |
| Digest | `digest` | Week / month / year tabs — content in the `DIG` object |
| Waitlist | `waitlist` | The form |
| FAQ | `faq` | Accordion |
| Vision | `vision` | Closing statement |

Design tokens are the CSS variables at the top of `<style>` — `--accent` is the teal, `--gold` the CTA colour.

## Sources cited on the page

- Atlassian, *State of Teams 2025* — 12,000 knowledge workers
- Stack Overflow *Developer Survey 2025* — n=49,009
- METR, *Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity* (arXiv:2507.09089)
- CodeRabbit, *State of AI vs Human Code Generation*, 2025 — 470 real PRs
- Thoughtworks / martinfowler.com, *Context Anchoring*, 2026

If you quote these elsewhere, note that METR published a 2026 follow-up showing a speedup with agentic tools. Mention it before someone else does.

## Status

Pre-product. The interactive demo and the digest use representative data, not live output — the page says so where it appears. Don't remove those notes.
