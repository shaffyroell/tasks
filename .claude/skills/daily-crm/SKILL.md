---
name: daily-crm
description: Enrich the existing HubSpot pipeline with conversation context, then email a stale-deal brief to shaffy@myswimscore.com. Sweeps every deal at "Reply (to-be-enriched)" and fills its touch-tracking fields from Smartlead (campaign email) and Heyreach (LinkedIn) (who spoke last, whether SwimScore has replied yet, first reply on each side, channel), links every thread participant's contact record to the deal (creating one, search-first, only if genuinely new), then reads every Gmail message from the last 24 hours — inbox and sent, for shaffy@myswimscore.com — reconciling a thread count so none go unlogged, and attaches each lead-related email thread to its deal as a single full-thread note that is updated in place as the thread grows. Then audits every open pipeline deal with an empty initial_reply_ss against Smartlead and Heyreach to catch replies that were sent but never logged — this reply-owed list is the workflow's key metric. Then checks the Shopify website contact form for new B2B enquiries. Ends by emailing shaffy@myswimscore.com the deals with no touchpoint in 4+ days, split by owner (Alex / Shaffy) and ranked by who to contact first. Runs several times a day; every write is idempotent. This workflow NEVER moves a deal between stages and NEVER edits an existing contact's fields, and creates a deal in exactly one case — a Shopify contact-form enquiry with no existing deal; campaign replies get their deal from a separate automation.
---

Enrich the existing pipeline. Config: committed `hubspot.json`. Open with the
source preflight below, then work the five steps in order.

## Source preflight — every source must actually be read (added 2026-12-21)

Smartlead, Heyreach and Gmail are all connected. A run that only *assumes* it
checked them is worthless. Before step 1, make one real read against each and
record the result in the digest:

| Source | Preflight call | Must cover in the run |
|---|---|---|
| **Smartlead** | `get_email_accounts` (also gives our live sending mailboxes) | every deal's full `email_history`, both directions |
| **Heyreach** | `get_conversations_v2` limit 100 | **every** conversation, paged to the end (`offset` += 100 until `totalCount` is reached), not just the newest page |
| **Gmail inbox** | `in:inbox newer_than:1d` | every thread in the window |
| **Gmail sent** | `in:sent newer_than:1d` | every thread in the window |
| HubSpot, Shopify form, Gmail send | a cheap read | as in steps 1-5 |

- If a tool is not loaded, search for it with ToolSearch using the server's
  name (e.g. `Smartlead`, `Heyreach`). Servers can still be connecting when a run
  starts. Wait and retry (3 tries, ~30 s apart) before treating it as down.
- **If a source is still unreachable after retries, that is the headline.** Put
  it in the first sentence of the brief and the run's notification. Then fall
  back to (in order): the reply text the deal-creation automation saves in the
  deal `description` (`Email:` / `Reply:` lines). This is verbatim lead text and is
  valid for `initial_reply_lead`, `last_message`, `lemlist_campaign_reply`
  (`Campaign:` line) and `b2b_type`. Then Supabase `smartlead_reply_log`, and say
  how old it is. Never leave a field blank that the description already answers.
- The digest gets a **Sources** line: each source, read OK / failed, and how
  much was covered (e.g. `Heyreach 260/260 conversations`,
  `Smartlead 26/26 intake deals + 20/20 reply-owed`).

## What this workflow is

Its job is to put **context** on deals that already exist, and then email Shaffy
which ones have gone quiet. It adds notes and fills fields. The one thing it
creates is a deal for a website contact-form enquiry that has none (step 4),
because nothing else is watching that channel.

Its single most important number is the **reply-owed list** — every deal where
`initial_reply_ss` is empty, meaning nobody has logged a SwimScore reply to the
lead's first message. Steps 1 and 2 only refresh that field for deals they
happen to touch; step 3 exists specifically to verify it pipeline-wide against
Smartlead and Heyreach, because a logging gap on an older deal reads exactly like a real one and
sends someone chasing a reply that was already sent.

## Hard rules — no exceptions, ever

