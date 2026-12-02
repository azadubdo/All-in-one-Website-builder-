# Design

Bygg en klikkbar prototype (bare frontend, falske data) og få den godkjent før backend. Det er mye billigere å
endre en skisse enn en ferdig side, og eieren ser raskt hva de faktisk vil ha.

Bruk designskillene når de finnes: `ui-ux-pro-max` (stil, farger, typografi, UX-regler), `design` og
`design-system` (helhet og komponenter), `ui-styling`, `brand` (når eieren har en merkevare), `banner-design`
(delingsbilder), `dataviz` (diagrammer i admin) og `humanizer` (tekst). Reglene under gjelder uansett.

## Start med eierens eget
- Bruk eierens egne bilder, logo, farger og ord. Overskrifter og hovedtekst som eieren har skrevet, brukes ord
  for ord. Spør før du endrer dem.
- Finn én tydelig retning (f.eks. «svart/hvit, ren, store bilder») og hold den. Vis eieren to–tre retninger
  tidlig hvis de ikke har en.

## Ingen AI-preg
Sider laget av AI kjennes igjen på de samme tingene. Unngå dem:
- lilla/blå fargeoverganger, glødende skygger og glasskort uten grunn,
- emoji som ikoner, og ikoner foran hver overskrift,
- tre like kort på rad med ikon, tittel og to linjer tekst,
- store ord uten innhold («Revolusjoner hverdagen din»), og tekst som forklarer det åpenbare,
- samme inntoningsanimasjon på alt,
- pynt som ikke hjelper brukeren å gjøre noe.

Velg heller: én skrifttype i få vekter, mye luft, ekte bilder, få farger med god kontrast, og tekst som sier
konkret hva man kan gjøre her.

## Mobil først
De fleste kommer fra en lenke i Snapchat, Instagram eller TikTok, i en innebygd nettleser.
- Design for 360–400 px bredde først. Siden skal aldri kunne dras sidelengs (`flex-wrap`, `overflow-x: clip`
  som sikkerhetsnett).
- Første skjerm viser hva siden er og én hovedhandling. Ikke samme knapp to ganger.
- Trykkflater minst 44 px. Knapper endrer ikke størrelse når teksten byttes.
- Hover-effekter bare for mus (`@media (hover: hover)`). Det som bare vises ved hover, må ha et fast tegn på mobil.
- Skjemaet kommer rett under overskriften, ikke en hel skjerm lenger ned.
- Lenkeforhåndsvisning: `<title>`, beskrivelse, `og:image` (1200×630), favicon. Det er det første folk ser.

## Tilstander og flyt
- Hver liste og knapp har lastetilstand (plassholderkort), feiltilstand med «Prøv igjen» og tom tilstand.
- Skjemadata beholdes til innsendingen er bekreftet. Kvitteringen får fokus og sier hva som skjer videre.
- Knapper og tekster følger fasene (før åpning, åpen, stengt), styrt av serverens klokke.
- Lister som oppdateres live, sorterer seg ikke om mens brukeren trykker.
- Slett det som ikke kan brukes ennå (grå knapper for noe som åpner senere), og vis heller når det åpner.

## Tilgjengelighet
- Kontrast: tekst minst 4,5:1, kanter på felt og brytere minst 3:1.
- Feilmeldinger er koblet til feltet (`aria-describedby`), og ett skjult statusfelt leser opp endringer.
- Overskrifter i riktig rekkefølge, dialoger med fokus på hovedknappen, alt kan brukes med tastatur.
- Respekter `prefers-reduced-motion`. Bevegelse er rolig (ca. 8 px, 300 ms) og bare på seksjoner, ikke på hver rad.

## Teknisk
- Ingen inline script eller stil, ingen `style=""` og ingen `on*=`. Bruk klasser. Det er det som gjør en streng
  CSP mulig.
- Selvhost fonter og bilder. Sett bredde og høyde på bilder så siden ikke hopper.
- Partnerlogoer i én jevn stil (ensfarget), optisk justert størrelse, og arrangøren skilt fra partnerne.

## Tekst
- Kort, konkret og i eierens tone. Ett ord for én ting hele veien.
- Samtykketekster sier nøyaktig hva som skjer med opplysningene.
- Juridiske sider i vanlig språk med luft mellom avsnitt og lister.

## Gjennomgang før godkjenning
Ta skjermbilder på mobil og PC, og gå gjennom som en kritisk designer: hva må fikses, hva bør endres, hva kan
fjernes. Test en hel innsending på mobil. Få så eierens ja før backend bygges.

## Søkemotorer
- `rel="canonical"` og `og:url` på hver side, `sitemap.xml` og `robots.txt` (hold `/api/` og `/auth/` utenfor).
- Navnet først i tittelen. Strukturerte data som mikrodata i HTML (ikke JSON-LD i en innebygd `<script>`, som
  bryter CSP-regelen).
- Legg domenet inn i Google Search Console, send inn sidekartet og be om indeksering.
