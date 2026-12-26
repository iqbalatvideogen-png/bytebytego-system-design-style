---
name: bytebytego-system-design-style
description: "Animates software and cloud architecture as clean isometric diagrams: component blocks (clients, load balancers, API servers, caches, databases, queues, CDNs, workers), animated request packets on arc-length paths, cache hit/miss, queue build-up and drain, autoscaling, failover and sharding, in 16:9 and 9:16. Includes the isometric projection maths, a component icon kit, flow choreography rules and a runnable Canvas2D scene template. Use when the user says \"system design video\", \"ByteByteGo style\", \"architecture animation\", \"isometric diagram\", \"explain how a cache / load balancer / Kafka / CDN works\", \"microservices explainer\", \"cloud architecture video\", or wants an interview-prep or backend engineering explainer."
---

# System Design Isometric

Explain distributed systems by letting the viewer follow one request through a small isometric world. A complete map comes first; then a single packet travels, branches and returns; then the system is stressed (spike, failure, growth) and the viewer sees what changes. All drawing is deterministic Canvas2D, so the same diagram renders in landscape and vertical.

## When to use

- Backend and cloud topics: caching, load balancing, queues and streams, databases (replication, sharding, indexes), CDNs, rate limiting, consistency, microservices, auth flows, CI/CD pipelines.
- Interview-prep and "how X scales" explainers.
- Product architecture overviews for developer audiences.

## When not to use

- Physical hardware internals (servers, chips, cables): `branch-education-cutaway-style`.
- Neural network internals: `neural-network-explainer-style`.
- Terminal demos and tool tutorials: `claude-code-mastery-playbook`.
- Data charts about systems (latency histograms over time): `visual-capitalist-data-style`.
- Hand-drawn whiteboard look: `whiteboard-sketch-style`.

## Inputs

Read `brief.md`, `research/ledger.md`, `script/script.md`, `storyboard/shots.json` if present. Otherwise ask once:

1. The system or concept and the single question the video answers ("why does the second read come back faster?").
2. Components that must appear (and any that must not; e.g. vendor names).
3. Whether numbers (latency, throughput) will be shown; if yes, their sources.
4. Aspects and length; light or dark theme (see Variations).

## Workflow

1. **Topology sheet.** Fill `templates/topology.md`: nodes, edges, the request scenarios (happy path, miss, failure, spike), and which numbers are claimed with sources. Keep 5–9 nodes per view. **Gate:** user approves topology and scenarios.
2. **Map still.** Lay out nodes in (u, v) flow coordinates, convert to iso, render one still per aspect from `templates/scene.html`. Check label collisions. **Gate:** user approves layout and icon look.
3. **Representative sample (10–20 s).** Animate one full scenario: request out, decision point (hit/miss, queue, failover), response back. Render both aspects into `review/samples/`. **Gate:** user approves motion and pacing.
4. **Scenario shot list.** One shot per scenario beat in `storyboard/shots.json`, with packet timings aligned to narration words (±0.2 s).
5. **First full scene, then production.** Build, approve, then the remaining scenes. Export `events` for `sound-design-mix`. Run the checklist; hand off to `video-assembly-render`.

## Style bible

### Isometric maths

- Projection (2:1-style true isometric): `X = OX + (x − y)·cos30°·S`, `Y = OY + (x + y)·sin30°·S − z·S`.
- Lay out in flow space first: u = screen-right, v = screen-down. Convert `x = u + v`, `y = v − u`. Landscape flows along u; portrait flows along x + y (top to bottom).
- Auto-fit: compute the screen bounding box of all footprints (plus 2 units of height), then choose S and (OX, OY) to fit the drawing region. Never hand-tune pixel positions.
- Iso circle of radius r on the floor: axis-aligned ellipse rx = 1.2247·r·S, ry = 0.7071·r·S.
- Painter's order: draw floor grid → links → blocks sorted by (x + y) → labels → packets → chips.

### Palette (default "Paper Grid")

| Role | Top / left / right faces | Notes |
| --- | --- | --- |
| Background | `#F5F3EE`, grid `#E3DFD6` | iso grid at 1 unit |
| Compute (API, workers) | `#7FA4FF` / `#5B8CFF` / `#3E68D8` | stacked slabs with LEDs |
| Cache | `#FF9384` / `#FF6B5B` / `#D9483A` | 4 thin layers |
| Database | `#5FD6C6` / `#22B8A6` / `#178C7E` | stacked cylinders |
| Load balancer / gateway | `#FFD27A` / `#FFB23F` / `#D98C1C` | flat slab with fan arrows |
| Client | `#B4A8FF` / `#8E7CFF` / `#6A58D9` | laptop or phone |
| Queue / stream | dark cubes `#4A5060` / `#2A2E38` / `#1F2430` | stacked or in a lane |
| Ink | `#1F2430`, sub `#5C6270`, links `#B9B3A6` dashed | |
| Packet states | request `#1F2430`, success `#2FB344`, miss/error `#E5484D`, write `#D9483A` | colour is never the only cue: add a chip with a word |

Faces: top is lightest, the +y face (lower-left) mid, the +x face (lower-right) darkest. Keep the light direction fixed for the whole video.

### Type

- Title band: 190 px (16:9) or 330 px (9:16) in ink `#1F2430`, 10 px accent rule `#FFB23F`, white 800-weight title ≤ 7 words, small caps kicker.
- Node labels: 28 px 700 weight, horizontal, outside the block (below; or to the right for stacked columns).
- State chips: rounded pill, 800 weight white text on state colour (MISS, HIT, STORED, QUEUE BUILDING, FAILOVER).
- Code-ish values (keys, routes): monospace, e.g. `GET /users/42`, `user:42`.

