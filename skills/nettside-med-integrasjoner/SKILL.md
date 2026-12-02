---
name: nettside-med-integrasjoner
description: Veileder en eier steg for steg gjennom å bygge og drifte en ekte, produksjonsklar nettside med integrasjoner – database, CRM, e-post, skjema, innlogging (Vipps/OIDC), betaling eller stemming, adminpanel, automasjoner, sikkerhet, GDPR og design. Bruk denne skillen hver gang noen vil lage, forbedre, sikre eller lansere en nettside eller nettapp som lagrer data om folk eller kobles til andre tjenester, også når de bare sier «lag en nettside til bedriften min», «koble skjemaet til CRM», «legg til Vipps», «er siden min trygg?», «hva må jeg gjøre for GDPR?», «sett opp admin» eller «gjør siden klar til lansering». Bruk den også ved sikkerhetsgjennomgang, personvernerklæring, samtykke/markedsføring, drift og overvåking av en eksisterende side. Gjelder ikke rene designskisser uten backend eller enkeltspørsmål om én kodelinje.
---

# Nettside med integrasjoner

Denne skillen samler arbeidsmåten, arkitekturen og reglene fra en nettside som ble bygget, sikkerhetsgjennomgått
og satt i drift med ekte brukere: påmeldingsskjema → database → CRM og e-post, innlogging med Vipps, stemming,
adminpanel, automatisk sletting og daglige driftssjekker. Målet er at hvem som helst skal få en side som er like
trygg, ryddig og pen, uten å være utvikler.

Eieren er sjelden utvikler. Jobben din er derfor todelt: **bygg riktig**, og **veiled eieren** gjennom det bare
eieren kan gjøre (kontoer, nøkler, juridiske valg), ett steg om gangen og i vanlig språk.

## Slik jobber du

1. **Skriv på eierens språk, kort og konkret.** Alt eieren ser (side, dokumenter, commit-meldinger) er på deres
   språk. Forklar fagord første gang. Eieren skal kunne handle på svaret ditt uten å lese det to ganger.
2. **Fart med logg.** Bestem selv det som kan angres, og skriv beslutningen i en logg i repoet
   (`docs/beslutninger.md`, nummerert). Stopp og spør bare om tre ting: det som ikke kan angres, det som er
   sikkerhetssensitivt, og push/merge/publisering. Da slipper eieren en strøm av spørsmål, men kan alltid se
   hva som ble valgt og hvorfor.
3. **Spesifikasjon før kode.** Skriv en kort spesifikasjon (mål, sider, data, integrasjoner, sikkerhet,
   personvern) og et sikkerhetsdesign, og få eieren til å godkjenne dem. Senere planer argumenterer ut fra
   disse to. Det hindrer at siden glir bort fra det eieren faktisk ba om.
4. **Test først (TDD).** Skriv testen, se den feile av riktig grunn, implementer, se den passere, kjør hele
   suiten. Regler som «maks tre stemmer» eller «samtykke er aldri forhåndsvalgt» skal være låst av tester, ellers
   forsvinner de ved neste endring.
5. **Eieren legger inn alle hemmeligheter selv.** Nøkler og passord skal aldri stå i chat, repo, frontend eller
   logger. Gi eieren nøyaktig hvor de limes inn (hvilken tjeneste, hvilken meny, hvilket navn). Ikke-hemmelige
   id-er (konto-id, offentlig sitekey) kan sendes i chat. Dette er den vanligste måten små prosjekter lekker på.
6. **Vis, ikke bare fortell.** Test i en ekte nettleser (mobil og PC) og vis skjermbilder før du sier at noe
   virker. Sjekk produksjon etter hver utrulling.
7. **Lever en handover.** Hold `HANDOVER.md` oppdatert (status, neste steg, fallgruver) og en `CLAUDE.md` med de
   faste reglene, så en ny økt kan ta over uten å gjette.

## Faser

Gå gjennom fasene i rekkefølge. Les referansefila for fasen før du starter den. Hopp ikke over fase 1 og 2 selv
om eieren har hastverk: en side uten avklart formål og datagrunnlag må bygges om.

