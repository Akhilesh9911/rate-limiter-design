# Global Rate Limiter: Design Document

## 1. Problem summary

Limit how fast users, API keys and customers can call an API across the globe. Allow normal bursts, and keep working through outages and slow networks. Load: 100M requests per minute.

## 2. Requirements and assumptions

**Functional**
- Limit at three levels: user, API key and customer.
- Each limit has a steady rate and a burst size.
- One worldwide limit per caller (enforced approximately).
- Reject extra requests with `429` and `Retry-After`.
- Change limits without redeploying.

**Non-functional (targets)**
- Added latency under 5 ms at p99 (99 of 100 checks are faster).
- 99.99% availability (about 52 minutes of downtime a year).
- At most about 5% over the limit in normal operation.

**Assumptions**
- A1: 100M per minute is the average. Peak is 3 times that.
- A2: There are three regions: India, US and Europe.
- A3: Peak traffic is split evenly between regions.

## 3. Out of scope

Login, billing, DDoS protection and a dashboard for editing limits. Login runs before the limiter. DDoS protection sits in front of both.

## 4. Capacity estimates

**Traffic**
- Average: 100M / 60 = about 1.67M requests/sec.
- Peak: 1.67M x 3 = about 5M requests/sec.
- Bucket checks: 5M x 3 levels = about 15M/sec.

**Memory:** 10M active counters x 100 bytes = about 1 GB, before overhead and copies. Both numbers are assumptions. Throughput, not memory, sets the node count.

**Node assumptions**
- A4: One Redis node runs 100,000 scripts/sec. This must be benchmarked.
- A5: One script checks all three buckets of a request.
- A6: A node should be at most 70% busy, to leave spare capacity.
- A7: Each primary node has one replica (standby copy).

**Node count**

| Step | Calculation | Result |
|---|---|---|
| 1. Normal peak per region | 5M / 3 | 1.67M/sec |
| 2. Peak per region with one region down | 5M / 2 | 2.5M/sec |
| 3. Usable capacity per node | 100,000 x 70% | 70,000/sec |
| 4. Primaries per region | 2.5M / 70,000, rounded up | 36 |
| 5. Add replicas | 36 x 2 | 72 nodes per region |
| 6. All regions | 72 x 3 | **216 nodes** |

In normal peak, each primary is about 46% busy. With one region down, it is about 69% busy. Sync traffic is not included in this estimate.

## 5. Algorithm choice

**Token bucket.** A bucket holds tokens up to the burst size and refills at the steady rate. Each request takes one token.

| Option | Why not chosen |
|---|---|
| Fixed window | Allows double the limit around the window boundary |
| Sliding window log | Uses a lot of memory |
| Sliding window counter | Is an estimate and has no separate burst setting |

A Lua script in Redis reads, refills and takes tokens as one atomic step, so two requests cannot use the same token. It uses the Redis clock. Idle buckets expire. The script takes tokens only if all three buckets have one.

## 6. High-level design and request flow

The limiter runs in the API gateway, so blocked requests never reach the API servers. The gateway checks the API key before limiting. Redis is sharded (split across nodes) by customer, so a request's three buckets are on the same node.

```mermaid
flowchart LR
    C[Client] --> LB[Load balancer]
    LB --> G[API gateway and limiter]
    G -->|Lua script| R[(Redis in same region)]
    R -->|allowed, retry time| G
    G -->|allowed| A[API server]
    G -->|blocked| X[429 with Retry-After]
    DB[(Rules database)] -.->|refresh every 30 s| G
    CO[Coordinator] -.->|burst shares| R
```

## 7. API responses and limit rules

Example response:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 1
Content-Type: application/json

{"error": "rate_limit_exceeded"}
```

`Retry-After` = (1 - tokens) / refill rate, rounded up to whole seconds. If several buckets are empty, use the longest wait.

Each rule has a level, a steady rate and a burst size. Rules live in a database. Each gateway keeps a copy in memory and refreshes it every 30 seconds. The last copy is also saved in separate storage.

## 8. Multi-region design

Each region counts in its own Redis and syncs usage and link status about every second.

```mermaid
flowchart TB
    I[(India Redis)] <-->|usage and status| U[(US Redis)]
    U <-->|usage and status| E[(Europe Redis)]
    E <-->|usage and status| I
    CO[Coordinator] -.->|burst share| I
    CO -.->|burst share| U
    CO -.->|burst share| E
