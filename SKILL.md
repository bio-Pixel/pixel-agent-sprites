---
name: pixel-agent-sprites
description: Generate consistent pixel-art agent characters and 64-frame sprite sheets for virtual offices and games.
---

# Pixel Agent Sprites

Create chibi pixel-art characters where each character represents an AI agent with a distinct role.

## Character Design
- Big head, small body, readable silhouette at 48px and 16px.
- One signature color, one signature prop, one signature action per character.
- Examples: coordinator (cat ears, wave), coder (glasses, book, typing), cleaner (mint overalls, yellow cap, broom, trash-bag backpack).

## Sprite Sheet Spec
- 8x8 grid, 64 frames, 128x128 per frame, foot baseline aligned.
- Rows: idle, walk-down, walk-up, walk-right, signature-action-1, signature-action-2, carry, celebrate.
- Left walk = flip right walk.
- Transparent background; remove near-white with feathering to avoid white edges.

## Generation Prompt Template
"Pixel art game sprite sheet, 8x8 grid 64 frames, cute chibi [role] character: [outfit], [prop], big head small body, transparent background, actions rows: idle, walk down, walk up, walk right, [action1], [action2], carry, celebrate. Clean pixel art, consistent character design across all frames."

## Post-processing
1. Slice grid into frames.
2. Resize to 128x128.
3. Near-white (>240) to transparent, 225-240 feather alpha.
4. Assemble 1024x1024 sheet, write animations.json with row/frame counts.
5. Generate GIF previews for idle/walk/signature action.

## Animation Rules
- Characters mostly work at stations; walk only purposefully to destinations.
- No wandering, no standing on furniture, proportion matched to scene.
- State drives action: working=typing, scanning=sweeping, cleaning=vacuuming, done=celebrate.
- Slow, natural speed; no sleep icons unless truly idle.

## Roster Idea
Build a roster of 100+ characters: model agents (SSR), tool agents (SR), fixed mini-programs (R), each with profession, skills, and recruitment flow.
