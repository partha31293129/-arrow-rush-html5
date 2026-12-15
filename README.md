# ARROW RUSH — HTML5 Web Edition

A browser-playable HTML/CSS/JavaScript implementation based on the supplied Android Kotlin source.

## Run
Open `index.html` in a modern browser. No build step or external library is required.

## Controls
Tap/click an arrow only when its exit path to the board edge is clear. Blocked taps cost one heart; three wrong taps end the run. Hints highlight a removable arrow and use hint credits, then 40 coins. Progress is saved in browser localStorage.

## Porting notes
This is a new web implementation of the core arrow-escape gameplay and level progression, not a byte-for-byte conversion. The puzzle generator uses JavaScript randomness, so layouts will differ from Kotlin's seeded Random output. The supplied Android app's sound/haptics, full settings, daily rewards, and every original screen/effect are not all ported yet. The current build has no Poki SDK or advertising integration. Before submission, test on mobile and desktop and follow Poki's current developer onboarding and SDK requirements.
