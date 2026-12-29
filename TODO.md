# Investment Club Trade Journal — TODO / State

Live at: https://lakewood-investment-club.netlify.app (Netlify, auto-deploys from GitHub `main`)
Last updated: Oct 1, 2026

## The monthly cycle (agreed with Bob and members, Oct 1 2026)

Club meets the **2nd Wednesday** of each month.

Matches Bob's "Trade Journal Club Flow" (Oct 1 2026):

1. Members submit Trade Journals on the website (drafts autosave on their device; how-to PDF on the home page).
2. Each submission is copied into **that meeting's Google Doc** ("LIC Meeting — October 2026"), shared so anyone with the link can comment.
3. **Friday before, ~8am:** ideas-for-review email (list + doc link + doc PDF) to the **Members** tab.
4. Members comment in the doc through the evening before; everyone sees comments live (how-to-comment PDF on the home page).
5. **Meeting day, ~7am:** all comments (verbatim, by stock) + Claude's neutral discussion points, emailed (HTML + PDF).
6. Meeting runs under Robert's Rules, prioritized by President / Treasurer / Secretary; decisions recorded on the Review Desk.
7. AI summary of the meeting's decisions → follow-up email/PDF. **Not built yet.**

## ✅ Done & live
- [x] Submission form matching the club's paper template; Auto-fill (Finnhub), "Help me get started" questions, "how did this land on your radar"
- [x] Google Sheet backend (JSONP reads + writes); Review Desk with Approve/Watch/Pass + notes
- [x] AI synthesis in facilitator mode (never grades or recommends); archives to **Synthesis Log**
- [x] Pre-meeting digest email button (DIGEST_TO / owner)
- [x] Light theme by default, Dark toggle, 18px base text, contrast checked
- [x] Netlify linked to GitHub — push to `main` = live
- [x] How-to-submit PDF (`How-to-Submit-a-Trade-Journal.pdf`) linked on home page
- [x] **Meeting docs** (`MeetingDocs.gs`) — one Google Doc per meeting, auto-created, every submission appended; home page card links the upcoming doc (Oct 1, backend V20)
- [x] **Members** tab in the Sheet (Name, Email, Role, Gets Club Emails Y/N, Notes)
- [x] How-to-comment PDF (`How-to-Comment-in-the-Meeting-Doc.pdf`) linked on home page
- [x] **Club emails** (`Brief.gs`): Friday ideas-for-review + meeting-day brief (comments + AI discussion points). Needs one-time setup (below)
- [x] **Save as draft**: form autosaves on the device, "Welcome back" restore, Save draft button (Bob's request)

## 🔨 Next up
- [ ] **Set up the new Brief.gs**: paste over the old one → run `previewIdeasEmail` and `previewMeetingBrief` (approve prompt, read both in your inbox) → run `installClubEmails`. First sends: ideas **Fri Oct 9**, brief **Wed Oct 14** morning.
- [ ] Fill in the **Members** tab with Bob's email list (Bob's email is blank)
- [ ] **Post-meeting follow-up**: AI summary of the meeting's investment decisions (from the Review Desk) → follow-up email/PDF to Members
- [ ] Later (Bob's "future thoughts"): AI review of existing holdings; portfolio structure and sector composition (Holdings Tracker sheet exists)
- [ ] Update `guide.html` + quick-guide PDF for: Help me get started, "how did this land", Dark button, meeting doc
- [x] Security pass (Nov 20): Review Desk locked behind Script Property `REVIEW_KEY` (unset = off; `clubhouse` removed), rate limits on submit/AI/auto-fill/digest, ticker checks, field caps, seed loaders removed

## 🧹 Housekeeping (Brooks, in Apps Script)
- [x] Rename the project from "Untitled project" to **LIC Trade Journal backend** (Oct 1)
- [x] Delete `Tester.gs` (Oct 1)
- [x] Clear practice data: Submissions, Synthesis Log, October doc, test brief PDF (Oct 1)
- [ ] Optionally move the meeting docs / Sheet to a club account later (currently owned by bdgroves1970@gmail.com)

## 🗓️ Design with the group
- [x] **Edit links for submissions** (Nov 20, 2026, after Terry asked to update LRCX; backend V22): every submission gets a private "Edit my idea" link, emailed to the member (name matched in Members; unknown names go to Brooks to forward) and shown on the confirmation screen. Edits allowed until 7 am meeting day; Submissions row updated, a ✏️ note added under the idea in the doc (nothing overwritten), "Updated" note on the ideas page. Codes live in the **Edit Links** tab. Run `sendEditLinksForThisMonth` for ideas sent before links existed, or `sendEditLinkFor_('TICKER')` via a one-line wrapper for one idea. Ticker, company and member name can't be edited. **Withdraw / Put it back** on the edit page (Nov 21, after Terry asked about delete): crossed out in the doc, off the ideas page and all emails.
- [ ] Maybe later: let people edit their own website comments. Waiting to see if anyone asks (Nov 13). Until then, Brooks fixes them in the Comments tab and the Doc.
- [ ] "Find the funds" — pair each buy with a funding decision
- [ ] Track executed/held positions over time (Holdings Tracker sheet exists in Drive)
- [ ] Capture spontaneous ideas raised during meetings

## 🔑 Key facts (don't lose these)
- **Live Apps Script deployment:** `AKfycbw2rDPXhk1DpvrvihaEZQW-…` (V26 as of Dec 29, 2026: edit links, security pass, withdraw, formula blocking). This is `SHEET_URL` in `app.js`. Older `AKfycbxSCx…` is dead.
- **Only update via New *version*** (Deploy → Manage deployments → ✏️ → Version: New version → Deploy). Never "New deployment".
- **Code.gs, MeetingDocs.gs, Brief.gs** must all exist in the Apps Script project. The repo copies are the source of truth; paste them in, Ctrl+S, then redeploy (Brief.gs alone doesn't need a redeploy — it runs on a timer).
- **Script Properties:** `ANTHROPIC_API_KEY` (since Nov 16, 2026 this is the Console key named **lic-club**; its own line in Console → Usage), `FINNHUB_API_KEY`, optional `DIGEST_TO`, and `MEETING_DOCS_FOLDER_ID` (set automatically).
- **Sheet tabs:** Submissions · Synthesis Log · Members · Meeting Docs · Comments · Decisions · Edit Links (private edit codes; never share).
- **Drive:** folder "LIC Meeting Docs" holds each month's doc and each meeting-day brief PDF.
- **Don't revoke** the project's access in Google Account → Third-party apps; the whole site stops working (see README).
- Repo: `github.com/bdgroves/investment-club`. Docs: README (Edit links, Security), HANDOFF (setup + gotchas).
