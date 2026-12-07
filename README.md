[![make.fun](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)
[![Rank](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/Andikaraeng008/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/rank.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)
[![Reward](https://make.fun/badge/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/Andikaraeng008/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804/reward.svg)](https://make.fun/bounty/u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804)

# Best AI Video Formula for Animation — Lock Character, Sound & Quality

Entry for the Make.fun bounty "Best AI Video Formula for Animation — Lock Character, Sound & Quality" (u-keen-pika-30-best-ai-video-formula-for-animation-cb9bf804).

The program writes one formula text to `/output/entry.txt` (983 of 1000 characters allowed):

> MILO FORMULA — lock once, reuse in every scene.
> CHARACTER: Milo, small orange tabby, big green eyes, blue knitted scarf, Pixar-style 3D. Seed 424242, fixed. Ref milo_ref.png (front, 3/4, side), IPAdapter 0.65, every scene.
> TEMPLATE: "[Milo] + [action] + [setting], Pixar-style 3D, soft warm light, 9:16, 24fps, gentle motion, no text".
> TOOLS: Midjourney stills -> Kling 5s clips (motion 3/10, locked camera) -> ElevenLabs voice "Warm Kitten" -> CapCut assemble, -14 LUFS.
> SCENE 1: Milo walks through gentle rain, lantern unlit; soft rain SFX. SCENE 2: Lantern glows warm gold, rain turns to sparkles; piano swells. SCENE 3: Milo shares the light with friends under one big umbrella; meow + warm chord.
> SOUND: one voice per character; rain bed -24dB; piano 80bpm, same motif.
> QUALITY: 1080x1920, 24fps, style line pasted verbatim; last frame of scene N = first frame of scene N+1.
> CHECK: every clip against milo_ref.png; drift means regenerate with seed+ref, never rewrite the prompt.

Deterministic, stdlib-only Python: no network, no clock, no randomness.

## Verification (local, 2026-12-07 ~02:35 WITA)

- Program run twice; both outputs byte-identical (SHA256 `803a474093c2acff…`), 983 of 1000 characters allowed.
- Local `makefun check`: exit 0, `failed: []` — 14 pass, 5 skip, 5 submission-time checks (repo public / owner / created-after-open / commit pushed / duplicate snapshot, resolved when the GitHub repo is created and pushed). `thinking_reproduces` 70.4% (31/44 lines, ≥30% required), `thinking_revised` pass (3 messages), `thinking_priced` pass.
- Repo size at check: 5,392 bytes (4 files).