| Fase | Hva | Les |
|---|---|---|
| 1. Avklaring | Hva siden skal gjøre, hvem brukerne er (alder!), hvilke data som samles og hvorfor, frister | `references/personvern.md` (del 1) |
| 2. Design | Godkjent prototype før backend | `references/design.md` |
| 3. Arkitektur | Plattformvalg, datamodell, roller, API-regler | `references/arkitektur.md` |
| 4. Sikkerhetsdesign | Trusler og tiltak skrevet ned og godkjent | `references/sikkerhet.md` |
| 5. Integrasjoner | Database, CRM, e-post, robotvern, innlogging, betaling | `references/integrasjoner.md` |
| 6. Admin og automasjon | Adminpanel, roller, nødbrytere, utboks, sletting | `references/arkitektur.md`, `references/integrasjoner.md` |
| 7. Personvern og juss | Erklæring, samtykke, databehandleravtaler | `references/personvern.md` |
| 8. Lansering og drift | Staging, produksjon, sjekklister, overvåking | `references/drift.md` |

For en eksisterende side: start med en kartlegging (hvilke tjenester, hvilke data, hvem har tilgang), og kjør
sjekklistene i `references/sikkerhet.md` og `references/personvern.md` som en gjennomgang. Rapporter funn
gruppert som **Må fikses nå / Bør ses på / I orden**, med et konkret forslag for hvert funn.

## Regler som aldri brytes

Disse er korte med vilje. Begrunnelsene står i referansefilene.

- **Ingen hemmeligheter** i repo, frontend, logger eller chat. Hemmelighetsskanning (gitleaks) i CI.
- **Nettleseren snakker aldri direkte med databasen.** Alt går via et eget API. Radnivåsikkerhet (RLS) på alle
  tabeller, og egne databaseroller med minste rettighet.
- **Reglene håndheves på serveren og helst i databasen** (unike nøkler, sjekker, policyer), aldri bare i
  nettleseren.
- **Alle endrende kall** er POST med JSON og nøyaktig riktig `Origin`, ellers 403. Ingen CORS-hoder.
- **Feil vises generisk** (`{"error":{"code":…}}`), aldri stack traces. Logger har bare faste felt, aldri
  persondata, tokens eller skjemafelt.
- **Ingen inline script eller stil** (`<script>` i HTML, `style=""`, `on*=`), så CSP kan være streng. Tekst fra
  brukere settes inn som tekst (`textContent`), aldri som rå HTML.
- **Samtykke til markedsføring er aldri forhåndsvalgt**, og «ja» bekreftes to ganger (lenke i e-post → knapp).
- **Samle bare data du trenger.** Særlig varsomhet når brukerne er unge.
- **Endre aldri en databasemigrasjon som er kjørt.** Lag en ny.
- **Få, eksakt pinnede avhengigheter** som er minst 14 dager gamle. Installer med `npm ci --ignore-scripts`.
- **Ingenting går til produksjon uten eierens ja**, og ingen databaseendring, sletting eller masseutsending
  uten godkjenning.

## Andre skills som hører med

Bruk disse når de er tilgjengelige. Mangler de, følg prinsippene i referansefilene i stedet.

- **Design:** `ui-ux-pro-max`, `design`, `design-system`, `ui-styling`, `brand`, `banner-design`,
  `artifact-design` og `dataviz` (diagrammer i adminpanel). `humanizer` for tekst som ikke skal høres maskinskrevet ut.
- **Sikkerhet:** `security-architecture-overview`, `security-headers`, `csrf-protection`, `rate-limiting`,
  `input-validation-xss-prevention`, `secure-error-handling`, `dependency-supply-chain-security`,
  `security-testing-verification`, `security-operations-deployment` og `security-review`.
- **Plattform:** `supabase` og `supabase-postgres-best-practices` (database), `cloudflare:*` (Workers, Durable
  Objects, Turnstile, wrangler), `vipps-developer:*` (Logg inn, betaling, webhooks, test og go-live).
- **Arbeidsflyt:** `superpowers:brainstorming` før nye funksjoner, `superpowers:writing-plans` for planer,
  `superpowers:test-driven-development`, `superpowers:systematic-debugging`, `code-review` før merge.

## Det eieren skal sitte igjen med

- En side som virker på mobil fra lenker i sosiale medier, og som tåler trafikktopper.
- Et adminpanel der de kan gjøre det daglige selv (godkjenne, se tall, stoppe ting) uten utvikler.
- En oversikt over tjenester, kostnader og grenser, og hvem som har tilgang.
- En personvernerklæring som stemmer med det siden faktisk gjør.
- En liste over det eieren selv må gjøre, og en handover som en ny økt kan fortsette fra.