```

**Refill and sync in normal operation**
- Each region's bucket refills at the **full** worldwide rate.
- Its own requests take tokens immediately.
- At each sync, it also subtracts what the other two regions report since their last report. Each report is subtracted only once.
- The token count may go below zero. The region then repays this before allowing more, so the three full refill rates do not add up over time.

**When links break** (example: 600 requests/minute)

| Situation | Refill rate | Total |
|---|---|---|
| All three connected | Full 600 in each region, with synced usage subtracted | 600 |
| Two connected, one cut off | The pair uses 400 and subtracts each other's usage. The lone region uses 200 | 600 |
| Any other break | Each region uses a fixed 200 | 600 |

- The pair leaves 200 unused even if the lone region has no traffic, because they cannot see its usage.
- Once a region is confirmed to serve no traffic, the other two can use the full 600.
- After reconnecting, usage from the break is not subtracted again, because each side stayed within its own part.
- Until a break is detected, extra requests can still get through.

**Burst shares.** A coordinator splits the burst between regions by recent traffic. Shares never add to more than the full burst.
- Shrink first: a region lowers its share, drops extra tokens and confirms.
- Grow second: another region then gets a bigger bucket, but no free tokens.
- A share above one third is a lease that expires unless renewed (for example, after 5 seconds).
- A cut-off region uses the smaller of its current share and one third.

**Overshoot example**
- A8: 600 requests/minute (10/sec), burst 100, sync delay up to 1.2 seconds.
- Unseen usage from two other regions: 2 x 10 x 1.2 = 24 requests.
- One minute should allow at most 700, so 24 extra is about **3.4%**.

This depends on the burst being split and usage being repaid. It does not cover outages.

## 9. Failure handling

| Failure | Action |
|---|---|
| Redis down | Fail open (allow), with a rough local limit per gateway: region share / number of gateways |
| Redis down, password attempts | Fail closed (reject) |
| Redis slow | Time out after 3 ms (to be tuned), then act as if Redis is down. Do not retry the script |
| Repeated timeouts | Circuit breaker: stop calling Redis for a few seconds, then test again |
| Redis primary fails | Switch to the replica. Some recent counts may be lost |
| Rules database down | Keep the current copy. A new gateway loads the saved copy, or is not marked ready |
| Link between regions breaks | Lower refill rates as in section 8 |
| Coordinator down | Shares stop moving. Large shares expire back to one third |
| Region down | Traffic moves to other regions. The share above one third expires. The rest is reassigned only when the region surely serves no traffic |

## 10. Trade-offs and alternatives

| Choice | Gain | Cost | Choose differently when |
|---|---|---|---|
| Count locally and sync | Fast checks | Limit can be exceeded | Paid quotas: use a home region (one region owns the counter), and accept delay |
| Fail open | API stays up | Weaker limits during outages | Sensitive calls: fail closed, though real users may be blocked |
| Burst split by traffic | More burst where users are | Coordinator and leases | Even traffic, or small bursts are fine: use equal shares |

Other options rejected:
- **One central Redis:** adds cross-region delay.
- **Fixed regional quotas:** a caller in one region gets only part of the limit.
- **Queue or slow down extra requests:** holds server resources.

## 11. Testing and monitoring

- Benchmark Redis with the three-bucket script (checks A4).
- Load test to tune the 3 ms timeout and check the 5 ms target.
- Alert whenever the limiter fails open.

Proposed tests:
- Many requests at once for the last token.
- Overshoot when all regions burst together.
- Losing Redis, a region link and a whole region.

## 12. Limitations and open questions

Not solved in this design:
1. **Hot keys:** one huge customer can overload a shard.
2. **Coordinator availability:** how to run it without it becoming a single point of failure, or two coordinators acting at once.
3. **Sync method:** how regions exchange usage, and how much load it adds.
4. **Share calculation:** how "recent traffic" is measured. Sudden traffic moves get a smaller burst for a while.
5. **Small limits:** splitting them across regions or gateways is inaccurate.
6. **User and API key limits across regions:** the share example covers one limit. The cost of doing this for every level is not estimated.
7. **Cut-off detection:** how long without a sync before a region counts as cut off.
8. **Lost counts:** a Redis failover can let extra requests through.
