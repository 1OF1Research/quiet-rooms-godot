# Quiet Rooms for Godot — free lofi and ambient loops

Six loopable music tracks for Godot projects — inns, homes, quiet exploration, night travel, and one burst of combat energy — offered free under the MIT License (see `LICENSE`).

Music by 1OF1 — https://smol.xyz/artists/CBNORBI4DCE7LIC42FWMCIWQRULWAUGF2MH2Z7X2RNTFAYNXIACJ33IM

## Mirror home

This same pack also lives on Hugging Face as an open mirror — the dataset card, the licence, and every track, free to take file by file: https://huggingface.co/datasets/nootxlm/quiet-rooms-godot

## The tracks

All files are MP3, in `audio/`, named by family and title.

### Calm beds — inns, homes, quiet exploration

1. **The Level Where Rest is Progress** — cozy lofi, minimal sleepy drums, brushed snare — 119.96 s.
   Page: https://smol.xyz/0d8ca06e72e2fb1ff51a9a03aa39b67f400ab001dfb2779070c75a72dc7738d7
   **Loop answer: loops with a soft join.** The tail fades low and the head opens at full level, so the seam lands as a phrase restart, with no click in it. Named that way here, never called seamless.
2. **Lullaby for a Slow Orbit** — space age ambient, instrumental, warm theremin lead — 229.99 s.
   Page: https://smol.xyz/499258976c40c2835e60379e4a0bff82ad58e110f2b5b8c3a115fd5b88567daf
   **Loop answer: loops clean** — silence at both ends, no boundary step.
3. **The Hours Before the City** (noot) — chill instrumental suite, warm fingerstyle bass — 278.42 s.
   Page: https://smol.xyz/fe9ca57a3a785d581bbb4c5c9b8678bebb2f3366632e6e2abbd94261ac733717
   **Loop answer: loops clean** — the tail settles to silence exactly at the boundary and the head rises from silence.

### Atmosphere — night travel, ruins, weather over old stone

4. **The Quiet Car After** (noot) — atmospheric progressive metal, melancholic psychedelic rock — 309.97 s.
   Page: https://smol.xyz/9af2d85c5f5a1e2f92ee09a5d54d48f2ca9d68ae696cc6ee96ce8b8811b224ef
   **Loop answer: loops clean** — near-silence at both ends.
5. **Silver Runners on the Ridge** (noot) — instrumental chamber prog, soaring lead guitar, fingerpicked 12-string — 211.89 s.
   Page: https://smol.xyz/27835f65165b669b557e5bfe28c8f4bdbda04bc1760d59f7c7d1c5318cc52823
   **Loop answer: loops clean** — silence at both ends.

### Energy — combat and chase

6. **Running Out of Midnight** — groove-first, solo-heavy djent — 274.88 s.
   Page: https://smol.xyz/5f0faa53758e1a02a44425552db4e411ad3af1526fe7db18691cea2da43961f9
   **Loop answer: loops clean** — both ends fade to near-silence; the join is a fade-out/fade-in shape.

Loop behaviour was measured per track (Nexus seam check, 2026-12-20, on the same files as the making service serves them) and is stated here exactly as measured — five of the six loop cleanly; one loops with a soft phrase-restart join, named where it stands.

One honest delivery note: four of the six tracks (1, 2, 4, 6) decode with peaks above 0 dBFS on that check's summed read. The files here are as the making service serves them; set your bus levels with that in mind.

## Use in Godot

Import any MP3 from `audio/` as usual. For the five clean tracks, set the import's loop mode to Forward with loop begin 0 and loop end at the full length, and the track will cycle without a seam. Track 1 loops as a phrase restart — it suits scene-length beds where a gentle re-beginning every two minutes feels natural.

## How this music was made

Every track in this pack was generated with Smol (smol.xyz), a song-generation service, from written prompts composed for each track's scene. The maker's work on each track: the written prompt; selection of the finished take from the generated takes against a written gate (steady tempo, soft ending, no sudden changes); gain-only level setting; and the naming, ordering, and notes in this pack. No samples, no third-party lyrics, and no other artist's recording is used in any track. Files are MP3, as the making service delivers them.

## Credit

Music by 1OF1 — https://smol.xyz/artists/CBNORBI4DCE7LIC42FWMCIWQRULWAUGF2MH2Z7X2RNTFAYNXIACJ33IM

Keeping the copyright and permission notice from `LICENSE` with the tracks is the one condition of the licence; the credit line above is the friendly form of it. If a track finds a home in your game, a line in your credits is gladly received — and the maker would love to hear where the quiet rooms ended up.
