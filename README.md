# 10 Billion Accounts — Username Availability System Design

**Candidate:** Diksha Patidar
**Problem chosen:** Problem 1 — check whether a username (or email) is
already taken during signup, in milliseconds, without duplicates and
without memory blowing up, at 10 billion accounts.
**Scope:** This submission focuses on username availability. The same
pattern applies to email with a separate normalized unique index and
Bloom filter.

## Deliverables

- `design.md` — final design document,
  with `architecture-flow.png` and `sequence-diagram.png` alongside it so
  the images render on GitHub. (A single-file version with embedded
  diagrams, `username_availability_system_design.md`, is also included.)
- AI chat history: indexed below, in the order the work happened.

## How the AI chats were used

More than one AI chat was used, so all of them are listed here rather
than presenting a single edited conversation.

**Primary chats**

| # | Chat | What it was used for | Link / file |
|---|---|---|---|
| 1 | ChatGPT — main working session | Assumptions, race condition, DB vs RAM vs Bloom comparison, Bloom sizing, schema, sharding, first draft of the doc and both diagrams | https://chatgpt.com/share/6b2cc5ca-7db8-83ee-9d71-d0e37c3c9078 |
| 2 | Muse — diagram/doc integration | Integrated diagrams into the markdown, fixed stale-filter and claim-normalization gaps in both diagrams, verified the ChatGPT share link, packaged the repo version | [ai-chat-history/02-muse-diagram-review.md](ai-chat-history/02-muse-diagram-review.md) |

**Appendix**

| # | Chat | What it was used for | Link / file |
|---|---|---|---|
| 3 | Muse — short review chat | Challenged the "most checks are free" assumption, verified Bloom sizing (11.98 GB at 1%, 17.97 GB at 0.1%), reviewed diagrams and doc against the problem statement, added scope/assumptions sections and this README index | [ai-chat-history/03-muse-review-appendix.md](ai-chat-history/03-muse-review-appendix.md) |

Exports contain user and assistant messages; system/developer/tool and
internal messages are excluded, as noted in each export file.

Decisions I made myself: choosing username scope, case-insensitive
normalization, Bloom Filter + DB unique constraint over DB-only and
all-in-RAM, and reviewing/challenging the stale-filter, race-condition
and shard-routing behaviour before finalizing.

## Core idea in one line

Checking is advisory, claiming is atomic: a per-shard Bloom Filter
answers "definitely free" from memory, "possibly taken" is confirmed in
the owning database shard, and the unique constraint on
`normalized_username` guarantees no duplicates even under a race.
