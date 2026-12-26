# Scenario library: choreography for common system-design ideas

Each scenario lists nodes, the packet script, the visual twist and the honest caveat. Times are per leg; scale to narration.

## Cache-aside read
- Nodes: client, LB, API, cache, DB.
- Script: request → API → cache (MISS chip) → API → DB (QUERY chip) → API → cache write (STORED) → response. Second request: cache (HIT) → response.
- Twist: second trip visibly shorter; DB stays idle.
- Caveat: TTL and invalidation not shown.

## Write-through vs write-back
- Two lanes side by side with the same write. Write-through: cache and DB both acknowledged before response. Write-back: response after cache; DB write later on a timer (dashed, delayed packet).
- Caveat: durability risk of write-back shown as a red outline on the pending packet.

## Load balancing strategies
- Round robin: packets cycle servers in order (labels 1-2-3). Least connections: each server shows a small stack of in-flight requests; next packet goes to the lowest stack.
- Twist: one slow server accumulates a stack in round robin but not in least connections.

## Message queue / stream
- Producer → queue lane (cubes slide along a conveyor) → consumer group (2–3 workers).
- Twist: consumer crash: its cubes stay; offset marker does not advance; restart resumes.
- Caveat: delivery semantics (at-least-once) as a sub-caption.
- Recipe (used in `examples/demo/demo.html`): the lane is a grid of LANE x ROWS floor tiles; message i sits in slot `i - head`, so the cube at the front is always the next one out and the lane visibly shifts forward as the head advances.
- Make the spike honest with a tiny FIFO simulation instead of hand-placed cubes: arrivals at seeded times, each worker takes the next message when free and holds it for a fixed WORK time, the DB write adds a leg. Precompute start/finish per message once at load; every frame reads from that table, so the backlog count, the chips (BACKLOG GROWING / SHRINKING / QUEUE EMPTY) and the "+1 worker" moment all agree with the cubes.
- Contrast beat first: the same spike against a synchronous API (requests pile up, TIMEOUT chips, a wait ring on the client) so the queue's "ACCEPTED immediately" lands as the turn.

## Rate limiter (token bucket)
- A bucket on the gateway holds N tokens (small coins); refill at fixed interval; each request takes one; empty bucket → 429 chip, packet bounces.
- Numbers shown are the example's parameters, labelled as such.

## Database replication
- Primary + 2 replicas. Writes to primary, replication packets (dashed) to replicas with visible lag; reads from replicas.
- Twist: read-after-write returns stale value (old version chip) if lag > read time.

## Sharding
- Keys enter a hash function block (shows `hash(key) mod 3`), routed to shard 0/1/2 with colour per shard.
- Twist: adding a shard reshuffles many keys (with modulo) vs few (with consistent hashing ring); show the ring as an iso circle.

## CDN
- World as a flat iso plate with 3 edge nodes; origin far away. First request travels to origin (long path), edge stores it; next nearby request served from edge.

## Failover
- Health-check pings every 1 s (small pulses). Primary stops responding (grey, X chip); after 3 missed pings the LB routes to standby (FAILOVER chip).

## Autoscaling
- Load meter on the group; when above threshold for a period, a new node rises (spring), joins the LB route set, queue drains. Scale-in shown later with a fade-down.

## Choreography rules
- One packet in focus at a time; background traffic at 40 % opacity and 0.7× size.
- The decision moment (hit/miss, accept/reject) always gets a 0.3–0.5 s hold and a word chip.
- Reverse the same polyline for responses so direction is obvious.
