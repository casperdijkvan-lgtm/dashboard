# Dashboard

Persoonlijk dashboard voor iPhone én Mac: https://casperdijkvan-lgtm.github.io/dashboard/

Eén app: scores invullen (Dagscore en Ochtendscore, tabblad **Invullen**) en bekijken. Tot december 2026 waren
Dagscore en Ochtendscore losse apps in `casperdijkvan-lgtm/dagscore`; die repository stuurt nu alleen nog door naar
`/dashboard/#dag` en `/dashboard/#ochtend`.

Bronnen:
- Supabase, tabel `scores`: soort `dag` en `ochtend` leest en schrijft deze app; `werk` komt van de Mac-app DevBoard
  en leest hij alleen.
- Dropbox `/Apps/HRV4Training`: het nieuwste exportbestand (rMSSD, rusthartslag). `dateParser()` kiest
  zelf de volgorde (ook jaar-dag-maand zoals `2026_26_11`); Instellingen › Bronnen toont de laatste
  herkende meting en hoe die datum in het bestand staat.
- intervals.icu: uren, belasting, fitness, vermoeidheid, vorm. De API-sleutel en athlete-ID vult de
  gebruiker zelf in bij Instellingen; die blijven in `localStorage` op het apparaat.

## Zo werkt deze repository

- **Bron:** `bron/dashboard.html` (alles in één bestand: HTML, CSS en JS met een eigen SVG-grafiekmotor).
- **Gebouwd:** `index.html` en `apple-touch-icon.png` in de hoofdmap. **Nooit met de hand aanpassen.**
- **Online zetten:** GitHub Pages serveert de hoofdmap van `main`; na een push staat het binnen ~1 minuut online.

### Een aanpassing doen (altijd deze stappen)

1. Pas `bron/dashboard.html` aan.
2. Bouw: `python3 bron/build_dashboard.py` (vanuit de hoofdmap). Pillow is optioneel; zonder Pillow
   blijft het bestaande icoon staan.
3. Commit **zowel de bron als de gebouwde bestanden** en push naar `main`.
4. Controleer na een minuut dat de live pagina dezelfde `<meta name="dashboard-versie">` heeft als de
   gebouwde `index.html`. Het dashboard ververst zichzelf bij een nieuwe versie.

## Invullen

- `FORM_CFG` heeft per soort de vragen, **in de volgorde van het scherm**. `ScoreForm` bouwt het formulier; er is er één
  per soort. De naam in Supabase is `col`, of anders `label` zonder `?`.
- Types: `scale` (`min`…`max`, `low`/`high`, `default`, `compact: true` zet twee vragen naast elkaar), `slider`
  (`step`; met `time: true` uren van de dag, voorbij middernacht doorgeteld: `min: 21, max: 30` is 21:00–06:00,
  opgeslagen als `23:30`), `calc` (Slaap = opgestaan − naar bed − wakker gelegen; negatief kan niet worden opgeslagen)
  en `text`.
- Dagscore: Happiness, Energie, Privestress, Levenscontentheid, Vrienden, Robin, Ontspannen naar bed, Alcohol, Ziek,
  Drugs, Comment. Vrienden (0 geen contact, 1 berichtje, 2 gebeld of kort gezien, 3 samen iets leuks), Robin en
  Ontspannen hebben bewust geen standaardwaarde. Ochtendscore: Naar bed, Opgestaan, Wakker, Slaap, Gevoel.
- **Een vraag toevoegen, hernoemen of een schaal wijzigen:** pas `FORM_CFG` én `M`, `GROUPS` en de grafieken aan.
- Dagscore vóór 07:00 hoort nog bij gisteren (`dayStartsAt`); Ochtendscore is altijd vandaag. Invullen opent tussen 04:00
  en 12:00 op Ochtend, anders op Dag.
- Eén rij per datum. Bij opslaan kijkt de app eerst in de database of de dag al bestaat en vraagt dan om bevestiging.
- **Opslaan gaat altijd via `rpc/score_opslaan`**, nooit met een gewone upsert: de functie voegt samen, zodat antwoorden
  die niet meer gevraagd worden blijven staan. De vorige versie van een dag komt in `scores_versies`.
- Waarden zijn letterlijke teksten: `7,5`, `23:30`, `""` is niet ingevuld en iets anders dan `"0"`.
- `keepDay()` verwerkt een opgeslagen dag meteen in het dashboard. `SAVED` voorkomt dat een ophaalronde die eerder begon
  hem weer overschrijft.
- `fillBusy()`: is er iets ingevuld maar nog niet opgeslagen, dan geen inlogscherm, geen doorsturen naar Dropbox en niet
  opnieuw laden voor een nieuwe versie. Op Invullen wordt nooit om Dropbox gevraagd.
- Houd het compact: Ochtendscore past tot en met de opslaan-knop op één iPhone 14-scherm (ca. 390×664).
- Op de Mac is Invullen een eigen scherm (`body.filling`); de rest staat onder elkaar op één pagina.
- Een oude CSV (`;`) importeren kan bij Instellingen › Scores. Wat al is opgeslagen wint.

