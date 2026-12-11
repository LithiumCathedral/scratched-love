# Scratched.Love

Single-file static HTML storefront, daily dispatch wire, and audio archive authored by **ScratchyJack** from Room 6. Built for zero-dependency hosting on GitHub Pages under a smoky sodium-vapor orange (`#e85d1a`) and velvet midnight blue (`#080f1a`) palette.

## Architecture Overview

- **Room 6 (`#lobby`)** — Studio orientation, live frequency status, and pure-CSS archive telemetry.
- **The Wire (`#wire`)** — Filterable daily feed (`audio`, `pulp`, `sync`, `data`) with an append-only HTML stream and inline SVG waveform charts.
- **The Commissary (`#commissary`)** — Age-gated (`18+`) catalog housing close-mic audio specimens, pulp noir monographs, holographic vinyls, stitched Tyvek notebooks, NTAG215 NFC keys, and ritual apothecary curiosities.

## Chromatic Tokens

| Token | Hex | Visual Role |
| :--- | :--- | :--- |
| `--bg-abyss` | `#04070d` | Deep backdrop void |
| `--bg-void` | `#080f1a` | Primary midnight blue ground |
| `--bg-smoke` | `#0f1b2d` | Smoked indigo card surface |
| `--ember` | `#e85d1a` | Sodium-vapor orange primary accent |
| `--ember-hot` | `#ff7733` | High-contrast neon highlight |
| `--velvet` | `#1e3a5f` | Bruised twilight border |
| `--ash` | `#f2ece4` | Warm pulp paper typography |

## Repository Structure

~~~text
/
├── index.html          # Unified 3-room static shell (#lobby, #wire, #commissary)
├── CNAME               # Custom domain pointer (scratched.love)
├── robots.txt          # Search engine crawl directives
└── README.md           # Repository documentation
~~~

## Security & Fulfillment Guardrails

- **Off-Repo Master Files** — Paid uncompressed audio stems (MP3/WAV) and PDF monographs are never stored in this public repository; they live in private cloud storage linked via unlisted `noindex` fulfillment pages.
- **Client-Side Routing & Gate** — Hash routing (`#lobby`, `#wire`, `#commissary`) and the `18+` Commissary verification modal run in vanilla JavaScript with zero external dependencies.

## Notices

Scratched.Love explores mature themes, pulp noir fiction, and late-night vocal intimacy intended strictly for visitors **18 years of age or older**. Botanical oils, candles, and sachets are offered exclusively as aromatic and ritual curio objects—not for medical, therapeutic, or internal use.
