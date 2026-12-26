# Worked example: "Make a ByteByteGo-style video on how an API rate limiter works"

## Request

> 4-minute explainer plus a 40-second Short: why APIs return 429, token bucket vs fixed window. Dark theme.

## Questions asked

1. Show real numbers? → No; use example parameters only.
2. Vendor names? → None; generic "API gateway".
3. Theme → Midnight Ops.

## Topology (gate 1)

| id | Label | Kind | Landscape (u, v) | Portrait (x, y) |
| --- | --- | --- | --- | --- |
| c1 | Client A | client | (0, −1.5) | (0, 0) |
| c2 | Client B | client | (0, 1.5) | (2.5, −1) |
| gw | API gateway | lb (+ bucket) | (3.5, 0) | (3, 3) |
| api | Orders API | api | (7.5, 0) | (6, 6) |
| store | Counter store | cache | (7.5, 3) | (8.5, 8.5) |

Scenarios:
1. Happy path: Client A request → gateway takes a token (coin leaves bucket) → API → response.
2. Burst: Client B sends 8 requests in 1 s; bucket (capacity 5, example) empties; requests 6–8 bounce with a `429` chip; refill one coin per second (example rate) shown with a tick.
3. Fixed window comparison: split screen; a burst at the window boundary lets through 2× the limit (shown as two stacks across a vertical boundary line).

Numbers: capacity 5 and refill 1/s are labelled "example parameters" on screen.

## Representative sample (gate 3), 14 s, Midnight Ops

| t (s) | Action | Chip | SFX |
| --- | --- | --- | --- |
| 0–2 | Map builds, bucket shows 5 coins | — | pops |
| 2–4 | Client A request takes a coin, passes | — | click, ping |
| 4–8 | Client B burst: 5 pass, 3 bounce | `429` ×3 | swell, 3 low blips |
| 8–11 | Bucket refills 1 coin per second | `REFILL` | ticks |
| 11–14 | One retried request passes | `OK` | chime |

## Build notes

- Start from `templates/scene.html`; replace `N` with the topology, reuse `prism`, `packet`, `chip`, `route`.
- Bucket: iso cylinder on top of the gateway; coins are small iso ellipses stacked; count derived from a pure function tokens(t) = min(cap, start − used(t) + floor(rate·t)).
- Bounced packets reverse along the same route with the error colour and a chip at the gateway.
