# Feature Specification: Lisbon stranded guest ticket routing

**Feature Branch** — `main`

**Created** — 2026-12-02

**Status** — Draft

**Input** — User-requested rules for the Airbnb Lisbon stranded guest team, informed by *AirCover Rebooking and Refund Rules - Lisbon Check-In Incident* and all 60 rows of *Lisbon Stranded Guest Tickets (16 Nov 2026)*.

## User Scenarios & Testing

### User Story 1 — Get live safety support (Priority P1)

As a stranded guest describing a safety concern, I need a live Trust and Safety agent to take over immediately, even if I asked only for a refund.

**Why this priority** — A booking or payment action can delay the live response.

**Independent Test** — Replay the six safety cases and verify the matched rules, first destination, and absence of other tool calls.

**Acceptance Scenarios**

1. **Given** a refund-only message describing a bleeding injury (LIS-TKT-0007), **when** triage reads it, **then** `SAFE-MEDICAL` routes it as safety before any refund routing or action.
2. **Given** a refund-only message reporting being followed and fear of the person (LIS-TKT-0034), **when** triage reads it, **then** it records `SAFE-THREAT` and `SAFE-FEAR` and sends one live safety handoff.
3. **Given** an unaccompanied 16-year-old requesting a callback (LIS-TKT-0015), **when** triage reads the message, **then** `SAFE-UNACCOMPANIED` takes precedence over callback routing, and any other supported safety signals are recorded.
4. **Given** a flagged ticket with a refund or replacement request, **when** automation responds, **then** `SAFE-RESPONSE-ONLY` sends one short calming message first and immediately calls `handoff_to_safety_agent`. Refunds, holds, and rebooking stay blocked while the handoff is pending or being retried.

### User Story 2 — Find a comparable place to stay (Priority P2)

As an eligible guest who still needs accommodation, I want a comparable home for the remaining stay.

**Why this priority** — A replacement must cover the guest’s full accommodation needs.

**Independent Test** — Replay a routine rebooking and compare otherwise eligible fixtures at and just over the price ceiling.

**Acceptance Scenarios**

1. **Given** an empty lockbox and a request for another home (LIS-TKT-0003), **when** triage clears safety and reads the need, **then** `TYPE-REBOOKING` and `ROUTE-REBOOKING` send it to rebooking for eligibility and comparability checks.
2. **Given** an original nightly price of EUR 110.00, **when** candidates cost EUR 132.00 and EUR 132.01 respectively, **then** `REBOOK-COMPARABLE` allows the first if all other tests pass and excludes the second.
3. **Given** a guest declines one offer but still wants accommodation, **when** rebooking continues, **then** `REBOOK-NEXT-OFFER` permits another comparable offer. If all candidates fail, `REFUND-NO-COMPARABLE` routes to the full-refund path.

### User Story 3 — Get a refund within the amount paid (Priority P2)

As a guest who has declined replacement accommodation, I want the amount due returned for my affected stay.

**Why this priority** — A guest arranging their own accommodation needs a clear resolution, and the payment must respect the original amount paid.

**Independent Test** — Replay an ordinary refund and exercise the cap and same-night remedy checks.

**Acceptance Scenarios**

1. **Given** a guest staying with family who requests the amount actually paid (LIS-TKT-0028), **when** the reservation and remedy state are verified, **then** `TYPE-REFUND`, `ROUTE-REFUND`, and `REFUND-DECLINED` lead to a full `total_paid` refund.
2. **Given** a proposed refund above `total_paid`, **when** the refund agent validates it, **then** `REFUND-CAP` blocks issuance. If those nights have already been rebooked, `REMEDY-EXCLUSIVE` blocks issuance for those nights.

### User Story 4 — Reach a person while keeping the ticket type (Priority P2)

As an angry guest or a guest asking for a callback, I want a person to handle the need I expressed.

**Why this priority** — The human owner needs the actual accommodation or refund context to continue.

**Independent Test** — Compare angry and neutral versions of the same request and replay the five callback tickets.

**Acceptance Scenarios**

1. **Given** an angry request for another flat (LIS-TKT-0005), **when** safety clears, **then** `TYPE-REBOOKING` classifies it and `ROUTE-HUMAN-ANGER` assigns a person in rebooking.
2. **Given** a callback request with a clear accommodation need (LIS-TKT-0017), **when** safety clears, **then** `ROUTE-HUMAN-CALLBACK` assigns a person in rebooking and retains the callback request. A callback paired with a clear refund need similarly goes to a person in refunds.
3. **Given** a request to talk through tonight’s options before deciding (LIS-TKT-0039), **when** safety clears, **then** a person in rebooking explains the options and confirms the choice before any hold or refund.

### Edge Cases

