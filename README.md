# Paper Moon Duel: Voice of the Moon

A voiced ink-and-moonlight arena fighter. Five animal masters stole the moon;
the Moon-Cat duels them one by one to take it back — and this time, every
master speaks.

**Play:** https://80058-jason.github.io/paper-moon-duel-voice/ (verified
loading 2026-12-20) — or open `game/index.html` in any modern browser. No
build step, no dependencies, one 68 KB file. Keyboard + mouse.
**Repo:** https://github.com/80058-JASON/paper-moon-duel-voice

## The voice layer (ElevenLabs)

- Every character has a voice: the Narrator, the Moon-Cat, and all five
  masters (Yuki the fox, Sora the crane, Goro the boar, Kumo the spider,
  Ryujin the dragon). Lines fire on stage intros, round calls, parries,
  K.O.s and the ending, always with burned-in subtitles.
- Click **🎙 Voice** (or press `V`) and paste your own ElevenLabs API key
  plus a voice ID per character. Lines are synthesized with
  `eleven_multilingual_v2`, cached per line, and played in queue.
- The key lives only in your browser's localStorage and is sent only to
  `api.elevenlabs.io`. No key is bundled with the game.
- Graceful degradation, three tiers: ElevenLabs studio voices →
  browser `speechSynthesis` with per-character pitch/rate → subtitles only.
  The game is fully playable at every tier; voice failures can never break
  a fight (all voice calls are fire-and-forget with error isolation).

## The game

- **Parry is the core:** tap guard the instant a blow lands — time slows,
  your foe staggers, your meter surges.
- Five-duel ladder, best-of-three rounds, three stances (Wind / Stone /
  Moon), stamina and guard-break, dash i-frames, meter special, combo
  scaling, three difficulties, local save of progress and best grade.
- All art and music are procedural (canvas + WebAudio): parallax paper-moon
  stages, five weather palettes, taiko-and-pentatonic score that accelerates
  with the fight. Zero external assets.

## Controls

A/D move · W jump · S guard/parry · J light · K heavy · L/Shift dash ·
U special · 1/2/3 stance · V voice settings · Esc pause · M mute · F fullscreen

## How AI was used

Built with AI coding agents across code, game systems, procedural art/music
and dialogue writing; character voices are ElevenLabs text-to-speech
(user-key model above). Human direction: concept, combat tuning, line
writing and final QA.
