# Investment Club Trade Journal — Handoff & Setup Guide

Everything you need to understand, run, and take ownership of the club's trade journal. Written so a reasonably technical person can pick it up cold.

---

## 1. What it is (the 30-second version)

A web app for the investment club. Members submit a structured trade idea, the submissions land in a shared Google Sheet **and in that month's meeting Google Doc**, members comment in the doc, the Friday before each meeting everyone is emailed the ideas to review, and on meeting day an AI (Claude) emails everyone all the comments plus a neutral summary of discussion points. Members get a private link to edit their idea until meeting morning. After the meeting the Secretary and Treasurer reply to one email with what was decided, and the club gets a short summary. (The old committee dashboard, the Review Desk, is retired and locked.)

No servers, no database. Three moving parts: a **static website** (the pages), a **Google Sheet + Apps Script** (the storage and the AI call), and an **Anthropic API key** (powers the AI).

---

## 2. How it works (the data flow)

```
  MEMBER'S BROWSER                 GOOGLE (Apps Script + Sheet)          ANTHROPIC
  ─────────────────                ────────────────────────────         ─────────
  Submit form  ───────────────▶    doGet(action=submit) ──▶ Sheet "Submissions" tab
  Review desk  ◀───────────────    doGet() returns all rows  ◀── reads sheet
  Decision     ───────────────▶    doGet(action=decision) ─▶ updates row
  Auto-fill    ───────────────▶    doGet(action=lookup) ─────────────▶ Finnhub API
                                                                    (key stored in Google)
  Synthesize   ───────────────▶    doGet(action=synthesize) ─────────▶ Claude API
                                        │                          (key stored in Google)
                                        └─▶ Sheet "Synthesis Log" tab   ◀── returns summary

  (submit also) ──────────────▶    MeetingDocs.gs ──▶ Google Doc "LIC Meeting — <Month>"
  Home page card ◀─────────────    doGet(action=meetingdoc) returns the doc link
  Members comment in the doc ─────────────────────▶ (Google Docs)
  Friday timer ─▶ Brief.gs: ideas-for-review email (+ doc PDF) ─▶ "Members" tab
  Meeting-day timer ─▶ Brief.gs reads doc + comments ─────────────────▶ Claude API
                     └─▶ comments + AI discussion points (HTML + PDF) ─▶ "Members" tab
```

**Why it's built this way (important for anyone maintaining it):**

- All browser↔Google calls use **JSONP** (a `<script>` tag), not `fetch()`. This is deliberate. A normal `no-cors` POST to an Apps Script endpoint **silently fails** — Apps Script answers with a redirect the browser won't carry a POST through, so the write vanishes with no error. JSONP (a GET request that follows redirects) is the reliable path. Writes pack their data into the URL; reads and the AI call come back the same way.
- The **API keys never touch the browser or the code repo.** Both the AI call *and* the ticker auto-fill happen *server-side* inside Apps Script, which reads the keys from private settings. That's why they run on Google's side instead of in the page.
- **Auto-fill** lets a member type a ticker and pull the objective fundamentals (price, P/E, beta, EPS, dividend, 52-week range, market cap, sector) automatically. The thesis and discussion fields are deliberately left blank — facts are automated, thinking stays personal.

---

## 3. Where everything lives (current setup)

| Piece | What it is | Where |
|---|---|---|
| **Live website** | The app members use | Netlify — `lakewood-investment-club.netlify.app` |
| **Source code** | The files | GitHub repo `bdgroves/investment-club` |
| **Data + backend** | Submissions, decisions, AI calls | A Google Sheet with an Apps Script project attached (owned by bdgroves1970@gmail.com for now). Tabs: Submissions, Synthesis Log, Members, Meeting Docs, Comments, Decisions, Edit Links |
| **Meeting docs** | One Google Doc per meeting + meeting-day brief PDFs | Drive folder **LIC Meeting Docs** |
| **AI key** | Powers the synthesis | Anthropic API key, stored in the Apps Script settings |

The website, the sheet, and the API key are **independent**. You can move the website anywhere (Netlify, GitHub Pages, any static host) without touching the backend, and vice versa.

---

## 4. The files (in the repo)

