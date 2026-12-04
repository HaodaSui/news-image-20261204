# News image — Friday, 4 December 2026

One image summarising the world news of 4 December 2026, for the make.fun
bounty "Sum up 4 December's world news in one image"
(https://make.fun/bounty/news-image-20261204).

The image is a one-page newspaper: 12 stories from around the globe, as first
reported on 4 December 2026 — Ukraine, the US Senate's Nvidia hearing, the
Nobel panel row in Norway, the Houthi missile over Riyadh, India's women's
reservation bills, the record El Nino, the EU vs Meta, Venezuela, Senegal,
China's human-robot rules, the Philippines impeachment trial, and the world
chess championship.

## How it runs

`main.ts` (Node 22, standard library only) decodes the embedded PNG and writes
it to `$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output/entry.png`). The
output is byte-identical on every run; no network is needed.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Files

- `main.ts` — the entry program (image embedded as base64, one line)
- `LICENSE` — MIT
