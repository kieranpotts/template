# 💡 Product ideas

What to build next, and why. Each idea worth pursuing is written up as a product
requirements document (PRD), which gives stakeholders enough detail to decide
whether to go ahead.

This is a permanent archive of every PRD, including those that were ultimately
rejected, so that future readers can see why an idea was turned down.

A PRD describes a need in business terms — a problem, the desired outcome, the
scope, and the rules. An accepted PRD leads to a proposal in the
[requirements specification](../specs/), which makes the requirements precise
and testable. Technical decisions belong in the [ADRs](../decisions/).

Small changes do not need a PRD. They can go straight to a specification
proposal.

## Structure

One directory per PRD:

```plaintext
ideas/
├── TEMPLATE.md       # The starting point for a new PRD.
└── <slug>/           # One PRD.
    ├── README.md     # The PRD itself.
    └── …             # Research, sketches, or other supporting artifacts.
```

The slug is the PRD's permanent identity.

## Lifecycle

```plaintext
DRAFT ──> PROPOSED ──> ACCEPTED ──> SUPERSEDED
              │
              └──────> REJECTED
```

A PRD is written as a `DRAFT`, reviewed via a pull request, and merged once it
is `ACCEPTED` or `REJECTED`. `ACCEPTED` means the idea is worth specifying. It
does not mean that the work is scheduled or released.

Once merged, the document is immutable. Only the value of its `Status` field may
later be changed to `SUPERSEDED`, with a pointer added to the newer PRD that
replaces it.

To change what was agreed, or to revisit a rejected idea, write a new PRD. Do
not edit an old one.
