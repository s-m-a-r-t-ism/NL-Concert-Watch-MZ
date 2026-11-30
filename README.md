# NL Concert Watch

Wekelijkse routine die controleert of favoriete artiesten optreden in Nederland.

## Bestanden

- `concert-watch-state.json`: de gevolgde artiestenlijst, alle al gemelde optredens (`known_shows`) en het tijdstip van de laatste run. Wordt elke week bijgewerkt door de routine.
- `index.html`: de website ([concerts.smartism.art](https://concerts.smartism.art)), leest `concert-watch-state.json` in.
- `scheduled-task-prompt.md`: de prompt van de routine, ter documentatie.
- `CNAME`: custom domain voor GitHub Pages.

## Routine

De check draait als cloud-routine van Claude Code, elke zondag om 21:00 (Europe/Amsterdam). Er hoeft geen pc aan te staan. Beheren: [claude.ai/code/routines](https://claude.ai/code/routines/trig_01AvBbwSVzxft6KwcZjgWYPe).

Artiesten toevoegen of verwijderen: pas `"artists"` aan in `concert-watch-state.json` (alfabetisch houden).

## Rapportage

De routine stuurt alleen een bericht naar de Claude-app (geen e-mail/Gmail-concepten) met nieuwe optredens sinds de vorige run, of een kort berichtje als er niets nieuws is.