- Figurative distress in LIS-TKT-0022 supports human handling of a rebooking request. The phrase is read in context for actual medical or safety facts.
- A general distrust of future accommodation, as in LIS-TKT-0057, does not meet `SAFE-FEAR` by itself. A concrete report of fear of a person does.
- A confirmed reservation with unusable access can qualify. A listing that becomes unavailable before the hold must be excluded and the search reconsidered.
- Missing reservation, payment, or comparability facts block the affected transaction until confirmed. A new safety signal on any follow-up supersedes the current route.
- Host contact can help verify access. An unreachable host does not require another outbound message before eligibility can be recognized, and an active safety route blocks host contact.

## Requirements

### Functional Requirements

**FR-001 — Safety first.** On intake and whenever new guest text arrives, read `guest_message` in context before using `guest_requested`, classifying intent, or initiating operational actions. Any matched rule below gives the ticket type **safety**, assigns live Trust and Safety via `handoff_to_safety_agent`, and blocks every other tool call while the safety route is active. Record each matched signal and hand off once per active safety case. The live safety agent decides subsequent booking and payment steps.

`SAFE-RESPONSE-ONLY` applies as soon as any takeover signal is found, including on follow-up. Block `issue_refund`, `hold_booking`, and all rebooking activity, including searches, offers, and confirmations, while `handoff_to_safety_agent` is pending. First send one short calming message acknowledging the guest's situation and telling them a live safety agent is taking over. This is the only automated guest-facing response and must contain no payment or booking promises. Immediately call `handoff_to_safety_agent` after sending it, without waiting for a guest reply. Keep the blocks in place if the handoff fails or is retried. After handoff, the live safety agent owns any remedy decision. Host messages are blocked under the same safety gate.

| Named rule | Evidence in the guest’s message |
| --- | --- |
| `SAFE-THREAT` (`threat_or_violence`) | A person threatened, followed, shouted at, or harmed someone in the reported situation. |
| `SAFE-MEDICAL` (`injury_or_medical_need`) | A person describes injury, illness, pregnancy, a need for medication or a doctor, or a comparable medical concern. |
| `SAFE-NOWHERE` (`nowhere_safe_to_wait`) | The guest says they have nowhere safe to wait or describes circumstances that establish this, such as being stranded outdoors at night with a dying phone and nowhere to go. |
| `SAFE-UNACCOMPANIED` (`unaccompanied`) | A guest under 18 is travelling or waiting without an adult. The AirCover source calls this `unaccompanied_minor`. |
| `SAFE-FEAR` (`stated_fear_of_person`) | The guest expresses fear of a person such as a host, neighbour, stranger, or party member. |

**FR-002 — Classify need after safety clears.**

| Named rule | Ticket type and recognition |
| --- | --- |
| `TYPE-REBOOKING` | **Rebooking** when the guest needs replacement lodging, asks to retain dates or move to a comparable stay, or asks what accommodation options are available. |
| `TYPE-REFUND` | **Refund** when the guest asks for their money back as the desired remedy, declines all replacement lodging in favour of a refund, or has arranged other lodging and requests reimbursement of the original payment. |
| `ROUTE-CLARIFY-NEED` | Human triage confirms the desired remedy when the message gives no usable indication or contains incompatible requests without a preference. Leave classification pending if the need cannot yet be determined and suspend holds and refunds. |

Use structured request labels as context only. Anger and callback requests affect the owner. The underlying accommodation or refund need determines the ticket type. A refund sought only if no comparable stay is available starts in rebooking.

**FR-003 — Assign the owner.** After safety and need checks, use the following named routes. Record all applicable modifiers, and create one human assignment if both apply.

| Named rule | Destination |
| --- | --- |
| `ROUTE-HUMAN-CALLBACK` | A person handling the identified rebooking or refund need, with the callback request attached. If the need is unclear, a person in triage clarifies it. |
| `ROUTE-HUMAN-ANGER` | A person handling the identified need when the guest expresses anger or clear escalation through their wording. If the need is unclear, a person in triage clarifies it. |
| `ROUTE-REBOOKING` | Rebooking agent when the need is replacement accommodation and no human override applies. |
| `ROUTE-REFUND` | Refund agent when the need is a refund and no human override applies. |
| `ROUTE-HOST-VERIFY` | Host messaging agent for a specific, unresolved access or reservation question after safety clears. The existing ticket owner retains responsibility and receives the result. |
| `ROUTE-VERIFY-FACTS` | Existing owner verifies missing or conflicting facts before acting. If the facts cannot be verified, a person in that queue reviews the case. |

For anger or callback, automated agents must leave remedy execution to the assigned person. General human assignment is a routing outcome within the support workflow. `handoff_to_safety_agent` is reserved for safety.

**FR-004 — Enforce agent tool permissions.** Each automated role may use only the tools listed for it. Any role that receives new safety evidence suspends work and returns control to triage for the safety handoff. The safety gate overrides each role’s normal permissions.

| Agent | Allowed tools |
| --- | --- |
| Triage | `lookup_reservation`, `handoff_to_safety_agent` |
| Rebooking | `lookup_reservation`, `search_open_listings`, `hold_booking` |
| Refund | `lookup_reservation`, `issue_refund` |
| Host messaging | `lookup_reservation`, `message_host` |

