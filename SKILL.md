---
name: missed-call-textback
description: Design and install a CASL-compliant missed-call text-back and lead follow-up system for local service businesses — bilingual FR/EN SMS templates, consent-proof CRM logging, and hard stop rules. Built for GoHighLevel-style stacks.
version: 1.0.0
tags: [automation, sms, crm, local-business, compliance, casl, gohighlevel, bilingual]
author: KABSIS
---

# Missed-Call Text-Back + Lead Follow-Up (CASL-first, bilingual)

## What This Skill Does

Teaches the agent to design, configure, and audit a two-workflow system that recovers
revenue a local service business already earned but keeps losing:

1. **MC-01 — Missed-Call Text-Back.** When an inbound call is missed, the caller receives
   one short, identified bilingual SMS within a minute, an opportunity is created in the
   CRM, and the team is notified.
2. **LF-01 — Lead Follow-Up.** Authorized leads receive a short J+1 / J+3 / J+7 sequence
   that stops the instant it is no longer useful: reply, booking, opt-out, or closed file.

The system is compliance-first. It is built for Canada's Anti-Spam Legislation (CASL):
**the CRM never infers express consent — it records consent that was actually obtained**,
every message identifies the business and offers withdrawal, and every send is provable
from the CRM record.

## Prerequisites

- A CRM/automation platform with SMS workflows (the reference build uses GoHighLevel:
  sub-account per client, LC-Phone or Twilio number). The logic ports to n8n + a
  Canadian SMS provider if the owner prefers a sovereign stack.
- One sending number per client, verified in the client's own sub-account before any
  real send (number, routing, costs, opt-out handling, logs).
- A public compliance page per client: full business identity and contact details,
  reachable from every template via `{{custom_values.compliance_url}}`.
- The business's legal name as a custom value: `{{custom_values.business_legal_name}}`.

## Workflow MC-01 — Missed-Call Text-Back

1. Create the workflow from scratch. Name: `MC-01_Missed_Call_TextBack_v1`.
2. Trigger: Call Details (or the platform's native missed-call text-back for the simple
   case). Filter: direction = inbound, status in (no-answer, busy, failed). Test the
   actual status values in the client's telephony setup — do not assume.
3. Guard (If/Else) — exit immediately if any is true: SMS DND active, no phone number,
   tag `stop_followup` present, or a text-back was already sent inside the dedup window
   (**15 minutes recommended**).
4. Stamp the contact: write last-missed-call date/time and source; add tags
   `src_missed_call` and `wf_textback_active`.
5. Create/update an opportunity: pipeline "Inbound leads", stage "Missed call";
   one open opportunity per contact (no duplicates).
6. Send SMS template **MC-A** from the sub-account's number (below).
7. Internal notification: name, number, time, link to the conversation; assign to the
   owner or the team queue.
8. Follow-up enrollment: add to LF-01 **only if the consent basis authorizes follow-up**.
   Otherwise wait for a reply or obtain express consent first. A missed call opens a
   conversation — it is not a permanent marketing permission.

## Workflow LF-01 — Follow-Up That Stops

Entry is restricted to authorized sources only: form submitted with recorded consent,
survey submitted with equivalent proof, tag added after human qualification, or an
opportunity from an authorized source.

Settings (non-negotiable):

- **Stop on Response: ON**
- Allow Re-entry: OFF while the sequence runs
- Sending window: local business hours only; timezone = the client's sub-account

| When | Action | Pre-send control |
|---|---|---|
| Immediately | Opportunity; SMS L0; team alert | Consent basis, DND, valid number |
| +1 day | SMS L1 (question) | No reply / no booking; file still open |
| +3 days | SMS L3 (booking link) | Same + previous message delivered |
| +7 days | SMS L7 (soft close) | Same; then close the sequence |

## SMS Library (bilingual — fill variables before any send)

If the contact's language is known, branch FR / EN to save segments; otherwise use the
bilingual version.

**MC-A — initial reply**
> Bonjour / Hi, ici {{custom_values.business_legal_name}}. Nous avons manqué votre appel. Comment pouvons-nous vous aider? / We missed your call. How can we help? STOP/ARRÊT pour ne plus recevoir de messages. {{custom_values.compliance_url}}

**L0 — new lead**
> Bonjour / Hi {{contact.first_name}}, ici {{custom_values.business_legal_name}}. Nous avons reçu votre demande. Quel est le meilleur moment pour vous parler? / We received your request. When can we call? STOP/ARRÊT. {{custom_values.compliance_url}}

**L1 — next day**
> Bonjour / Hi {{contact.first_name}}, souhaitez-vous toujours de l'aide? Répondez avec votre besoin et quartier. / Still need help? Reply with what you need and your area. — {{custom_values.business_legal_name}}. STOP/ARRÊT.

**L3 — booking**
> Nous pouvons vous rappeler ou vous laisser choisir une plage ici / We can call you or you can choose a time here: {{custom_values.booking_url}} — {{custom_values.business_legal_name}}. STOP/ARRÊT.

**L7 — soft close**
> Dernier suivi / Final follow-up de {{custom_values.business_legal_name}}. Nous fermons la demande pour l'instant. Répondez OUI/YES pour reprendre. STOP/ARRÊT.

## Signal Handling (operations table)

| Signal | Automation | Human action |
|---|---|---|
| STOP / ARRÊT / unsubscribe | SMS DND on, opt-out tag, contact withdrawn | No further commercial messages, ever |
| OUI / YES | Stage "Replied", task created | Reply inside the team's SLA |
| URGENCE / EMERGENCY | High-priority alert | Immediate human callback |
| Booking link used | Stage "Booked", sequence stops | Confirm the appointment |

## Compliance Rules (CASL) — the heart of this skill

- Record **proof**, not assumptions: consent type, source, date/time, and the exact
  message or form that produced it, on the contact record.
- Every template identifies the business and carries STOP/ARRÊT plus the compliance URL.
- A text-back answers the caller's own call; it does not create a marketing list.
  Commercial follow-up needs its own consent basis (see MC-01 step 8).
- STOP and ARRÊT are tested monthly, end to end, in both languages.
- Before go-live, the business (or its counsel) validates the message texts and the
  legal basis. This skill is an operational blueprint, not legal advice; the client
  remains responsible for its own compliance.

## QA Checklist (run before go-live and monthly)

- [ ] Test call from an outside number → text-back received < 1 min, opportunity created once
- [ ] Second missed call within 15 min → no duplicate SMS (dedup works)
- [ ] Reply STOP → DND on, tag set, no further sends
- [ ] Reply ARRÊT → same result in French
- [ ] Contact with DND pre-set → MC-01 exits at the guard, nothing sent
- [ ] LF-01 entry refused for a contact with no consent proof
- [ ] Reply mid-sequence → sequence stops (Stop on Response)
- [ ] Sends only inside local business hours
- [ ] Compliance page loads and shows full legal identity

## Output the agent should produce

When asked to install this system for a business, deliver: the two workflow definitions
(step-by-step, platform-specific), the five filled templates (business name, compliance
URL, booking URL inserted), the CRM field/tag list (`src_missed_call`,
`wf_textback_active`, `replied`, `booked`, `stop_followup`, consent proof fields), and
the completed QA checklist with test evidence — before the first real send.
