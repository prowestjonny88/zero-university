# zero-university

The [Lisbon ticket handling rules](specs/spec.md) cover rebooking, refunds, and safety. The [Spec Kit feature copy](specs/001-lisbon-ticket-routing/spec.md) is kept in sync for planning.

## Claude Code instruction excerpt

> Check these on the message text first, before the request type, so a refund-only ticket with a signal still goes to a person.
>
> Also check that it blocks refund, rebooking and hold on a flagged ticket, with only a calming message allowed.

I made the safety gate explicit for refunds, rebooking, and holds, including on follow-up and retries. The calming message is the only automated guest-facing response. The internal handoff still runs immediately so Trust and Safety can take over.
