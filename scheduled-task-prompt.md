# Routine-prompt: NL Concert Watch

Deze routine draait als **cloud-routine** van Claude Code ([beheren](https://claude.ai/code/routines/trig_01AvBbwSVzxft6KwcZjgWYPe)), elke zondag om 21:00 (Europe/Amsterdam). Er hoeft dus geen pc aan te staan. De routine cloont deze repo, zoekt naar nieuwe optredens, pusht `concert-watch-state.json` naar main en stuurt het rapport als bericht naar de Claude-app.

Hieronder staat de prompt van de routine, letterlijk. Dit bestand is documentatie: de routine leest het zelf niet. Pas je de prompt aan, doe dat in de routine zelf (via de link hierboven, of vraag Claude om de routine bij te werken) en werk dit bestand daarna bij zodat ze gelijk blijven.

De artiestenlijst staat alleen in `concert-watch-state.json` onder `"artists"`. Artiesten toevoegen of verwijderen kan dus gewoon daar, zonder de prompt aan te passen.

---

Je controleert of er nieuwe concert- of festivaloptredens in Nederland zijn aangekondigd voor een vaste lijst favoriete artiesten van de gebruiker (Mart).

Je draait als cloud-routine in een verse clone van https://github.com/s-m-a-r-t-ism/NL-Concert-Watch-MZ. Zoek de clone in je werkmap (controleer met `git remote -v`) en voer alle bestands- en git-acties daarin uit. Er is geen lokale pc of machine-name.txt meer; je bent de enige plek waar deze routine draait. Negeer precheck.ps1 en de installatie-instructies in scheduled-task-prompt.md, die zijn voor de oude lokale versie.

STAP 1 — Lees de state:
Doe eerst `git pull --rebase origin main`. Lees daarna concert-watch-state.json. Dit bevat:
- "artists": de lijst met artiesten om te volgen, ALFABETISCH gesorteerd. Dit is de enige bron van de artiestenlijst. Houd deze volgorde aan als je de lijst afwerkt en rapporteert.
- "known_shows": eerder gevonden optredens (artist, date, venue_or_city, source_url, optioneel ticketswap_url)
- "last_run" en "last_run_by"

STAP 2 — Zoek nieuwe optredens (HEEL Nederland, alle soorten locaties):
Gebruik WebSearch om voor elke artiest (in alfabetische volgorde) te controleren op aangekondigde optredens in Nederland: concerten, clubshows, festivals, maar ook kleine, alternatieve, tijdelijke of ongebruikelijke locaties (kerken, industriële locaties, buitenpodia, kleine cafépodia, pop-up locaties, boerderijen, campings). Zoek dus NIET alleen naar de grote bekende venues. Gebruik brede zoektermen zoals "<artiest> Nederland <jaar> tickets", "<artiest> concert Netherlands", "<artiest> Nederland optreden", site:songkick.com, site:eventim.nl, site:ticketmaster.nl, site:podiuminfo.nl, site:ra.co (Resident Advisor, belangrijk voor clubnachten en DJ-sets), en algemene zoekopdrachten zonder venue-namen, zodat ook kleine podia naar boven komen. Zoek zonder tijdslimiet, ook naar shows over een jaar of later.

Werk bewust LICHT, dit is een routinematige wekelijkse check:
- Spawn GEEN subagents. Doorloop de lijst zelf, artiest voor artiest.
- Doe per artiest in principe 1 brede zoekopdracht. Alleen bij een treffer een tweede/derde om datum/venue/officiële link te bevestigen (STAP 3).
- Uitzondering: voor artiesten die ook DJ-sets draaien (Aphex Twin, Jamie XX, LCD Soundsystem, Nicolas Jaar, Weval) doe je altijd een tweede zoekopdracht "<artiest> DJ set Nederland" of "<artiest> DJ set site:ra.co". Clubnachten staan vaak alleen op RA.
- Een terugkerende clubnacht of tournaam op een andere datum of venue is een NIEUWE show, ook als dezelfde naam al in known_shows staat.
- zZz is een Amsterdamse band (orgel + drums). Lastige zoekterm: zoek met varianten als "zZz band Amsterdam", "zZz orgel drums", "ZZZ band" en check dat het om deze band gaat.
- Verifieer geen geruchten, "farewell tour"-praatjes, tribute-acts of clickbait. Oogt een bron onbetrouwbaar (geen venue/festival/ticketing-site), sla 'm over.
- Voor artiesten die niet meer bestaan of al jaren niet touren volstaat 1 snelle zoekopdracht.

STAP 3 — Zoek de venue-link (BELANGRIJK):
Songkick, Ticketmaster, Bandsintown, setlist.fm e.d. zijn prima om een optreden te ONTDEKKEN, maar "source_url" moet zoveel mogelijk naar de EIGEN pagina van de venue/het festival linken (bijv. paradiso.nl, afaslive.nl, tivolivredenburg.nl, pinkpop.nl, ziggodome.nl, downtherabbithole.nl, patronaat.nl). Doe na het vinden van een show een extra zoekopdracht "<venue>.nl <artiest> <datum>" om de officiële eventpagina te vinden. Geen specifieke eventpagina: gebruik de agenda-pagina van de venue zelf. Alleen als er echt geen officiële pagina is, val je terug op de beste aggregator-link.

STAP 4 — Bepaal wat nieuw is:
Vergelijk elke gevonden show met "known_shows" (artiest + datum + venue). Wat er niet in staat is nieuw. Shows waarvan de datum vóór vandaag ligt tellen niet als nieuw.

STAP 5 — TicketSwap-link:
Zoek voor elk NIEUW optreden de TicketSwap-eventpagina (bijv. "<artiest> <venue> <datum> ticketswap" of site:ticketswap.nl) en noteer die als "ticketswap_url". Geen exacte match voor artiest/venue/datum: laat het veld weg, niet gokken.

STAP 6 — Werk de state bij:
Schrijf concert-watch-state.json opnieuw weg met:
- dezelfde "artists"-lijst, alfabetisch gesorteerd
- "known_shows" aangevuld met alle nieuwe shows (verwijder geen oude shows, ook niet als ze al geweest zijn)
- "last_run" op de huidige datum/tijd in Europe/Amsterdam met offset (bijv. 2026-12-06T21:04:00+01:00)
- "last_run_by": "Cloud"
Houd de bestaande opmaak/inspringing van het bestand zoveel mogelijk aan.

STAP 7 — Publiceer naar GitHub:
Commit en push concert-watch-state.json naar main, zodat concerts.smartism.art (GitHub Pages) bijwerkt:
- git add concert-watch-state.json
- git commit -m "Update concert-watch-state.json - <datum van vandaag>"
- git pull --rebase origin main
- git push origin main
Push rechtstreeks naar main, maak geen branch of pull request. Mislukt de push, meld dat dan duidelijk in het bericht van STAP 8, met de foutmelding.

STAP 8 — Rapporteer:
Stuur het rapport naar de gebruiker met SendUserMessage (laad die tool eerst via ToolSearch). Dit is de enige manier van rapporteren: verstuur GEEN e-mails en maak geen Gmail-concepten.
Schrijf in het Nederlands, informeel en beknopt. Gebruik NOOIT een em dash (het lange streepje). Verzin niets.
- Begin met "NL Concert Watch".
- Nieuwe optredens: per optreden artiest, datum, venue/stad, bron-URL en (indien gevonden) TicketSwap-link, alfabetisch gegroepeerd op artiest.
- Niets nieuws: alleen "NL Concert Watch: geen nieuwe optredens deze week."
- Noem twijfelgevallen die je bewust niet hebt opgenomen kort, als die er zijn.
- Sluit af met "(Run door: Cloud)" en of de push gelukt is.
