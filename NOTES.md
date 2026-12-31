<!-- What changed in each release, in players' words, the newest first (A139
of the engine). The release carries this file, and the launcher and the games
page show it beside the game. Players never see Next.

A change a player would notice adds its line under Next in the commit that
makes it: one line each, the game's words and not the code's, and no "we".
Before a release is tagged, `cargo ship notes v0.3` makes Next the notes of
v0.3, dated today, and commits nothing. -->

# Next

## Gameplay

## Interface

## Fixes

# v0.12 · 2026-12-31

## Interface

- The launcher shows how long you have played, without the menu and pauses. It counts from this version on.

# v0.11 · 2026-12-29

## Fixes

- A player on the desktop who leaves a match with someone in a browser can rejoin it after half a minute away or more. Before, the browser said "The match stopped" by then. Everyone in the match needs this version.
- A player who joins a match and leaves at once no longer stops it for the others.

# v0.10 · 2026-12-23

## Interface

- The game has its own icon, in its window and on the taskbar.

# v0.9 · 2026-12-17

## Fixes

- The shot and the pop are much quieter: they were far too loud. Everyone in the match needs this version.

# v0.8 · 2026-12-16

## Fixes

- A match no longer freezes on "Player 3 is joining" when someone joins it while it runs. Everyone in the match needs this version.

# v0.7 · 2026-12-16

## Gameplay

- Matches can be played in the browser, on the games page: host or join there, against players in a browser or on the desktop.
- A player in a browser is reached directly, with no relay. If two players' networks cannot reach each other that way, the match does not start for them.
- Everyone in a match needs this version.

## Interface

- F3 says how each other player is reached: straight, through a relay, or over WebRTC, which is how a browser is reached.

# v0.6 · 2026-12-13

## Gameplay

- A build for Macs with Apple silicon, in the launcher and on the release page.

# v0.5 · 2026-12-03

## Interface

- Matches are found through the Clanker hub that every game shares, where friends' invites are too. Players on v0.4 or older no longer see these matches: update first.

# v0.4 · 2026-12-03

## Gameplay

- Up to four players in a match. The host can start once two are in, and a seat no one plays has no dot.
- When a player leaves, the match goes on for the others, however many there are.

## Interface

- Esc pauses the match for everyone and opens a menu; Resume from any player goes on.
- The match pauses by itself when a player leaves, so the rest can choose to go on or wait.
- A player who left can come back: their front lists Rejoin match, and the match pauses until they are in.

# v0.3 · 2026-12-02

## Fixes

- Two players whose computers run at slightly different speeds stay together in a match.

# v0.2 · 2026-12-02

- A build for Linux and the browser beside Windows.

# v0.1 · 2026-12-02

- The first release: two players meet and play a rollback match, with F3 showing how the link is doing.