1. **Never set or change `dealstage`.** Not on a positive reply, not on a
   confirmed call, not on a signed agreement, not on a flat decline. A deal's
   stage is Shaffy's to move, by hand, always. If the conversation has clearly
   outgrown its stage, say so in the digest — never act on it.
2. **Never create a deal — with exactly one exception: a Shopify contact-form
   enquiry (step 4).** A separate automation already creates a deal the moment a
   campaign reply lands, so a Smartlead, Heyreach, or Gmail lead with no deal is
   information for the digest, not a gap for this workflow to fill. The website
   contact form is the one channel no automation watches, so it is the one place
   this workflow creates.
3. **Never edit an existing contact's fields.** Creating a contact or company is
   allowed, but only search-before-create, exactly like company backfill (step
   1i) — reuse on match, create only when nothing exists anywhere for that email/
   domain. See "Contact linking" below for the contact case. A blind create risks
   duplicates, confirmed in production for companies — hold contacts to the same
   discipline.
4. **Never set or clear a deal's owner.** Shaffy assigns ownership by hand while
   a deal sits at Reply (to-be-enriched); that is a human judgement about who
   picks the lead up. Leave whatever is there alone — including blank. **Report
   the blanks** rather than filling them: unassigned deals get their own section
   in the email brief (step 5) so they can be assigned.
5. **Safe to re-run.** This runs several times a day. Every write below is
   idempotent — dedup before you write, and a second run in the same hour must
   produce no duplicate notes and no churn.

## Step 1 — Sweep every deal at "Reply (to-be-enriched)"

Pull **all** deals at stage `4154315512` (`pipelines.clinicPartnerships.stages.replyToBeEnriched`),
not a sample. For each one, work it end to end before moving on.

**a. Read the actual conversation first.** Never derive a field from what
HubSpot already stores — the stored value is exactly what you are verifying, so
trusting it is circular and will carry an old error forward forever.

- **Smartlead** (campaign email) — `get_lead_by_email` on the deal's contact
  (and any colleague at the same domain), `get_campaigns_by_lead_id`, then
  `get_campaign_lead_message_history` for **every** campaign the lead is in —
  the *full* `email_history`, both directions. One master-inbox item is one lead
  in one campaign, so the same clinic in two campaigns is two histories: take the
  newest message across all of them, and never count the second campaign's sends
  as follow-ups on the first. For a cheap first pass, Supabase
  `public.smartlead_reply_log` (project `ngfffsonprudcaybzggz`, written nightly
  by `daily-outreach-stats`) already holds each reply with `we_replied` /
  `we_replied_at`; cover anything since last night with
  `fetch_master_inbox_replies` (`filters.replyTimeBetween`,
  `fetch_message_history` true).
- **Heyreach** (LinkedIn) — `get_conversations_v2` to find the lead's
  conversation (page to the end), then `get_chatroom` for the full message list.
  Heyreach wants the full `https://www.linkedin.com/in/<slug>/` URL with the
  trailing slash; stored values are sometimes bare slugs — look them up in
  Supabase `campaign_leads_master.linkedin_url`, then
  `heyreach_campaign_leads.profile_url`.
- **Both are read-only here.** Never reply, pause, stop or unsubscribe anyone in
  Smartlead or Heyreach — cross-channel stops belong to `daily-outreach-stats`.
- Filter noise before treating anything as a reply: Smartlead counts
  auto-replies and out-of-office as replies (`Automatic reply:`,
  `Thank you for your email`, `We will get back to you shortly`,
  `Thank you for contacted...`). Read the body.

**b. Decide direction from the message itself, never from a tool's tag.**

- Smartlead: `email_history` type `SENT` is ours, `REPLY` is theirs. Smartlead
  stops the sequence the moment someone replies, so a `SENT` after a `REPLY` is a
  person at SwimScore answering, not an automated step.
- Heyreach: the sender on each message. Ours is the LinkedIn account running
  the campaign.