## Opbouw van de code

- `CFG`: Supabase-project, map in Dropbox, Dropbox app key, aantal dagen intervals.icu.
- `M`: register van alle metrieken (naam `col`, bron `src`, schaal `min`/`max`, `good` up/down,
  `zero: true` als 0 een echte waarde is, `zero: 'after-first'` als nullen vóór de eerste ingevulde dag
  "nog niet gevraagd" betekenen, `historic: true` voor een reeks die niet meer wordt gevraagd).
  Een lege waarde is altijd "geen gegevens", ook bij `zero: true`.
- `GROUPS`: de drie doelen waarop het dashboard is ingedeeld. **Beleving** (Happiness,
  Levenscontentheid, Happiness werk, Robin, Vrienden), **Belasting** (privé- en werkstress,
  alcohol, drugs, slaap, wakker, trainingsbelasting/-uren, vermoeidheid, fitness) en **Gevolgen**
  (energie, ochtendgevoel, ontspannen naar bed, HRV, rusthartslag, unclench momenten, wandelingen, unclenched (oud), ziek, vorm). De tabbladen/secties heten
  Invullen, Overzicht, Beleving, Belasting, Gevolgen, Inzicht; `TILE_GROUPS` geeft de tegels per doel, het
  dagdetail en de Verkenner (optgroups) volgen `GROUPS`. Nieuwe metriek? Zet hem in `M`, in `GROUPS`
  en in een grafiek op het juiste tabblad.
- `READY` / `renderReady()`: kaart **Klaar voor zwaar?** bovenaan het Overzicht. Altijd voor vandaag
  (los van de gekozen periode). Alleen de laatste meting telt: ochtendmetingen (HRV, rusthartslag,
  slaap, ochtendgevoel) en intervals.icu alleen van vandaag; dagscores (ziek, alcohol, stress) alleen
  van gisteren, ook als die van vandaag al is ingevuld. Oudere waarden toont de kaart niet.
  Per signaal groen/oranje/rood:
  - HRV, rusthartslag, slaap en ochtendgevoel tegen de eigen band (28 dagen, ± 1 sd; bij
    scores minstens ± 0,5). Buiten de band is oranje, 2 dagen op rij is rood. HRV en rusthartslag ook
    rood bij meer dan 2 sd van het gemiddelde; slaap en ochtendgevoel ook rood bij 4 of lager.
  - Slaap is in uren. Zolang er te weinig dagen zijn voor een eigen band (minder dan 10 metingen in
    28 dagen) geldt voorlopig 8 uur als normaal, dus onder 7,5 uur is oranje.
  - Ochtendgevoel: op dezelfde manier voorlopig 7 als normaal, dus onder 6,5 is oranje.
  - Vermoeidheid (ATL) tegen de eigen band: erboven oranje, meer dan 2 sd boven het gemiddelde rood.
    Geen regel "2 dagen op rij", want ATL verandert traag.
  - Vorm: onder −10 oranje, onder −30 rood.
  - Opbouw fitness: CTL nu min 7 dagen terug; meer dan 8 is oranje, meer dan 12 rood.
  - Ziek > 0 is rood.
  - Alcohol: vanaf 3 oranje, vanaf 6 rood.
  - Stress (totaal van privé en werk, 0–10; op dagen zonder werkscore alleen privé): vanaf 5 oranje,
    vanaf 8 rood.

  Oordeel: elk signaal heeft een gewicht (`w` in `READY`). Oranje telt naar hoe ver het in het oranje zit
  (`orangeDepth()`, 0 tot 1) keer het gewicht, rood telt 2 keer het gewicht. Vanaf 2 punten rood, daaronder
  oranje zodra er een oranje of rood signaal is, anders groen. Gewichten (december 2026, door de gebruiker
  goedgekeurd): slaap en ochtendgevoel 1,5; HRV, rusthartslag, alcohol, stress en opbouw fitness 0,75; vorm
  en vermoeidheid 0,5; ziek 1 (geen oranje, dus altijd rood). De volgorde steunt op literatuur (subjectief
  gevoel en slaap sterker dan rusthartslag/HRV en CTL/ATL-maten); de getallen zelf zijn een inschatting. HRV en
  rusthartslag, en vorm en vermoeidheid, zijn bewust lager omdat ze uit dezelfde meting of bron komen.
  Bij minder dan 3 signalen met gegevens, of zonder ochtendmeting van vandaag: "nog te weinig metingen". Zijn HRV laag en rusthartslag hoog
  op dezelfde dag, dan komt er een extra regel over mogelijk ziek worden. De grenzen zijn een eerste
  keuze en mogen worden bijgesteld.

  Elk signaal heeft een balk (`drawGauge`) met rood, oranje en groen en een punt op de waarde. De zones
  zijn dezelfde grenzen als hierboven. Ziek heeft bewust geen oranje. Bij "2 dagen op rij" kan het
  rode statusbolletje bij een punt in de oranje zone staan.
  Ook het oordeel heeft zo'n balk, met dezelfde punten: hoe meer punten, hoe verder de punt naar links.
