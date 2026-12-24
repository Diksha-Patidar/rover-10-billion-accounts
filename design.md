# Scalable Username Availability System

## Problem and Assumptions

**Problem:** During signup, check whether a username is already taken
for up to 10 billion accounts. The answer should come back in
milliseconds, two people must never claim the same name, and memory
must not blow up. This design focuses on username; the same pattern
applies to email.

**Assumptions:**

- Availability checks are read-heavy and far outnumber successful signups.
- Usernames are case-insensitive: `Diksha` and `diksha` are the same name,
  so every request is normalized the same way.
- Users are global, but each normalized username has one authoritative
  owning shard, so uniqueness is never decided in two places.
- The availability check is advisory; the final signup claim is atomic.
  Even if a check was wrong or stale, a duplicate must be impossible.

**Alternatives considered:**

- *Database query every time:* exact and simple, but every keystroke-level
  check hits the database at 10-billion-account scale.
- *All usernames in RAM:* fastest, but storing 10 billion full strings
  plus hash-set overhead takes hundreds of GB.
- *Bloom Filter + database (chosen):* compact in-memory filter answers
  "definitely free" without a database hit; "possibly taken" is confirmed
  in the database, whose unique constraint makes the final claim safe.

**Latency shape:** the Bloom path is an in-memory bit check, so it avoids
network and disk work entirely. Only "possibly taken" or stale-filter
checks pay for one indexed lookup on the owning shard. Exact p95/p99
targets and peak check QPS still need product numbers to size shard
count and replicas; they are listed under Open Items.

## 1. Architecture

> **Scope:** This design focuses on username availability (the assignment allows username or email). The same pattern applies to email with a separate normalized unique index and Bloom filter.

The system supports username availability checks and registration for up
to **10 billion accounts**.

Main components:

-   **API layer:** Receives availability and signup requests.
-   **Username service:** Normalizes usernames and coordinates checks
    and claims.
-   **Shard router:** Uses consistent hashing to route each username to
    its owning shard.
-   **Bloom Filter:** Quickly identifies usernames that may already
    exist.
-   **Database shards:** Store registered usernames and enforce
    uniqueness.

**Key design principle:** The Bloom Filter improves lookup speed. The
database remains the source of truth.

![Architecture flow](architecture-flow.png)

*Figure 1: Architecture and request flow for availability checks and
username claims.*

## 2. Data Model

Store a normalized username so that usernames differing only by case are
treated as identical.

Example table:

``` sql
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    username VARCHAR(30) NOT NULL,
    normalized_username VARCHAR(30) NOT NULL UNIQUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

The unique constraint on `normalized_username` prevents duplicate
registrations within the authoritative shard.

The service must apply the same normalization rules to every request.
The allowed characters and Unicode normalization policy should be
defined before implementation.

## 3. Username Availability Check Flow

1.  Receive the requested username.
2.  Validate and normalize it.
3.  Use consistent hashing to identify its shard.
4.  Check that shard's Bloom Filter.
5.  If the filter says **possibly present**, query the database.
6.  If the filter says **definitely absent**, return available only when
    the filter is known to be up to date; otherwise verify against the
    database.

A Bloom Filter can return false positives, so a "possibly present"
result only triggers a database lookup; the database gives the final
answer. The filter does not provide the uniqueness guarantee.

## 4. Username Claim (Signup) Flow

1.  Receive the signup request.
2.  Validate and normalize the username.
3.  Route it to the same shard used by the availability check.
4.  Attempt to insert the username into the database.
5.  Let the database's unique constraint decide whether the claim
    succeeds.
6.  On success, update the Bloom Filter. On a duplicate-key conflict,
    return a username-already-taken response.

Two users may both see a username as available at the same time. The
atomic database uniqueness check ensures that only one can claim it.

![Sequence diagram](sequence-diagram.png)

*Figure 2: Sequence of an availability check followed by an optional
signup claim.*

## 5. Scaling and Sharding

Use **consistent hashing** on the normalized username to distribute
accounts across database shards.

-   The same normalized username always routes to the same shard.
-   Virtual nodes help distribute data more evenly.
-   When shards are added or removed, consistent hashing limits how much
    data needs to move.
-   Data migration and routing updates must be coordinated carefully.

The shard count must be determined through storage, throughput, memory,
and growth estimates. It should not be fixed without workload
measurements.

## 6. Memory Calculation

A Bloom Filter uses a bit array and multiple hash functions. Its
approximate sizing formula is:

$$ m = \frac{-n \ln(p)}{(\ln 2)^2} $$

Where:

-   \(m\) = number of bits
-   \(n\) = number of stored usernames
-   \(p\) = target false-positive probability

For **10 billion usernames**:

  Target false-positive rate     Approx. memory
  ---------------------------- ----------------
  1%                                   11.98 GB
  0.1%                                 17.97 GB

These are decimal GB estimates for one filter, excluding replicas and
operational overhead. A distributed design may keep a filter per shard.

## 7. Failure Cases and Recovery

-   **Bloom Filter unavailable:** Fall back to the database for
    availability checks.
-   **Bloom Filter update delayed:** Do not trust a negative result
    while the filter may be stale; verify against the database.
-   **Database or shard unavailable:** Fail safely or retry; do not
    confirm a username claim without an authoritative write.
-   **Network or region failure:** Route to the shard's healthy
    authoritative replica according to the consistency policy.
-   **Filter lost or corrupted:** Rebuild it from the database, or
    restore a verified snapshot and replay changes.

The database's unique constraint must remain the final protection
against duplicates.

## 8. Trade-offs and Design Decisions

-   **Bloom Filter:** Saves database lookups, but uses memory and can
    produce false positives.
-   **Consistent hashing:** Supports shard growth with less data
    movement, but rebalancing still requires careful migration.
-   **Database uniqueness:** Provides the correctness guarantee, but
    concurrent claims may contend on the same username.
-   **Global access:** Improves user reach, but strict uniqueness
    requires coordinated writes to one authoritative shard for each
    normalized username.

## 9. Future Improvements

-   Add caching for frequently checked usernames, with clear expiry and
    invalidation rules.
-   Monitor Bloom Filter accuracy, memory use, lookup latency, and
    synchronization lag.
-   Automate shard rebalancing and Bloom Filter rebuilding.
-   Define regional routing and disaster-recovery policies.
-   Revisit filter sizing and shard capacity as real traffic grows.

------------------------------------------------------------------------

## Open Items to Confirm

-   Username length and allowed characters.
-   Unicode and case-normalization rules.
-   Whether deleted usernames can be reused.
-   Expected peak availability-check and signup traffic.
-   Target latency (for example, p95 and p99).
-   Required availability and regional failover behaviour.