- Our side for email is `shaffy@`, `info@`, `alex@myswimscore.com` and **every
  mailbox Smartlead sends from**. Get the live set once per run with
  `get_email_accounts` (page until a short page) — never a hardcoded domain
  list, since the sending domains rotate and our own chases start reading as
  their replies.

When in doubt, read the body and the signature. Who actually typed this?

**c. Set the touch-tracking fields** (`touchTracking.fields`), all of them, in
one edit, recomputed from the read above:

| Field | What goes in it |
|---|---|
| `last_touch_date` | Date of the true last message from **any** source — Smartlead, Heyreach, Gmail, or a Calendly booking/acceptance. |
| `last_touch_direction` | `Inbound` if the lead spoke last (a Calendly acceptance counts as Inbound), `Outbound` if we did. |
| `last_message` | Literal text of that last message, prefixed `Client: ` or `SwimScore: `. If the true last touch is a calendar acceptance with no text, describe *that* event — never leave an older message sitting here. |
| `initial_reply_lead` | The lead's chronologically **first** reply to our outreach, verbatim, **no prefix**. Even if it is one word. Do not skip a short reply to record a later, meatier one — that also corrupts `time_to_first_reply_hrs`. Set once. |
| `initial_reply_ss` | Our reply *to that first reply* — not our original cold email — verbatim, **no prefix**. **Leave empty if we genuinely have not answered yet.** Empty is a deliberate flag meaning a reply is owed; it drives the digest and the step-3 ranking. |
| `time_to_first_reply_hrs` | Hours between those two. Blank while `initial_reply_ss` is blank. |
| `reply_channel` | Acquisition channel (`email` / `linkedin` / `call`). Set once, at first enrichment. A later call never rewrites this to `call`. |
| `lemlist_campaign_reply` | Smartlead or Heyreach campaign name the reply came from, if traceable. (Legacy property name — keep it.) |

The `Client:`/`SwimScore:` prefix belongs on `last_message` **only** — the
property name already tells you who sent the other two.

**d. Always check Calendly.** Search Gmail for `from:notifications@calendly.com`,
`from:teamcalendly@send.calendly.com`, or `subject:"Accepted:"` for this contact.
A booking is often the true last touch when no message has moved.

**e. Search Gmail domain-wide, not per-person** —
`(from:@theirdomain.com OR to:@theirdomain.com) in:anywhere`. Colleagues at the
same clinic correspond too, and a single-address search has missed real activity
in production. Fall back to a single address only on a personal domain
(gmail.com, yahoo.com, …). `in:anywhere` already covers Sent. Any SwimScore
sender counts as a real outbound touch even when Shaffy is only cc'd —
`info@myswimscore.com`, `elara.k@maleswimscore.com`,
`stewart.hill@checkswimscore.com`, `syb@myswimscore.com`, and the rotating
campaign aliases. Many Smartlead mailboxes never cc Shaffy at all, so zero Gmail
results for a Smartlead-sourced lead is a real answer, not a broken search.

**f. Attach the conversation as a note** — one note per thread, per the note
rule below (shared with step 2).