| File | What it does |
|---|---|
| `index.html` | The member submission form |
| `review.html` | The committee dashboard (passphrase-gated) — review, decide, synthesize, download reports |
| `app.js` | Front-end logic + the one setting that points the site at the backend (`SHEET_URL`) |
| `Code.gs` | The Apps Script backend. **This is not deployed from the repo** — its live copy lives inside Google (see setup). The repo copy is the reference. |
| `MeetingDocs.gs` | Apps Script: creates one Google Doc per meeting (2nd Wednesday) and appends each submission; also holds the Members-tab helpers |
| `Brief.gs` | Apps Script: Friday ideas-for-review email and meeting-day brief (comments + AI discussion points), on weekly timers |
| `How-to-Submit-a-Trade-Journal.pdf`, `How-to-Comment-in-the-Meeting-Doc.pdf` | Member how-tos, linked from the home page |
| `style.css` | Shared styling |
| `README.md`, `PROJECT.md`, `TODO.md`, `HANDOFF.md` | Docs |

---

## 5. What you need to take full ownership

To run this entirely on the club's own accounts, you'll create four things (all free except the AI, which is pay-as-you-go pennies):

1. A **Google account** (for the Sheet + Apps Script)
2. An **Anthropic account + API key** (for the AI synthesis)
2b. A **Finnhub account + API key** (free — for ticker auto-fill)
3. A **Netlify account** (free — to host the website), *or* keep hosting wherever you like
4. Optionally a **GitHub account** (to hold the code / make edits)

Then follow Section 6.

---

## 6. Setup from scratch (full handoff)

### A. The Google Sheet + backend (~10 min)

1. Create a new Google Sheet. Name it something like *Investment Club — Trade Journal*. Don't add any columns; the script builds them.
2. In the sheet: **Extensions → Apps Script**.
3. Delete the default code, paste in the entire contents of `Code.gs` from the repo, and **Save** (💾). Then add two more script files (**+ → Script**) named `MeetingDocs` and `Brief`, and paste `MeetingDocs.gs` and `Brief.gs` into them.
3b. Run `setupMeetingDocs` once from the function dropdown and approve the Docs/Drive permission prompt. It creates the **Members** and **Meeting Docs** tabs, the **LIC Meeting Docs** Drive folder, and the next meeting's doc.
4. **Deploy → New deployment** → gear icon → **Web app**. Set:
   - **Execute as:** Me
   - **Who has access:** Anyone
