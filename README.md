# Antakshari Game Night — Project Context

## What this is
A single-file HTML game host app for running a 4-round Antakshari game night
with 20 players (3 teams of 6, 2 hosts/floaters). Designed to be projected on
a laptop screen and operated by the host.

## Current state
A working `antakshari_game_night.html` exists with:
- Persistent scoreboard (3 teams, +/- buttons, rename in Settings)
- Round 1: Hindi letter display (random or custom) + 10-min countdown timer
- Round 2: 6 song cards with file pickers for pre-loaded MP3s, cue timestamps,
  and reveal/hide antara answers
- Round 3: 6 lyric clue cards with optional hints and reveal/hide answers
- Round 4: 6 rapid-fire word cards with 60-second timer and progress bar
- Settings panel: team rename, score reset

## What still needs work / open questions
- [ ] Round 2 audio: need to pre-load MP3s and scrub to correct timestamps
      before game night. Consider adding a "seek to cue point" button per card.
- [ ] Round 1 timer: consider adding a 30-second "answer" buzzer variant
- [ ] Round 4: decide on scoring display (5 songs = 5 pts, or per-song tally?)
- [ ] Player count: 20 players, 3 teams of 6 = 18. 2 people are hosts/floaters.
      Confirm this or adjust team sizes.
- [ ] Mobile fallback: currently desktop/projected only. Not a priority.

## Tech stack
- Pure HTML/CSS/JS, single file, no dependencies, works fully offline
- Audio via browser File API (user loads local MP3s, no streaming)
- No build step, no server

## Song data

### Round 2 — Antara Round
| # | Song | Film | Cue In | Cue Out | Answer starts at |
|---|------|------|--------|---------|-----------------|
| 1 | Yeh Raat Yeh Chandni Phir Kahan | Jaal (1952), Hemant Kumar | 0:30 | 1:00 | 1:03 |
| 2 | Pyar Kiya To Darna Kya | Mughal-e-Azam (1960), Lata | 2:55 | 3:26 | 3:36 |
| 3 | Na Jaane Kahan Se Aayi Hai | Chalbaaz (1989) | 0:57 | 1:20 | 2:02 |
| 4 | Pehla Pehla Pyaar Hai | HAHK (1994) | 0:48 | 1:25 | 1:57 |
| 5 | Suraj Hua Maddham | K3G (2001) | 0:54 | 1:15 | 3:13 |
| 6 | Tum Hi Ho | Aashiqui 2 (2013) | 0:30 | 1:05 | 1:36 |

### Round 3 — Lyrics Round (read aloud, teams guess song)
| # | Lyric clue | Answer | Film |
|---|-----------|--------|------|
| 1 | Apna hi saaya dekh ke tum jaane jahan sharma gaye... | O Mere Dil Ke Chain | Mere Jeevan Saathi (1972) |
| 2 | Pyaar ki galliyan, baghon ki kaliyaan... | Mere Sapno Ki Rani | Aradhana (1969) |
| 3 | Tum jo kehdo toh chaand taaron ko tod launga... | Dil Ne Yeh Kaha Hai Dil Se | Dhadkan (2000) |
| 4 | Dil ki khata bhi hai kya... | Dil Deewana | Pardes (1997) |
| 5 | Jispe hum mar mite usko pata bhi nahi... | Pyar Kar | Dil To Pagal Hai (1997) |
| 6 | Dekh lo humko kareeb se... | Gazab Ka Hai Din | QSQT (1988) |

### Round 4 — Rapid Fire Words
Sanam, Khushi, Dard, Hawa, Dil, Raat

## Likely next tasks for Claude Code
- Add auto-seek button on Round 2 cards (jump audio to cue timestamp)
- Add a "Next song" flow to Round 2 so host can step through cards sequentially
- Export a printable host cheat sheet (PDF or print-friendly HTML)
- Add audience display mode (second window / fullscreen view showing only
  the current clue/word, not the answers)