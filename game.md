# Flapus: Forest Courier — Game Plan

## Goal

Create a polished, self-contained Flappy Bird-style game in one `index.html` file. Give it an original, whimsical fantasy-adventure feel: a tiny forest courier glides through enchanted ruins on a quest. The design should use its own characters, setting, names, and sound effects—not Zelda characters, locations, logos, music, or other franchise assets.

## Gameplay

- The player controls a small winged forest creature navigating through gaps between vertically arranged stone pillars.
- Click, tap, or press **Space** to flap upward; gravity brings the character back down.
- Each successfully cleared pillar pair adds one point.
- Colliding with a pillar or the ground ends the run. Show the score and best score, with a clear restart action.
- Start on a title screen; begin play on the first input. Support restarting without refreshing the page.
- Keep the controls responsive and the physics forgiving enough for short, replayable rounds.

## Visual direction

- Use an original storybook fantasy palette: layered deep-green forest, warm sky, mossy stone, and small golden accents.
- Draw the courier, scenery, and pillars with Canvas and simple original shapes. Add parallax forest layers and subtle ambient details (such as drifting leaves or fireflies) without obscuring gameplay.
- Make obstacles feel like weathered forest-ruin columns, with consistent silhouettes and readable gaps.
- Include a compact HUD for score and best score, plus title, game-over, and brief control guidance.
- Scale the canvas to fit desktop and mobile screens while keeping the play area legible.

## Audio

- Optionally add quiet, original synthesized flap, score, and collision effects with the Web Audio API.
- Start audio only after user interaction, and provide a mute toggle. The game must remain fully playable without sound.

## Single-file implementation

- Put markup, CSS, and JavaScript directly in `index.html`; do not add external libraries, fonts, images, or audio files.
- Use Canvas for the game scene and ordinary HTML controls/text where they improve accessibility.
- Organize JavaScript into small functions for input, game state, physics, obstacle generation, collision, drawing, and high-score persistence.
- Store the best score in `localStorage`, handling unavailable storage without preventing play.
- Handle keyboard, pointer, and touch input; prevent Space from scrolling while the game is active.
- Respect reduced-motion preferences where practical and keep text/control contrast readable.

## Acceptance criteria

- The game runs by opening `index.html` directly in a modern browser, with no build step or network access.
- A player can start, flap, score, lose, and restart using keyboard, mouse, or touch.
- Obstacles move consistently, scoring occurs once per cleared pair, and collisions end the run.
- The layout adapts to narrow mobile and desktop viewports without stretching the game field.
- Best score persists between reloads when browser storage is available.
- All visuals and sounds are original/simple procedural work and contain no Zelda-specific material.

## Out of scope

- External asset downloads, a multi-file app structure, accounts, leaderboards, and online services.
- Reproducing any specific existing game's art, characters, soundtrack, interface, or story.
