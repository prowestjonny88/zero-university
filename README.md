# zero-university

The [Lisbon ticket handling rules](specs/spec.md) cover rebooking, refunds, and safety. The [Spec Kit feature copy](specs/001-lisbon-ticket-routing/spec.md) is kept in sync for planning.

## Claude Code instruction excerpt

> Check these on the message text first, before the request type, so a refund-only ticket with a signal still goes to a person.
>
> On a ticket with any takeover signal, block issue_refund, hold_booking and any rebooking until handoff_to_safety_agent runs, and only send the guest a short calming message first.

I made the order explicit so the guest gets one short calming message before the immediate internal handoff. Refunds, holds, and rebooking stay blocked during handoff retries, and the live safety agent owns any remedy decision.