### Motion

- Build-in: blocks rise with a back-out spring (0.6 s), staggered 0.1–0.15 s in flow order; links fade in after blocks.
- Packets: move by arc length along polylines with ease-in-out per leg; 0.4–0.9 s per leg. Hit paths faster than miss paths so the difference is felt.
- Highlight the active route with a 55 % accent stroke under the dashed link while a packet travels it.
- Decision points: hold 0.3–0.5 s, show the chip, then continue.
- Stress events: spike = 20–40 packets seeded over 2 s; queue grows as a stack; a new node rises with a spring; queue drains visibly.
- Camera: static map in most shots. For details, re-fit to a subset of nodes: either a hard cut, or a 0.8-1.2 s ease-in-out tween between two fit framings (interpolate scale and origin, never a free zoom). Keep each framing for at least 3.5 s.
- Fit box: auto-fit into the picture area between the title band and the caption band (16:9 y 250-800, 9:16 y 430-1300) so burned-in captions never cover blocks or chips.

### Sound

- Clicks on request send, soft pings on arrival, a low error blip on miss/failure, a bright chime on hit, a swell for traffic spikes, a rising tone when a node is added. Minimal electronic bed, ducked −9 dB.
- In `events` use the canonical synth names the library mixer renders without a sound library: `click` (send), `pop` (arrival, chips), `sub-drop` or `thud` (error, timeout), `chime` (hit, done), `swell` (spike), `riser` (node added), `whoosh` (camera re-fit), `tick` (queue steps). `gain` is linear 0..1.

### Honesty

- Do not show latency or throughput numbers unless sourced; otherwise label "illustrative timing".
- Do not use vendor logos without permission; use generic names ("Cache", "Message queue") or plain-text product names.
- Simplifications (single region, no retries shown) go in a small sub-caption placed in the title band, not at the bottom, where burned-in captions live.

## Variations

1. **Paper Grid** (default): warm paper, saturated faces, dark title band.
2. **Midnight Ops**: `#0F1420` background, grid `#1C2433`, faces with neon edges (`#38BDF8`, `#A855F7`, `#10B981`), glow on packets. For DevOps/infra channels.
3. **Blueprint**: `#0B2A4A` background, white 2 px outlines, faces at 20 % fill; packets in `#FFD166`. For architecture-review style.
4. **Mono + Signal**: all blocks greys `#E6E6E6` / `#CFCFCF` / `#A9A9A9`; only the active path and packets in colour. For dense diagrams.
5. **Pastel Classroom**: softer faces (`#CFE0FF`, `#FFD6CF`, `#CFF3EC`), rounded tops, bigger labels (34 px). For beginner audiences and Shorts.

### Demo

`examples/demo/` holds a 43 s 16:9 film, "Why a queue saves the checkout": a flash-sale spike overloads a synchronous Checkout API (TIMEOUT chips, users waiting), then a message queue is slotted in front of three workers; orders are ACCEPTED at once, the backlog grows and shrinks according to a seeded FIFO simulation, a third worker rises, and the queue drains to empty. Timings are labelled illustrative. Rebuild: `python3 tools/make_demo.py bytebytego-system-design-style`.

## Quality checklist

- [ ] Topology matches `templates/topology.md`; every edge drawn is a real interaction in the system described.
- [ ] Every state change uses colour plus a word chip (colour-blind safe).
- [ ] No unsourced numbers; "illustrative" note present where timings are invented.
- [ ] Labels never overlap blocks, links or other labels (check `__scene.texts(t)` boxes at 4+ times).
- [ ] Packets follow links exactly (same polyline used for drawing and motion).
- [ ] Both aspects laid out natively via (u, v) → iso; nothing clipped by the title band or safe area.
- [ ] The return trip is shown, not just the request.
- [ ] Deterministic render; seeded PRNG for spikes.

## Common mistakes

- Too many nodes: a 20-box diagram teaches nothing. Split into views.
- Packets that teleport between links or move at constant speed everywhere.
- Using only red/green to show state.
- Mixing isometric and flat elements in one view.
- Labels rotated to match iso faces: keep text horizontal.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Diagram uses only half the frame | Lay out in (u, v) along the long screen axis; let auto-fit choose S. |
| Blocks overlap wrongly | Sort by x + y (or by max corner) before drawing; split tall stacks into separate draw calls. |
| Labels collide in 9:16 | Put labels beside blocks for rows; shorten names; reduce to 28 px minimum, not smaller. |
| Packets look jittery | Interpolate by arc length; avoid integer rounding of positions. |
| Queue visual overlaps neighbours | Stack vertically on the owning node or move to a dedicated lane. |

## Works with

- Receives from: `video-explainer`, `deep-topic-research`, `story-architecture`, `retention-scriptwriting`, `storyboard-shot-planning`.
- Uses: `deterministic-canvas-engine` (render), `kinetic-typography-style` (hooks for Shorts).
- Hands off to: `sound-design-mix`, `video-assembly-render`, `video-quality-review`, `youtube-publishing-kit`.
- Alternatives: `branch-education-cutaway-style`, `neural-network-explainer-style`, `whiteboard-sketch-style`, `visual-capitalist-data-style`.

Files: `templates/scene.html` (cache-aside + autoscaling), `templates/topology.md`, `references/scenario-library.md`, `examples/rate-limiter-request.md`.