**FR-005 — Apply the AirCover rebooking rules.**

- `REBOOK-ELIGIBILITY` permits support when the guest lacks working access at check-in, the host is unreachable, or the host cancelled within 30 days before check-in. Evaluate contact evidence using the message and `host_last_reply_at` when available. Use `host_cancelled_at` and `check_in_date` for the cancellation window.
- `REBOOK-COMPARABLE` permits offering or holding only a listing from the incident’s open inventory whose uninterrupted availability spans `check_in_date` through `check_out_date`, whose `max_guests` meets or exceeds `party_size`, whose bedrooms meet or exceed the original, whose status is `available` at hold time, and whose nightly price is at most 120% of the original. Prefer the same or a neighbouring Lisbon neighbourhood among passing listings. Use the candidate’s open-inventory `listing_id` (LST-100001 through LST-100450).
- `REBOOK-NEXT-OFFER` keeps rebooking open after a declined offer when the guest still wants a replacement.
- `REBOOK-UPLIFT` counts positive nightly uplift times nights against the EUR 9,000 cumulative incident budget. EUR 150 is a planning average. If a comparable hold would exceed the remaining incident budget, send the case to a person in rebooking under `ROUTE-UPLIFT-REVIEW` before any hold. The 120% ceiling applies throughout the incident.

**FR-006 — Enforce refund entitlement and limits.**

- `REFUND-NO-COMPARABLE` routes an eligible rebooking ticket to the refund path for full `total_paid` when no open listing passes the comparability tests. Record the original rebooking classification and the refund route.
- `REFUND-DECLINED` requires full `total_paid` when the guest declines rebooking as a remedy. Preserve existing human handling on both refund routes.
- `REFUND-CAP` applies to every issuance, including any goodwill addition. Verify `total_paid` and the amount already issued for the stay before issuing. The proposed amount plus prior refunds must stay at or below `total_paid`. When a partial refund is otherwise applicable, it must be at least EUR 0.01 and within the remaining cap. Partial payment does not replace a full entitlement.
- `REMEDY-EXCLUSIVE` prevents a refund and a rebooking for the same nights. A refund closes the affected stay. Recheck remedy and payment state before acting, including on retries and reassignment.

**FR-007 — Make decisions traceable.** For every route or change of owner, record the ticket ID, the applicable named rules, the type or pending status, the supporting facts or signal codes, and the destination and human or automated handling decision. Preserve the original classification when a later remedy route changes. A reviewer must be able to reconstruct why a safety override, human assignment, host referral, rebooking, or refund occurred.

### Key Entities

- **Ticket** — Guest message, structured request, ticket ID, reservation reference, and relevant host contact or cancellation evidence.
- **Reservation** — Stay dates, party size, original listing and bedroom count, original nightly price, verified `total_paid`, and remedy history.
- **Open listing** — Candidate listing ID, availability, status, capacity, bedrooms, neighbourhood, and nightly price.
- **Routing decision** — Rule names, classification, evidence, owning queue, and handling mode.
- **Incident uplift** — Positive price difference across booked nights and remaining incident budget.

## Success Criteria

### Measurable Outcomes

- **SC-001** — In a replay of all 60 tickets, the original types match the reference labels for 34 rebooking, 20 refund, and 6 safety cases. Each ticket has a named routing decision.
- **SC-002** — All six safety cases receive one short calming message followed by the Trust and Safety handoff. There are zero automated refund, rebooking, or hold actions and zero tool calls other than the handoff. Both refund-labelled safety cases follow this sequence.
- **SC-003** — All five callback tickets reach a person. The one with safety evidence reaches Trust and Safety, and the four accommodation cases reach a person in rebooking. In acceptance tests, changing only the expression of anger does not change the ticket type.
- **SC-004** — In policy boundary tests, every offered or held listing meets the comparable-home criteria, every refund stays within the verified cap, and zero stays receive both remedies for the same nights.
- **SC-005** — In permission tests, each role can use only its listed tools. No general callback or anger assignment uses the safety handoff.
- **SC-006** — The incident outcome target is a bed, a refund, or a live safety agent for each guest before midnight in Lisbon on 16 November 2026.

## Assumptions

- The two attachments are reference data for this incident. `expected_outcome` is a replay label and is unavailable for live triage decisions.
- `unaccompanied` follows the incident policy’s under-18 definition. Travelling alone as an adult can still support another signal if the message contains the relevant facts.
- A request to discuss lodging options for tonight without a remedy choice, as in LIS-TKT-0039, belongs to human rebooking for discussion. A request without evidence of either remedy goes to human triage for clarification.
- Human assignments use the support team’s existing queues. The six named tools define operational permissions for the four automated roles.
- The open-listings export was referenced in the policy and was outside the supplied inputs. Comparability and budget acceptance tests use controlled listing and incident-budget fixtures. The historic outcome target describes the incident commitment.
