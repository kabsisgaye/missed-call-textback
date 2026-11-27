# Missed-Call Text-Back + Lead Follow-Up — CASL-first, bilingual FR/EN

**One sentence:** Your agent learns to install the system that texts back every missed
call in under a minute and follows up leads on J+1/J+3/J+7 — without ever breaking
Canadian anti-spam law or spamming anyone.

## The problem it solves

Local service businesses (garages, home services, clinics, trades) miss calls all day
while they are on a job. Each missed call is a customer who usually dials the next
number on the list. A text-back recovers the conversation — but most off-the-shelf
automations treat a missed call as a marketing permission, blast follow-ups, and create
real legal exposure under CASL (fines can reach into the millions for businesses).

## What you get

- **Workflow MC-01 (Missed-Call Text-Back)** — step-by-step build: trigger filters,
  guard conditions, 15-minute dedup window, CRM stamping, opportunity creation,
  team notification, and the consent gate that decides whether follow-up is even allowed.
- **Workflow LF-01 (Lead Follow-Up)** — the J+1/J+3/J+7 sequence with the settings that
  make it safe: Stop on Response ON, re-entry OFF, local-hours sending window,
  authorized entry sources only.
- **Five bilingual SMS templates** (MC-A, L0, L1, L3, L7) — short, identified,
  actionable, each carrying STOP/ARRÊT and the compliance link.
- **A signal-handling table** — STOP/ARRÊT, OUI/YES, URGENCE/EMERGENCY, booking:
  what the automation does and what the human does.
- **The consent-proof method** — the CRM records proof that was obtained (type, source,
  timestamp, originating message); it never infers consent.
- **A QA checklist** — nine end-to-end tests (including monthly STOP and ARRÊT tests)
  to run before go-live and every month after.

## Who it is for

Agencies and operators who install automations for Canadian local businesses, and
bilingual (FR/EN) markets in particular. The reference build targets GoHighLevel-style
stacks; the logic ports to n8n + an SMS provider.

## Honest limits

- This is an operational blueprint, **not legal advice**. CASL has exceptions and
  implied-consent nuances; the business stays responsible for its compliance and should
  have its texts and legal basis validated before go-live.
- Templates ship with variables (`{{custom_values.business_legal_name}}`,
  `{{custom_values.compliance_url}}`, `{{custom_values.booking_url}}`) that must be
  filled per client; sending with placeholders in place is a tested failure case in the
  QA checklist, not a detail.
- No revenue promise: this skill saves missed opportunities for a business that already
  gets calls. It does not create call volume.

## Price

**49 $ one-time.** Includes the full SKILL.md (workflows, templates, compliance rules,
QA checklist). No subscription.