**Every field, every touched deal.** Steps c and g together are the full field
set: `last_touch_date`, `last_touch_direction`, `last_message`,
`initial_reply_lead`, `initial_reply_ss` (only if we really replied),
`time_to_first_reply_hrs`, `reply_channel`, `lemlist_campaign_reply`, `b2b_type`,
`orders_pm`, `amount`, `description`, `hs_next_step`, plus company and every
participant contact linked. After writing a deal, re-read it. Any of these still
blank needs a one-line reason in the digest (e.g. "Calendly booking, no written
reply", "no b2b_type option fits: naturopath"). A blank with no reason is a gap,
and the run is not done.

**g. Fill the qualifying fields**, unless the reply is a clean decline (then
just note it and move on — a dead lead is not worth enriching):

- `b2b_type` — what the practice actually is, from the reply or the company
  itself: IVF clinic, Acupuncture Fertility, TRT and men's health, Egg-freezing,
  Fertility guidance, Urologist, OB/GYN, Family Doctor. Leave unset only if
  genuinely unclear.
- `orders_pm` — closest bucket if the thread names a volume, else `1-5`. Never blank.
- `amount` — `2500` if not already set to something real. Never overwrite a real value.
- `description` — max 2 sentences, it renders on the board card.
- `hs_next_step` — a dated log, newest first: `M/D: <what happened>. Next step: <action>`
  (no year, no leading zeros). Prepend a new line; keep the 4 most recent; if the
  deal is touched twice in one day, replace that day's line rather than stacking.

**h. Note whether the deal has an owner.** Do not set one. Collect every deal at
this stage with `hubspot_owner_id` blank — they go in the "needs assigning"
section of the email brief so Shaffy or Alex can pick them up.

**i. Backfill the Company if missing.** **Search by the contact's email domain
first** — a blind create made 5 duplicate companies in one live run. Reuse on
match; create and associate only if nothing exists. Skip entirely for personal
domains (`orgLinking.personalDomains`) and flag those in the digest instead.

**j. A clean decline** — "not interested", "unsubscribe", "no thank you",
"stop", "remove me" — gets a note explaining why it reads as a decline, and a
**suggestion** of Closed Lost in the note and the digest. Never set it. A soft
"not now" (service unavailable in their state, revisit next quarter) gets the
same treatment suggesting Interested (not now). Anything negative-but-ambiguous
— a vague brush-off, a deflection to a colleague — gets a `[flag-uncertain]`
note and its own line in the digest.

## Step 2 — Every Gmail message from the last 24 hours

Read **all** of Shaffy's mail in the window, not a filtered subset:

- `in:inbox newer_than:1d` **and** `in:sent newer_than:1d` — sent matters on its
  own, because a follow-up he sent that has not been answered never appears in
  the inbox, and missing it produces a false stale flag in step 5.
- Threads where he is only cc'd (`cc:shaffy@myswimscore.com`) and threads from
  the team senders listed in step 1e — these carry pipeline news constantly.

**Never trust `search_threads`' inline message array.** It silently truncates
long threads — in production it returned 4 of a real 16-message thread, hiding
weeks of activity including the actual last touch, with no error. For any thread
that looks like a running exchange, call `get_thread` on the threadId. If the
response overflows to a file, read it with
`jq '[.messages[] | {date, sender, toRecipients, ccRecipients, subject, snippet}] | sort_by(.date)'`
and take the true last message. One extra call is cheap.

For every thread that concerns a lead: find its deal (contact email first, then
company domain — a deal is often linked to a colleague or to the company alone).
Attach it per the note rule, and recompute that deal's touch-tracking fields
(step 1c) from the thread's true latest message.

**If a lead's thread has no deal anywhere, do not create one** — unless it is a
contact-form enquiry, which step 4 handles. List it in the digest under "no
matching deal" so Shaffy can look. That is the whole response.

**Calendly and DocuSign notifications are touchpoints, not noise — never bucket
them as "system/calendar notification noise" and exclude them by sender pattern
without opening them.** A Calendly acceptance/booking notification or a DocuSign
signature-completed notification documents a real client action; it is exactly
the event `last_touch_date` / `last_touch_direction` / `last_message` exist to
capture (step 1c/1d, `calendarEventFormat`). Open every one, find the deal it
belongs to (contact email, then company domain), and recompute that deal's
touch-tracking from it — using the calendar-event description when there is no
message text. This is a hard requirement found violated in production on
2026-08-19: an entire run bucketed ~57 threads as "system/calendar/billing
notification noise" by sender pattern and excluded them wholesale, which meant
any Calendly booking or DocuSign signature in that batch never updated its
deal. The **only** administrative sends safe to exclude by sender pattern
without opening them are ones with no client on either end: SwimScore's own
internal team calendar invites, Mercury/banking notifications, HubSpot's own
system emails, and generic Google account/security notifications.

**Account for every thread the searches return — this is not optional.** Treat
the combined result of `in:inbox newer_than:2d`, `in:sent newer_than:2d`,
`cc:shaffy@myswimscore.com`, and the team-sender searches (1e) as a checklist,
not a sample. Every thread on it must end this step in one of three states:
touched (note attached/updated, touch-tracking recomputed), explicitly excluded
with a one-line reason (not lead-related, internal, warmup, duplicate of a
thread already handled), or listed under "no matching deal." Before moving to
step 3, count the threads the searches returned and the threads accounted for
in the digest (touched + excluded + no-matching-deal) — **the two counts must
match.** A silent gap between them is exactly how eight real client threads —
NP Modalities, OKC Fertility, Awakin Men's Health, Ares Men's Health, CycleScript,
Wellbar Co, Wellness Culture, Perrenia Wellness — went unlogged in production on
2026-08-19 despite matching this exact search, while the run's own digest
reported a clean spot-check. If the count doesn't match, go back and process
what's missing before finishing — do not report completion on a partial pass.

## The note rule (steps 1 and 2 both)

**One note per email thread, holding the full thread, updated in place.**

- Start the note body with a stable identity line so re-runs can find it:
  `[hubspot-ingest] Thread: <source>:<threadId>` — e.g. `gmail:1a018ad161ee`,
  `smartlead:<campaignId>-<leadId>`, `heyreach:<conversationId>`. Follow it with
  `Latest: <M/D> <Client|SwimScore>` so you can tell at a glance whether the
  note is current.
- Below that, the full thread in chronological order, each message labelled with
  its date and sender.
- **Before writing, search the deal's existing notes for that identity line.**
  This lookup is verified working — search `notes` with a filter of
  `hs_note_body CONTAINS_TOKEN "<source>:<threadId>"` (e.g. `gmail:1a01374593cf1472`);
  it returns the one matching note. Read its `Latest:` line to decide what to do:
  - No note for this thread → create it.
  - Note exists and its `Latest:` already matches the thread's newest message →
    **skip. Change nothing.** This is the common case on a re-run.
  - Note exists but the thread has newer messages → **update that note in place**
    so it carries the full current thread, and refresh the `Latest:` line.
- **Never create a second note for a thread that already has one.** Multiple
  distinct threads on one deal each keep their own note.

**Backfill `b2b_type` on any deal you touch, at any stage.** Not just intake
deals. Deals leave Reply (to-be-enriched) fast, so a type set only there means
most of the pipeline never gets one — a live check found it filled on 11 of 46
open deals, which makes the type split in step 5 mostly guesswork. If a deal you
are touching has `b2b_type` blank and the thread or company makes the answer
clear, set it. Leave it blank only when genuinely unclear; never guess to fill it.

## Contact linking (steps 1 and 2 both)

**Every real participant in a touched thread must be associated with the deal —
not just the one contact HubSpot happened to attach when the deal was created.**
A deal often carries only the first person who ever replied; a colleague who
joins the thread later (a practice manager, another provider at the same clinic)
frequently has no association to the deal at all, which then hides their
messages from a Smartlead/Gmail domain search on a later run.

For every distinct external sender or addressee on a thread you touch (steps
1a/1e/2) — skip SwimScore's own addresses:

- **Search HubSpot contacts by email first.** Reuse on match.
- **Found, not yet associated with this deal** → associate the existing contact
  record with the deal. Never edit its existing fields (hard rule 3).
- **Found, already associated** → nothing to do.
- **No contact record exists anywhere for that email** → create one (firstname/
  lastname/email pulled from the thread signature, nothing invented) and
  associate it with the deal and, if one exists, the company. Search-before-
  create — the same discipline as company backfill (1i); a blind create risks
  duplicates.

Run this on every deal a run touches, in both step 1 and step 2 — not just
intake deals — same reasoning as the `b2b_type` backfill above: skipping it
anywhere outside step 1 means most of the pipeline never gets fully linked.

## Step 3 — Reply-owed audit: verify `initial_reply_ss` against Smartlead and Heyreach, pipeline-wide

This is the workflow's key metric, added 2026-08-20. `initial_reply_ss` empty
means "nobody has logged a SwimScore reply to this lead" — Shaffy and the team
try to reply immediately, so on most deals an empty field is far more likely to
be a **logging gap** than an actual unanswered lead. Steps 1 and 2 only refresh
this field for deals they happen to touch (Reply-to-be-enriched, or a thread
that landed in the last-24h Gmail window) — a deal sitting further along the
pipeline with no recent Gmail activity can carry a stale, wrongly-empty value
indefinitely. This step closes that gap directly.

**Scope:** every OPEN deal in the Clinic Partnerships pipeline —
`dealstage NOT IN staleFollowUp.excludeStages` (Closed Lost, First order placed,
Actively ordering, No orders L3M) — not just Reply-to-be-enriched.
(`replyOwedAudit.scope` in hubspot.json.) Re-checking a deal step 1 already
verified today is redundant but harmless; it keeps this one rule instead of two.

**Filter:** `initial_reply_ss NOT_HAS_PROPERTY` (blank).

**Check sources: Smartlead, Heyreach and Gmail.** For each matching deal:

- **Smartlead** (email deals) — `get_lead_by_email` on the contact and any
  colleague at the domain, `get_campaigns_by_lead_id`, then
  `get_campaign_lead_message_history` for **every** campaign. A `SENT` after
  their first `REPLY` is our reply. `smartlead_reply_log.we_replied` is a fast
  first check but only as fresh as last night's run, so confirm a `false` there
  against Smartlead itself.
- **Heyreach** (LinkedIn deals) — `get_chatroom` on the lead's conversation. A
  message from our account after their first message is our reply.
- **Gmail** — the domain-wide search from step 1e. Once a lead replies, the
  conversation often moves to Shaffy's Gmail, so a silent campaign thread does
  not mean nobody answered.

Check both Smartlead and Heyreach when a deal could have either channel.

**If a genuine SwimScore reply is found** (a real reply to the lead's first
message — verbatim, no prefix, never a placeholder like `"SwimScore replied"`):
the stored empty field was **wrong**, not a gap to fill with new judgement —
correct it.
- Set `initial_reply_ss` to the literal reply text.
- Recompute `time_to_first_reply_hrs` from the two real timestamps.
- Refresh `last_touch_date` / `last_touch_direction` / `last_message`
  (`touchTracking.fields`) from whichever event is now the true latest.
- Attach or update the thread note per the note rule (identity line
  `smartlead:<campaignId>-<leadId>` or `heyreach:<conversationId>`) — an audit
  pass never skips the note.
- Log it: deal name, how long the reply sat unlogged, who replied and when.
  This is the actual point of the step — it tells Shaffy which deals were a
  logging gap already handled vs. which ones genuinely still need a reply, so
  follow-up chases the right list.

**If no SwimScore reply is found in Smartlead, Heyreach or Gmail:** the empty field is correct. Leave
it exactly as-is — do not write anything, do not guess, do not assume "we
probably replied." This deal genuinely belongs on the reply-owed list.

**Never infer a reply happened because "the team usually replies fast."** That
assumption is exactly what this audit exists to verify, not a substitute for
checking. Only real Smartlead, Heyreach or Gmail content counts as evidence.

## Step 4 — Shopify contact form (the one place deals get created)

Read **only** the website `"New customer message"` contact-form submissions.
They arrive as emails to `info@myswimscore.com`, so the step-2 sweep will
surface them — but check them deliberately here, because they are the one
inbound channel no automation is watching.

**Do not read Shopify orders or customers.** Those are B2C patient purchases and
are out of scope for the pipeline entirely.

For each submission in the window:

1. **Keep only B2B intent** — a clinic, practice, or partner asking about
   offering testing to their patients. A patient asking about their own kit,
   their results, or an order is B2C: skip it, do not create anything.
2. **Search hard for an existing deal before creating** — by the sender's email
   on the contact record, and by their company domain, and by any deal linked to
   that company with no contact. Contact-form leads frequently already exist from
   an earlier campaign touch. The common case is that a deal is already there.
3. **Only if there is genuinely no deal anywhere, create one:**
   - pipeline `2314112732`, stage `4154315512` (Reply (to-be-enriched)) — never
     any further along, however warm the enquiry reads
   - `dealname` = the clinic or practice name
   - `amount` = `2500`
   - omit `hubspot_owner_id` entirely. HubSpot may auto-populate an owner anyway;
     per hard rule 4 leave whatever it sets, and name the new deal in the digest
     so Shaffy can reassign it.
4. **Then enrich it in the same pass** — link the company (step 1h), attach the
   enquiry as a note (the note rule), and set the touch-tracking fields with
   `reply_channel` = `email`, `initial_reply_lead` = their enquiry text, and
   `initial_reply_ss` left empty until we have actually answered.

Every deal created here goes in the digest: deal — company — "Shopify contact form".

## Step 5 — Email the stale brief

A deal is stale when its `last_touch_date` is more than **4 days** ago
(`staleFollowUp.thresholdDays`). Scope: open deals in the Clinic Partnerships
pipeline, excluding `staleFollowUp.excludeStages` (Closed Lost, and everything
from First order placed onward — those are customers, not open pipeline).

**Verify before you flag.** Re-check the contact directly with an undated
`from:`/`to:` Gmail search plus Smartlead and Heyreach, and read the actual date of
the last message. Never carry a stale flag forward on the strength of a stored
field or a previous run — that stored field is what you are testing.

**A deal with a future meeting already booked is not stale.** Quiet for a week
because the call is next Tuesday is the system working, not a lead going cold.
Check `hs_next_step` and the thread for a confirmed upcoming date before listing
anything; if there is one, leave it out of the ranked lists and note it under a
short "already booked" line instead. Chasing these is exactly the noise that
makes the brief get ignored.

Send the brief as ONE daily email to `shaffy@myswimscore.com` (`email.dailyRecapTo` in hubspot.json), subject `SwimScore daily sweep — {M}/{D}`, using the Gmail send/draft tool. **Never post to Slack or any shared channel.** Send it once per day: if one with that subject already went out today, do not send a second.

**Group by type, and list every single one.** Two groups: **TRT & men's health**,
and **fertility, IVF & other**. Do not truncate to a top handful and do not
collapse the tail into a "+28 more" count — Shaffy wants the full list, so print
every deal in both groups, oldest first within each.

Type comes from `b2b_type`. It is blank on most of the pipeline, so where it is
unset, infer the group from the deal name and thread and **mark it as inferred**
(a `*` on the confirmed ones is enough) — never present a guess as a stored
value. Close with a one-line count of how many were confirmed vs inferred, so
the gap stays visible until the field is backfilled.

Owner rides on the line rather than splitting the message: mark Alex's deals
(`hubspot_owner_id` `163314964`) with `(A)`; everything else is Shaffy's
(`162479602`). Flag unassigned deals explicitly if any appear.

Also mark, per line, **who spoke last** — a `⬅` where `initial_reply_ss` is
empty or `last_touch_direction` is `Inbound`, meaning they spoke and we went
quiet. Those are the ones to pick up first.

One line per deal: name, days quiet, the markers above, and the single most
useful detail for picking it back up (what they asked, what was promised).

**Open with a "needs assigning" section**, from step 1h: every deal at
Reply (to-be-enriched) with no owner. These are freshly-arrived replies nobody
has picked up yet, so they belong at the top of the message, above the type
groups — a brand-new unassigned reply is more urgent than a deal that has been
quiet a week. Name the deal and the one-line reason it is worth someone's time
(what the lead actually said). Skip the section when the bucket is empty.

## Finish with a digest

- Deals enriched (count, plus anything notable)
- Notes created vs. notes updated in place
- **Deals created from the contact form** — deal — company — the enquiry, and
  whether HubSpot auto-assigned an owner that needs correcting
- **Reply owed** — every deal where `initial_reply_ss` is empty, after the step-3
  audit has run. This is the workflow's key metric and the most actionable thing
  here — it should now be trustworthy pipeline-wide, not just for deals steps 1-2
  happened to touch.
- **Reply-owed audit (step 3)** — how many open deals were checked, how many
  had a real Smartlead/Heyreach/Gmail reply that was missing and got corrected (name each one, with
  how long it sat unlogged), and how many were confirmed genuinely still owed.
  A zero-corrections run is a fine outcome — it means the field was already
  trustworthy — but say so explicitly rather than omitting the section.
- Declines with Closed Lost suggested, and `[flag-uncertain]` deals — each still
  sitting at its current stage, awaiting Shaffy
- **Deals whose conversation has clearly outgrown their stage** — call confirmed,
  agreement signed, portal live — named explicitly, since only Shaffy can move them
- Lead threads with no matching deal
- Companies linked or created
- **Contacts linked to a deal, and any contact created** for a previously-
  unrecorded thread participant
- **Step 2 thread count**: threads returned by the Gmail searches vs. threads
  accounted for (touched + explicitly excluded + no-matching-deal) — must match.
  Break out the excluded bucket: how many were Calendly/DocuSign notifications
  (each individually opened and attributed to a deal, per "Calendly and DocuSign
  notifications are touchpoints, not noise" above) vs. genuine administrative
  noise (internal team invites, banking, HubSpot/Google system mail). Never
  report a single unbroken "notification noise" number.
- **Sources**: Smartlead, Heyreach, Gmail inbox, Gmail sent, each read OK or
  failed, with coverage counts (see the source preflight)
- **Field gaps**: every touched deal still missing a field from the full set,
  with the reason
- Anything the run could not complete, named plainly

## Before you finish — spot-check all eight

1. `last_touch_date NOT_HAS_PROPERTY` across Reply-to-be-enriched deals → should be empty.
2. `initial_reply_ss NOT_HAS_PROPERTY` across the whole open pipeline → after
   step 3 has run, every deal on this list should be one you actually checked
   against Smartlead/Heyreach and confirmed still owed — not one you skipped because it
   wasn't at Reply-to-be-enriched or in the Gmail window.
3. No `initial_reply_lead` / `initial_reply_ss` value starts with a sender prefix
   (`Client:`, `SwimScore:`, or a rep's name like `Katelyn:`), and neither holds a
   placeholder like `"SwimScore replied"` instead of the literal message. Note
   there is no "starts-with" operator — a `CONTAINS_TOKEN` filter on these fields
   returns mostly false positives, so pull the values and eyeball the openings.
   Fix what you find; do not leave it for the next run.
4. No deal changed stage during this run. If one did, say so loudly — that is a bug.
5. The step 2 thread count reconciles (see "Account for every thread the
   searches return" in step 2) — Gmail threads returned equals threads touched
   plus explicitly excluded plus no-matching-deal. If it doesn't, the run is not
   done; go back and close the gap before reporting completion. Do not let a
   clean-looking digest substitute for this count actually matching — that is
   exactly what masked the 2026-08-19 gap. Within the excluded bucket, confirm
   every Calendly/DocuSign notification was individually opened and attributed
   to a deal rather than lumped into "notification noise" by sender pattern —
   that exact shortcut, on the very next run, hid an unknown number of real
   client touchpoints inside a ~57-thread bucket that was never opened.
6. Every open deal that had `initial_reply_ss` blank at the START of step 3 was
   actually checked against Smartlead/Heyreach — not assumed clean because it "probably got
   a reply." Count them: deals checked in step 3 should equal the count from
   spot-check 2 taken before step 3 ran. If a deal was skipped, the reply-owed
   list is not trustworthy yet and the run is not done — this check exists
   because the whole point of step 3 is that an unchecked deal is worthless data.
7. Every source in the preflight was actually read this run: Smartlead,
   Heyreach (paged to `totalCount`, not one page), Gmail inbox and Gmail sent.
   The digest's Sources line shows a count for each. "Assumed checked" is a fail.
8. Re-read every deal you touched and confirm the full field set (step 1,
   "Every field, every touched deal") is filled, or that each blank field has a
   reason in the digest's Field gaps section.