- **I-tjes** (`infoBtn()`, `originRows()`, `openInfo()`): bij elk veld (tegel, signaal, grafiek, verband,
  dagdetail, notities) een i-tje dat bron, plek, naam en berekening toont in `dialog#info`. Een nieuwe
  metriek uit de tabel `scores` werkt vanzelf; bij een andere bron of berekening `originRows()` aanvullen. Verandert een
  regel in `READY`, pas dan ook `READY_RULE` aan.
- `buildModel()`: zet de scores en metingen om naar één record per datum.
- `TimeChart` (line/bar/div/strip, week/dag, crosshair, zoom, tabelweergave), `ScatterChart`
  (verbanden met vertraging), `CalendarChart` (heatmap). Tegels, bevindingen (Pearson r), dagboek,
  instellingen en periodeknoppen 7D/30D/90D/6M/1J/Alles.
- Kleuren staan als tokens op `:root`, met een donkere variant.

**Het dashboard rekent waarden niet om**: het toont precies wat er is opgeslagen. Klopt een schaal
niet, pas dan de opgeslagen waarden aan, niet de weergave.

## Namen en schalen

Namen en schalen in `M` moeten overeenkomen met `FORM_CFG` en, voor werk, met DevBoard. Huidige schalen: Happiness/Energie/Levenscontentheid/
Unclenched/Slaap/Gevoel/Robin/Ontspannen 1–10, Privestress en werk-Stress 0–5, Ziek, Drugs en Vrienden 0–3, Alcohol 0–10,
Wakker 0–4 (halve punten). In de werkscores (sinds december 2026 geschreven door de Mac-app DevBoard,
`casperdijkvan-lgtm/DevBoard`, `Sources/DevBoard/Werkscore.swift`) zijn `Unclench momenten` (aantal 0–10)
en `Wandelingen` (aantal 0–5) nieuw; die zijn leeg op oudere dagen. `Unclenched` (1–10) wordt
daar niet meer gevraagd: het dashboard toont de oude waarden als historische reeks "Unclenched (oud)". Slaap in de ochtendscores is in uren en wordt door Ochtendscore berekend
uit `Naar bed` en `Opgestaan` (tijden als `23:30`) min Wakker. Die twee tijden toont
het dashboard (nog) niet. Verandert daar iets, pas dan `M` en de grafieken hier aan.

## Wensen van de gebruiker

- Alles in het **Nederlands**.
- Werkt en ziet er goed uit op iPhone (aanraken: scrubben, tikken voor details) én op de Mac (hover,
  slepen om in te zoomen). Licht en donker.
- De scores staan in Supabase (sinds december 2026, op verzoek van de gebruiker). Verder niets op een server; alleen de
  browser praat met Supabase, Dropbox en intervals.icu.

## Supabase

Project **personal-apps**; URL en publishable key in `CFG` (mogen openbaar zijn, **nooit een secret- of
service_role-key**). Lezen met `readScores()` (per 1000 rijen), schrijven met `storeDay()`. Je ziet alleen je eigen rijen. Het schema staat in de
repository DevBoard: `supabase/scores.sql`. Inloggen met e-mailadres en wachtwoord; de login staat in
`scores.supabase.v1`. Waarden zijn letterlijke
teksten (`7,5`, `23:30`, `""` is niet ingevuld).

## Dropbox

Alleen nog voor HRV4Training.

Dropbox-app **DagScoresDashboard**, app key `jvqh2qs61dyyqnp` (niet geheim; PKCE), toegang: Full
Dropbox, scopes `files.metadata.read` en `files.content.read`. Redirect-URI:
`https://casperdijkvan-lgtm.github.io/dashboard/`.

Bij openen controleert het dashboard eerst de login voor de scores en dan de Dropbox-koppeling (`autoLogin()`). Werkt
er een niet, dan verschijnt een inlogscherm over de hele pagina. Bij Dropbox gaat het in een browsertabblad ook meteen door naar Dropbox (hooguit
één keer per minuut via `dashboard.autologin.v1`, niet offline of na een mislukte inlog). In een app op
het beginscherm is één tik nodig, omdat doorsturen zonder tik daar stil kan mislukken. Geen scherm als
je zelf ontkoppelde, "Later" koos of in Instellingen zit.

## Testen

Geen testsuite. `window.__dash` biedt testhaakjes (`setRaw`, `data()`, `M`, `parseDelimited`). Test met
een nagebootste server (`/auth/v1/token`, `/rest/v1/scores`, `/rest/v1/rpc/score_opslaan`) of `window.fetch`, nooit
met het echte account, en nep-inlog in `scores.supabase.v1` en `dashboard.dropbox.v1`. Zet
testbestanden nooit in de repository.

## Veiligheid

Deze repository is openbaar. Zet er nooit scores, geheime sleutels of wachtwoorden in, vooral niet de intervals.icu-sleutel.
