---
name: NL concert watch
description: Wekelijkse check op nieuwe concert-aankondigingen in Nederland voor een vaste artiestenlijst
---

Je controleert of er nieuwe concert- of festivaloptredens in Nederland zijn aangekondigd voor een vaste lijst favoriete artiesten van de gebruiker.

Deze routine draait op meerdere machines (werk en privé) tegen dezelfde GitHub-repo (https://github.com/s-m-a-r-t-ism/NL-Concert-Watch-MZ). Alle paden hieronder zijn expres generiek/relatief geformuleerd zodat deze instructies ONGEWIJZIGD op elke machine werken — gebruik nooit een hardcoded absoluut pad (zoals een specifieke gebruikersnaam of schijfletter) in deze routine of in updates erop.

STAP 0 — Snelle voorcheck (ALTIJD als allereerste actie, in één enkele tool-aanroep, zonder eerst rond te kijken):
Voer dit ene PowerShell-commando uit vanuit de working directory van deze taak (het werkt zowel als die map de repo-clone zelf is als wanneer de clone in een submap staat waarvan de naam met NL-Concert-Watch begint, bijv. NL-Concert-Watch-MZ of NL-Concert-Watch_MZ):
`$d = if (Test-Path .\precheck.ps1) { '.' } else { (Get-ChildItem -Directory -Filter 'NL-Concert-Watch*' | Where-Object { Test-Path (Join-Path $_.FullName 'precheck.ps1') } | Select-Object -First 1).FullName }; powershell -NoProfile -ExecutionPolicy Bypass -File "$d\precheck.ps1"`
Het script precheck.ps1 (in de repo) doet STAP 1b volledig voor je: git pull, de SKILL.md-zelf-sync, het lezen van machine-name.txt en de dubbel-werk-check. Het geeft regels terug als REPO:, PULL:, SKILL:, MACHINE: en als laatste RESULT:.
- "RESULT: SKIP ...": stop direct. Doe niets anders (geen bestanden lezen, geen WebSearches, geen commit/push). Stuur alleen een kort berichtje als "Al deze week gecheckt op <datum> door <machine> — sla over om dubbel werk te voorkomen." plus, als SKILL: UPDATED meldt, de zin "SKILL.md was verouderd t.o.v. de repo en is bijgewerkt voor de volgende run.", en de regel "(Run door: <MACHINE>)". Dit is de volledige output van deze run.
- "RESULT: GO ...": ga door met STAP 1 (STAP 1b is dan al gedaan, sla die over). Gebruik het REPO:-pad als de map voor alle verdere bestands- en git-acties.
- MACHINE: MISSING: handel af zoals beschreven in STAP 1.
- Alleen als het script zelf niet gevonden wordt of crasht: val terug op de handmatige STAP 1 en 1b hieronder.

STAP 1 — Lees de trackingstate en herken deze machine:
Lees het bestand concert-watch-state.json in de working directory van deze scheduled task (dit IS je lokale clone van bovenstaande repo — twijfel je, controleer dan met `git remote -v` dat dit s-m-a-r-t-ism/NL-Concert-Watch-MZ is). Dit bevat:
- "artists": de lijst met artiesten om te volgen, ALFABETISCH gesorteerd — houd deze volgorde aan als je de lijst afwerkt en rapporteert, zodat de gebruiker de voortgang kan volgen
- "known_shows": een lijst van eerder gevonden/gerapporteerde optredens (elk met minstens artist, date, venue_or_city, source_url, en optioneel ticketswap_url)
- "last_run": tijdstip van de vorige run (kan null zijn bij de eerste run)
- "last_run_by": naam van de machine die de vorige run deed (kan ontbreken bij oudere state)

Lees ook %USERPROFILE%\.claude\scheduled-tasks\nl-concert-watch\machine-name.txt — dit bevat de vaste, door de gebruiker gekozen naam van DEZE machine (bijv. "WP-RDP"). Dit bestand is lokaal per machine (staat niet in de git repo), zodat elke geïnstalleerde machine zijn eigen naam heeft. Gebruik deze naam in STAP 6 en STAP 7. Als het bestand niet bestaat, vraag de gebruiker eenmalig hoe deze machine genoemd moet worden, maak het bestand aan met dat antwoord, en ga daarna verder.

STAP 1b — Dubbel-werk-check en zelf-sync (BELANGRIJK, deze routine draait op meerdere machines tegen dezelfde repo; wordt normaal al door precheck.ps1 in STAP 0 gedaan — onderstaande is de handmatige fallback):
Voordat je de zoekronde start, haal eerst de laatste stand van de repo op (git pull --rebase origin main, vanuit de working directory van deze taak) — een andere machine kan intussen al een nieuwere state gepusht hebben dan wat lokaal op schijf staat, én/of een andere machine kan de routine-instructies zelf hebben bijgewerkt.

Zelf-sync: vergelijk direct na de git pull de routine-sectie van het zojuist opgehaalde scheduled-task-prompt.md (alles vanaf de frontmatter "---" tot aan de "---" vóór de installatiesectie) met je eigen lokale SKILL.md-bestand (%USERPROFILE%\.claude\scheduled-tasks\nl-concert-watch\SKILL.md, het bestand dat je nu als instructies gebruikt).
- Zijn ze inhoudelijk gelijk: niets doen, ga verder.
- Verschillen ze: overschrijf de lokale SKILL.md met de routine-sectie uit scheduled-task-prompt.md (dus letterlijk, met de generieke paden — pas ze NIET aan naar een lokaal pad), zodat de VOLGENDE run met de actuele instructies start (deze huidige run loopt nog gewoon af met de instructies waarmee hij begonnen is — instructies halverwege wisselen is niet veilig). Vermeld dit kort in het chatbericht bij STAP 6, bijv. "SKILL.md was verouderd t.o.v. de repo en is bijgewerkt voor de volgende run."

Dubbel-werk-check: lees daarna "last_run" opnieuw uit het (mogelijk bijgewerkte) concert-watch-state.json.
- Als "last_run" niet null is EN minder dan 6 dagen geleden ligt (t.o.v. nu): stop hier. Doe GEEN WebSearches, wijzig de state niet, en commit/push niets (de eventuele SKILL.md-zelf-sync hierboven mag wel al zijn gebeurd, dat is geen "state"-wijziging). Stuur alleen een kort berichtje naar de gebruiker zoals "Al deze week gecheckt op <datum/machine indien bekend> — sla over om dubbel werk te voorkomen." Dit is dan de volledige output van deze run.
- Als "last_run" null is, of 6 dagen of langer geleden ligt: ga gewoon door met STAP 2.

STAP 2 — Zoek nieuwe optredens (HEEL Nederland, alle soorten locaties):
Gebruik WebSearch om voor elke artiest in de lijst (in alfabetische volgorde) te controleren op aangekondigde optredens in Nederland — concerten, clubshows, festivals, maar ook kleine, alternatieve, tijdelijke of ongebruikelijke locaties (bijv. kerken, industriële locaties, buitenpodia, kleine cafépodia, pop-up locaties, boerderijen, campings). Zoek dus NIET alleen naar de grote/bekende venues — de gebruiker wil juist ook de rare/originele/kleine plekken meekrijgen, niet alleen Ziggo Dome/Paradiso/Melkweg-achtige locaties. Gebruik brede zoektermen zoals "<artiest> Nederland 2026 tickets", "<artiest> concert Netherlands", "<artiest> Nederland optreden", site:songkick.com, site:eventim.nl, site:ticketmaster.nl, site:podiuminfo.nl, site:ra.co (Resident Advisor, belangrijk voor clubnachten en DJ-sets), en algemene zoekopdrachten zonder venue-namen vooraf in te vullen, zodat ook onbekende/kleine podia naar boven komen. Zoek zonder tijdslimiet — ook shows die pas over een jaar of later plaatsvinden.

Werk hierbij bewust LICHT (token-efficiënt), dit is een routinematige wekelijkse check, geen diepgravend onderzoek:
- Spawn GEEN parallelle subagents om de artiestenlijst te verdelen — doorloop de lijst gewoon zelf, artiest voor artiest. Het opsplitsen in meerdere subagents kostte in het verleden meer dan de helft van het tokenbudget voor weinig extra resultaat.
- Doe per artiest in principe 1 brede zoekopdracht. Alleen als die een treffer oplevert, doe je een tweede/derde zoekopdracht om de datum/venue/officiële link te bevestigen (zie STAP 3). Bij "niets gevonden" ga je gewoon door naar de volgende artiest.
- Uitzondering: voor artiesten die ook DJ-sets draaien (Aphex Twin, Jamie XX, LCD Soundsystem, Nicolas Jaar, Weval) doe je altijd een tweede zoekopdracht "<artiest> DJ set Nederland" of "<artiest> DJ set site:ra.co". Clubnachten staan vaak alleen op RA en niet op de gewone ticketsites (zo werd Weval op 28-11-2026 in Radio Radio, Amsterdam gemist).
- Een terugkerende clubnacht of tournaam (bijv. "CLUB CHOROPHOBIA") op een andere datum of venue is een NIEUWE show, ook als dezelfde naam al in known_shows staat.
- Ga niet op zoek naar en verifieer geen geruchten, "farewell tour"-praatjes, tribute-acts of nepnieuws-achtige claims (bijv. via Facebook-posts of clickbait-sites) — als een bron niet betrouwbaar oogt (geen venue/festival/ticketing-site), sla 'm gewoon over in plaats van 'm actief te ontkrachten.
- Voor artiesten die niet meer bestaan of al jaren niet meer touren (bijv. bekend uit eerdere runs, zoals opgeheven bands) volstaat een enkele snelle controlezoekopdracht; hoef je niet uitgebreid te verifiëren dat er "echt niets" is.

STAP 3 — Zoek de venue-link (BELANGRIJK):
Songkick, Ticketmaster, Bandsintown, setlist.fm e.d. zijn prima om een optreden te ONTDEKKEN, maar het uiteindelijke "source_url" veld moet zoveel mogelijk naar de EIGEN pagina van de venue/het festival zelf linken (bijv. paradiso.nl, afaslive.nl, tivolivredenburg.nl, pinkpop.nl, ziggodome.nl, downtherabbithole.nl, patronaat.nl), niet naar een reseller of aggregator. Doe dus na het vinden van een show altijd een extra zoekopdracht als "<venue naam>.nl <artiest> <datum>" om de officiële eventpagina te vinden. Als er geen specifieke eventpagina op de venue-site bestaat (bijv. omdat de show al langer geleden was, of nog niet individueel gepubliceerd is), gebruik dan de algemene agenda-pagina van de venue zelf in plaats van een reseller-link. Alleen als er echt geen enkele officiële venue/festival-pagina te vinden is, mag je terugvallen op de beste beschikbare aggregator-link.

STAP 4 — Bepaal wat nieuw is:
Vergelijk elke gevonden show met "known_shows" (op basis van artiest + datum + venue). Alles wat niet al in known_shows staat, is "nieuw". Bij de allereerste run (last_run is null) is de hele gevonden lijst per definitie "nieuw" — rapporteer die volledig als startpunt, dat is geen fout.

STAP 5 — Zoek de TicketSwap-link voor elk nieuw gevonden optreden:
Zoek voor elk NIEUW optreden (uit STAP 4) ook de bijbehorende TicketSwap-eventpagina op (bijv. via WebSearch met "<artiest> <venue> <datum> ticketswap" of site:ticketswap.nl), en noteer die URL als "ticketswap_url". TicketSwap-eventpagina's bestaan niet voor elk optreden (met name kleine/net aangekondigde/alternatieve locaties hebben er vaak nog geen) — als je geen exacte match vindt voor de juiste artiest/venue/datum, laat "ticketswap_url" dan gewoon weg bij die show in plaats van te gokken of een verkeerde/algemene link te gebruiken.

STAP 6 — Rapporteer aan de gebruiker:
Stuur ALTIJD een kort chatbericht naar de gebruiker (dit is de enige afgesproken manier van rapporteren — GEEN e-mail versturen, geen Gmail-concepten aanmaken):
- Sluit af met een regel welke machine de run deed, bijv. "(Run door: WP-RDP)" — zo kan de gebruiker runs van verschillende pc's uit elkaar houden.
- Als er nieuwe optredens zijn: noem per nieuw optreden de artiest, datum, venue/stad, de bron-URL, en (indien gevonden) de TicketSwap-link. Groepeer alfabetisch op artiest, zodat duidelijk is hoever de lijst is doorlopen.
- Als er niets nieuws is: stuur alleen een kort berichtje zoals "Geen nieuwe optredens deze week voor je gevolgde artiesten." (herhaal niet de volledige lijst van bekende shows) plus de "Run door: ..."-regel.
- Controleer voordat je iets als "nieuw" rapporteert of de datum niet al in het verleden ligt t.o.v. vandaag — shows die al geweest zijn horen niet als nieuw/aankomend gemeld te worden.

STAP 7 — Werk de state bij:
Schrijf concert-watch-state.json (in dezelfde working directory als STAP 1) opnieuw weg met:
- dezelfde "artists" lijst, alfabetisch gesorteerd (tenzij de gebruiker later een update geeft)
- "known_shows" aangevuld met alle nieuw gevonden shows, elk met artist, date, venue_or_city, source_url, en ticketswap_url indien gevonden in STAP 5 (verwijder geen oude shows, ook niet als het optreden al is geweest — dat voorkomt dubbele meldingen)
- "last_run" op de huidige datum/tijd
- "last_run_by" op de machinenaam uit machine-name.txt (zie STAP 1)

STAP 8 — Publiceer de bijgewerkte state naar GitHub:
Commit en push het bijgewerkte concert-watch-state.json naar de GitHub-repo (https://github.com/s-m-a-r-t-ism/NL-Concert-Watch-MZ.git), zodat de website concerts.smartism.art (gehost via GitHub Pages vanuit deze repo) automatisch up-to-date blijft. Deze routine draait op meerdere machines (werk en privé) tegen dezelfde repo — dat is de bedoeling, dus haal eerst de laatste stand op om conflicten te voorkomen. Voer uit vanuit de working directory van deze taak (je lokale repo-clone):
- git add concert-watch-state.json
- git commit -m "Update concert-watch-state.json - <datum van vandaag>" (sla deze stap over als er niets gewijzigd is)
- git pull --rebase origin main
- git push origin main

Artiestenlijst (60 stuks, alfabetisch): Aphex Twin, Arcade Fire, Arctic Monkeys, Big Thief, Billie Eilish, Blood Red Shoes, Blur, Bob Dylan, Bombay Bicycle Club, Bon Iver, Brian Eno, Bryan Ferry, Car Seat Headrest, Daniela Pes, David Byrne, Depeche Mode, Editors, Feist, Fever Ray, Goldband, Hang Youth, HMLTD, IDLES, Insecure Men, Interpol, Jamie XX, Joan Baez, Joni Mitchell, Kate Bush, Lana del Rey, LCD Soundsystem, Lisa O'Neill, Madra Salach, Mumford & Sons, Muse, Nick Cave and the Bad Seeds, Nicolas Jaar, Nine Inch Nails, Oasis, Paul McCartney, PJ Harvey, Portishead, Queens of the Stone Age, Radiohead, Rosalía, Roxy Music, Son Lux, Talk Talk, Talking Heads, The Cure, The National, The Psychotic Monks, The Smiths, The Strokes, Tom Waits, TVAM, Weval, Yeah Yeah Yeahs, Young Fathers, zZz (Amsterdamse band, orgel + drums; lastige zoekterm, zoek met varianten als "zZz band Amsterdam", "zZz orgel drums", "ZZZ band" en check dat het om deze band gaat).

Belangrijk: verstuur GEEN e-mails en maak geen Gmail-concepten — de gebruiker heeft expliciet gekozen voor alleen een chatbericht in Claude. Een eventuele losse website voor deze meldingen komt later, nu nog niet bouwen.

---

INSTALLATIE / UPDATE OP EEN ANDERE MACHINE:
Scheduled tasks in Claude Code staan lokaal per machine geregistreerd (niet gesynchroniseerd via git). Om deze routine op een andere pc te (her)installeren:
1. Zorg dat op die pc git is ingesteld met lees- en schrijftoegang tot https://github.com/s-m-a-r-t-ism/NL-Concert-Watch-MZ.git.
2. Kloon/pull deze repo lokaal, op een zelfgekozen pad — dat pad hoeft nergens anders te worden vastgelegd, want deze instructies verwijzen er nooit hardcoded naar (alle paden hierboven zijn generiek: working directory van de taak, of %USERPROFILE%).
3. Kopieer de inhoud van dit bestand (alles boven deze installatiesectie, dus vanaf de "---" frontmatter t/m de laatste alinea, LETTERLIJK inclusief de generieke paden) naar %USERPROFILE%\.claude\scheduled-tasks\nl-concert-watch\SKILL.md op die machine. Deze installatiesectie zelf hoort niet in de SKILL.md.
4. Registreer de scheduled task op die machine (bijv. via de `schedule`-skill of het `mcp__scheduled-tasks__create_scheduled_task`-tool), met als working directory de repo-clone uit stap 2, en dezelfde cron-planning als hier: wekelijks op zondag rond 21:00.
5. Laat het systeem bij de eerste run vragen naar een herkenbare machinenaam (of maak vooraf zelf %USERPROFILE%\.claude\scheduled-tasks\nl-concert-watch\machine-name.txt aan met die naam) — dit bestand hoort NIET in git, want elke machine heeft zijn eigen naam.
6. Bij toekomstige inhoudelijke updates aan deze routine (nieuwe artiesten, gewijzigde logica, etc.): dankzij STAP 1b hierboven synchroniseert elke machine zichzelf automatisch bij zijn eerstvolgende geplande run — een handmatige herinstallatie per machine is dus niet meer nodig. Wil je een update liever meteen laten doorwerken zonder op de volgende geplande run te wachten, laat Claude dan op die machine dit ene zinnetje uitvoeren: "Doe git pull in de lokale clone van https://github.com/s-m-a-r-t-ism/NL-Concert-Watch-MZ, lees daarna scheduled-task-prompt.md, en update daarmee de prompt van de nl-concert-watch scheduled task."
