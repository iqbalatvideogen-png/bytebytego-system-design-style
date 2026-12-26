# System Design Isometric Diagrams

> Isometric architecture diagrams with animated request paths for software and cloud explainers.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Explainer animation styles). Version 1.3.1.

Animates software and cloud architecture as clean isometric diagrams: component blocks (clients, load balancers, API servers, caches, databases, queues, CDNs, workers), animated request packets on arc-length paths, cache hit/miss, queue build-up and drain, autoscaling, failover and sharding, in 16:9 and 9:16. Includes the isometric projection maths, a component icon kit, flow choreography rules and a runnable Canvas2D scene template. Use when the user says "system design video", "ByteByteGo style", "architecture animation", "isometric diagram", "explain how a cache / load balancer / Kafka / CDN works", "microservices explainer", "cloud architecture video", or wants an interview-prep or backend engineering explainer.

## Demo film

[![Why a queue saves the checkout](examples/demo/preview.gif)](examples/demo/demo-16x9.mp4)

**Why a queue saves the checkout**: A sale spike crashes a synchronous checkout; a message queue turns the same spike into a backlog that workers drain at a safe pace.
43 s · 16:9 · no narration, the script is shown as captions (CC) · [watch the full film](examples/demo/demo-16x9.mp4) · [captions file](examples/demo/cc.srt) · [poster](examples/demo/poster.jpg)

The film is rendered entirely from code by this skill ([`demo.html`](examples/demo/demo.html)). Rebuild it from the
central repository with `python3 tools/make_demo.py bytebytego-system-design-style`.

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/bytebytego-system-design-style.git ~/.claude/skills/bytebytego-system-design-style
```

Project-only install: clone into `<your-project>/.claude/skills/bytebytego-system-design-style` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `bytebytego-system-design-style` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the bytebytego-system-design-style skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  rate-limiter-request.md
  demo/
    cc.srt
    demo-16x9.mp4
    demo.html
    demo.json
    poster.jpg
    preview.gif
    readcheck.json
references/
  scenario-library.md
templates/
  scene.html
  topology.md
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Inspired by the publicly visible techniques of ByteByteGo. This is an independent, original skill: it is not affiliated with or endorsed by them, and it contains none of their assets. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
