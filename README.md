# JH Match Logger v2.6

## v2.6 changes
- Side-by-side team lists stretch to fill the lineup panel, with larger names and shirt numbers. Small displays or unusually long lists can scroll rather than clip players.
- Four labelled incident columns: Attacking, Defensive, General play and Production. All v2.5 incidents retained; BAD PLAY and OFFSIDE added.
- Larger numbered camera buttons; custom camera controls retained.
- Edit any existing log using its Edit button. Player, team, 25 fps timecode, incident, clip, cameras, EVS, rating and notes can be amended. Editing historical substitutions only corrects the log, not the current lineup.
- Rebranded to JH Match Logger. The original internal app ID and storage key are preserved; the app attempts to reuse an existing LL Match Logger profile. Export important logs as a backup before upgrading.

## Build on Windows (same workflow as v2.5)
Upload/extract the contents of this source ZIP into your existing GitHub repository, replacing the old files. In Actions, run **Build Windows App**. Download **JH-Match-Logger-Windows** from the completed run and extract its portable EXE. Alternatively run `npm install --no-package-lock` then `npm run build:win` on Windows.

## Previous release notes

Gallery-focused football logger.

## v2.5 changes
- Keeps the proven FotMob fixture parser from v2.3.
- Get Line-ups uses the selected fixture's stored FotMob match ID and FotMob matchDetails lineup data.
- Validates the returned match and requires 11 starters for both teams before populating.
- Home and away starting XIs and substitutes are displayed side-by-side with no internal lineup scrolling at the app's normal desktop size.
- Larger interface typography, with larger/high-contrast timecodes in the event log.
- Clip number, EVS and Notes fields can be typed continuously without rerendering the row on every keystroke.
- Manual Team Sheets remain available as fallback.
- Fixtures remain the opening screen.

Build using the existing GitHub Actions workflow.


## v2.5 targeted changes
- FotMob league ID 142 is always mapped to EFL Trophy.
- Substitutions: select one XI player and one substitute from the same team, then choose SUBSTITUTION. The players swap between XI and bench and the log records OFF / ON.
- All other v2.4 behaviour is unchanged.
