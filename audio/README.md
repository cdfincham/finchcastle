# Finchcastle audio

Recorded sounds layered over the game's synthesized audio. Every sample has a synth fallback, and the wiring lives in the "SAMPLE AUDIO LAYER" script at the bottom of index.html (see the CFG block there to move a track to another level).

## Music (loops, keyed by biome)

| File | Plays in | Source |
|---|---|---|
| music/lair_vaskarr_halo-wine.mp3 | Vaskarr's Old Lair | halo-wine by louphilippe |
| music/hollow_deadwood_pale-white-faces.mp3 | Deadwood Hollow (and The Red Mist) | pale-white-faces by victor_natas |
| music/marsh_stickle_alien-jungle-arp.mp3 | Stickle Marsh (jungle-like level) | 120bpm_fm1_arp by iscence |
| music/heights_wind-bed.mp3 | Lantern Heights, as a wind bed under the synth music | generative-wind-noise-loop by kkenny101 |

Loops are crossfaded at the seam so they repeat without a gap. Music samples play when Christmas mode is off and the game is not in Birthday mode (CFG.skipModes).

## Sound effects

| File | Used for | Source |
|---|---|---|
| sfx/swings/swing_001.wav to swing_119.wav | Sword, dual blade, hatchet, book and rattle swings. One is picked at random per swing, never the same twice in a row. | ruler swing swipe by artninja, cut apart |
| sfx/swings/manifest.json | Where each swing came from in the original recording | |
| sfx/jump_bridge-impact.wav | Jump | bridge-jump-impact by huglex, trimmed to the impact |
| sfx/boss-sting_horror.mp3 | Replaces the screech when the Gaunt calls the wraiths and when the Leviathan wakes | horror-sting by qvantor |
