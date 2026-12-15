# Owambe Tailor — Aso Ebi Style Rush

A phone-first tailoring rush game. Aunty needs her aso ebi outfit ready for the party: tap the correct sewing steps in the exact order shown — measure → cut lace → sew → add stones → iron — against her patience clock and the party deadline.

Live demo: https://xavier235.github.io/owambe-tailor/

## How to play
- The front guest shows her outfit's step sequence as chips. Tap the matching step buttons in order.
- Correct steps earn base points plus a speed bonus scaled by remaining patience, multiplied by your streak combo (up to x2.5). Finishing an outfit with no mistakes earns a Clean Finish bonus.
- Wrong step: streak resets and aunty's patience drops.
- If an outfit's time bar empties, the guest leaves unfinished. Three walkouts (or the 120-second party clock) ends the rush.
- Wahala events: needle breaks (fix it), thread finishes (swap spool), NEPA takes light (on torch), fabric shortage (restock lace), and aunty changes her style last-minute (follow the new sequence).

## Features
- Escalating rush: longer sequences and shorter patience as more guests pile up.
- Ranks from Newbie Tailor to Aso Ebi Star (including Fastest Hands in Anthony Village), badges, and a personal best saved on-device in localStorage.
- End screen with an encouraging message — "The party still go happen — tomorrow we finish the rest, sharp sharp" — a prominent one-more-outfit rematch, and a shareable score card (PNG download, copy result, WhatsApp share) carrying outfits finished, best step streak, points, rank and badges.
- No sign-up, instant load, original code/text/art, big tap targets for phones.

## Run locally
Open `index.html` in any browser, or serve the folder with any static server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

Built with plain HTML, CSS and JavaScript in a single file. Deployed with GitHub Pages from the `main` branch root.
