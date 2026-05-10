# memos-runtime

The Fremkit container recipe for running [Memos](https://github.com/usememos/memos).
Click "Memos" in the Fremkit dashboard and an environment running
Memos boots in seconds — no setup steps.

This repo is the canonical landing for the curated Memos template
in Fremkit. It does NOT contain Memos's source code; it pulls the
official upstream image at runtime via the devcontainer config below. The
upstream project lives at https://github.com/usememos/memos.

## What's in here

- `.devcontainer/devcontainer.json` — Fremkit container recipe (image
  digest pinned, ports forwarded, postStart command configured)

## License

MIT for this recipe (Voidraft LLC). The Memos image itself is
distributed under its own license — see https://github.com/usememos/memos for details.