5. Click **Deploy**, authorize when prompted (you'll see a "Google hasn't verified this app" warning — that's normal for your own script; Advanced → Go to project → Allow). The synthesis step also needs the "connect to an external service" permission — allow it.
6. Copy the **Web app URL** (ends in `/exec`). You'll need it in step D.

The script auto-creates a **`Submissions`** tab (where trades land) and a **`Synthesis Log`** tab (where AI reports archive) on first use.

> **The one rule that will save you hours:** after any change to `Code.gs`, redeploy via **Deploy → Manage deployments → ✏️ (edit the existing one) → Version: New version → Deploy**. This keeps the same URL. **Never** click "New deployment" for an update — it mints a *new* URL and breaks the site's link to the backend.

### B. The Claude (Anthropic) API key (~5 min) — this powers the AI

1. Go to the **Anthropic Console** at `console.anthropic.com` and create an account (or sign in).
2. Add billing / buy credits. The API is **pay-as-you-go** — there's no subscription; you pre-load credits and spend against them. (This is separate from any Claude.ai chat subscription; a Pro plan does **not** include API access.)
3. Create an **API key** (it starts with `sk-ant-…`). Copy it — you only see it once.
4. Put the key into the backend, **not the code**:
   - Open the Apps Script editor (from your sheet: Extensions → Apps Script)
   - Click **⚙️ Project Settings** (left sidebar)
   - Under **Script Properties**, click **Add script property**
   - Property name: `ANTHROPIC_API_KEY`  ·  Value: your `sk-ant-…` key  ·  **Save**
5. Redeploy a **New version** (Section A rule) so the running app picks up the key.

**Why here?** Storing it as a Script Property keeps it server-side in Google — it never appears in the website, the repo, or anyone's browser. To rotate the key later, just replace that property's value and redeploy a new version.

**Which model / cost:** the code calls `claude-sonnet-5` (set by the `SYNTH_MODEL` constant near the top of `Code.gs`). As of 2026 that's roughly **$2 per million input tokens / $10 per million output tokens** — a single synthesis of a handful of trades runs a few cents. A club doing a few syntheses a week spends on the order of a dollar or two a *month*. To spend even less, change `SYNTH_MODEL` to `claude-haiku-4-5-20251001` (cheaper, still sharp). Always check current rates at Anthropic's pricing page, since they change.

### B2. The Finnhub API key (~3 min) — this powers ticker auto-fill

1. Go to `finnhub.io` and create a free account. The free tier (60 calls/min) is plenty for a club.
2. Copy your **API key** from the dashboard.
3. In the Apps Script editor: **⚙️ Project Settings → Script Properties → Add script property**
   - Name: `FINNHUB_API_KEY`  ·  Value: your key  ·  **Save**
4. Redeploy a **New version** (Section A rule).

If this key is missing, auto-fill simply tells the member "you can fill the numbers by hand" and nothing breaks.

### C. Host the website (~2 min)

Easiest is Netlify's free tier, linked to GitHub so every push publishes itself:

1. Sign in at `app.netlify.com` → **Add new site → Import an existing project → GitHub** → pick the repo.
2. Build command: *(leave empty)*. Publish directory: `.`
3. It gives you a URL like `something.netlify.app`. Rename it in the site settings to something clean.

(The current site is set up this way: push to `main` and it's live in under a minute. Manual drag-and-drop also works.)

### C2. Turn on the club emails (~3 min)

1. Fill in the **Members** tab: Name, Email, Role, Gets Club Emails (Y/N).
2. In Apps Script, run `previewIdeasEmail` and `previewMeetingBrief` and approve the prompt. Each comes to **your** inbox only; read them.
3. Run `installClubEmails`. From then on the ideas email goes out the Friday before each meeting (~8am) and the meeting-day brief that morning (~7am). `removeClubEmails` turns both off.

(You can also host these static files on GitHub Pages, Cloudflare Pages, or any static host — the app doesn't care.)

### D. Point the website at your backend (1 line)

1. Open `app.js`. Near the top, set `SHEET_URL` to **your** `/exec` URL from step A6:
   ```js
   const SHEET_URL = 'https://script.google.com/macros/s/…/exec';
   ```
2. Re-deploy the site (re-drag to Netlify, or push if you've connected a repo).

### E. (Optional) Turn the Review Desk back on

The Review Desk is off by default. To use it, add a Script Property **`REVIEW_KEY`** (any long phrase) in Apps Script → Project Settings. Committee members enter that key on `review.html`; the server checks it. Delete the property to turn it off again. No redeploy needed.

---

## 7. Running it day to day

- **Members** open the site, fill out the form, submit. Their trade appears in the sheet, on the review desk, and in the month's meeting doc.
- **Before the meeting** members comment in the meeting doc (link on the home page). The Friday before, everyone on the Members tab gets the ideas to review; on meeting day, all the comments plus AI discussion points.
- **Members who need to fix an idea** click the **Edit my idea** button in the email they got after submitting (edits close 7 am meeting day).
- **(Retired) The committee** could open `review.html` with the `REVIEW_KEY` and review. Each card gets **Approve / Watch / Pass** plus a notes box. Hit **↻ Refresh** to pull the latest.
- **Synthesis:** click **Synthesize**. After a few seconds you get a committee-style briefing. Use **⭳ Download report** for a clean formatted copy, or **⧉ Copy** for the raw text. Every run also auto-saves to the **Synthesis Log** tab.
- **Starting a fresh cycle:** nothing to do — the next submission after a meeting automatically starts next month's doc. Old rows in `Submissions` can stay or be deleted (keep the header). The `Synthesis Log` and the LIC Meeting Docs folder are your history — leave them alone.

---

## 8. Costs

| Item | Cost |
|---|---|
| Website hosting (Netlify free tier) | $0 |
| Google Sheet + Apps Script | $0 |
| Anthropic API (the AI) | Pay-as-you-go; ~a few cents per synthesis, roughly $1–2/month for typical club use |

No monthly minimums, no servers. The only metered cost is the AI, and it's tiny at this scale.

---

## 9. Maintenance rules & gotchas (learned the hard way)

- **"New version," never "new deployment."** Editing `Code.gs`? Redeploy by editing the existing deployment and choosing *New version*. Making a new deployment changes the URL and silently breaks the site.
- **Data lives in the `Submissions` tab**, not `Sheet1`. If the sheet "looks empty," check the tabs at the bottom.
- **Both keys live in Script Properties**, never in the code: `ANTHROPIC_API_KEY` (synthesis) and `FINNHUB_API_KEY` (auto-fill). If a feature says it's "not set up," the property name is wrong or you didn't redeploy after adding it.
- **Writes use JSONP GET on purpose.** If you ever refactor to `fetch()` POST, expect writes to vanish silently — Apps Script's redirect eats them. Keep the JSONP pattern.
- **Static hosting caches hard.** If a change doesn't show up live, it's usually a stale cache, not a broken deploy — confirm the committed file is correct first (e.g. view it on GitHub), then bust the cache. (Netlify is far less prone to this than GitHub Pages, which is why the app lives on Netlify.)
- **Don't revoke the project in Google Account → Third-party apps.** It runs as its owner; removing that access breaks the whole site until someone re-authorizes (open Apps Script, run any function, Allow). Name the project something recognizable ("LIC Trade Journal backend").
- **Paste, save, *then* deploy.** A deploy only includes code that was saved (Ctrl+S). If the website behaves like the old version, check that the file in the editor really is the new one.
- **Google Docs gotchas** (already handled in MeetingDocs.gs, noted for future edits): `Paragraph.setText()` returns nothing, so don't chain off it; appended text inherits the previous paragraph's bold/size, so set them explicitly; a doc's last paragraph can't be removed.
- **The web app is public, so it guards itself** (rate limits, ticker checks, Review Desk key). See README → Security. If a member ever sees "busy right now," a limit was hit; it resets within the hour.
- **Edit Links tab = private codes.** Anyone with a code can edit that idea. Don't share the Sheet.
- **Test with a throwaway idea, then clean up three places:** the Submissions row, the Edit Links row, and its section in the meeting doc.

---

## 10. Transfer checklist

Handing this to the club? Two levels:

**Light transfer (club owns the data + AI, builder keeps hosting):**
- [ ] Transfer ownership of the Google Sheet to the club's account
- [ ] Club creates its own Anthropic API key and swaps it into Script Properties → redeploy new version

**Full transfer (club owns everything):**
- [ ] Club forks/copies the repo under its own GitHub
- [ ] Club creates its own Google Sheet + Apps Script with all three .gs files (Section 6A), and turns on the club emails (6C2)
- [ ] Club creates its own Anthropic API key (Section 6B) and Finnhub API key (Section 6B2)
- [ ] Club hosts the site (Section 6C) and sets its own `SHEET_URL` (6D)
- [ ] (Optional) Club sets a `REVIEW_KEY` if it wants the Review Desk (6E)
- [ ] Confirm the loop end-to-end: submit a test trade → it lands in the sheet and the meeting doc → shows on the review desk → `previewIdeasEmail` and `previewMeetingBrief` arrive → synthesis returns and logs

Once the last box is checked, the builder can walk away and nothing breaks. That's the whole point.

## Dec 29, 2026: formula-injection probe (fixed in V26)
Someone outside the club submitted two "pentest-3851" ideas (PRB3851, PRB3852) and a comment on Joel's BE.
PRB3852's thesis was a Sheets formula (`=TEXTJOIN(...)` over the Edit Links and Members tabs), which
Sheets ran, so for a short time the public ideas page could show edit codes and member names/emails.
Fix: `cellSafe_()` in Code.gs puts an apostrophe in front of any website or email text that starts
with = + - @, on every write. The server now sets Status/Notes on new ideas, and edit codes from the
site must be 24+ hex. Joel's BE edit code was replaced; the December codes had already expired.
Also in V26: the plain trade-list GET (no action) now needs the committee key (only the hidden Review
Desk used it); the Date field must be YYYY-MM-DD.
