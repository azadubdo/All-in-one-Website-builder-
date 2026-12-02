# Personvern og juss (GDPR og markedsføringsloven)

Du er ikke advokat, og eieren skal vite det. Si tydelig fra når noe bør leses av en jurist (regler for
konkurranser, personvernerklæringen, avtaler om deling). Men de fleste feilene små nettsider gjør, kan du hindre
med reglene under. Reglene er skrevet for Norge/EØS.

## Del 1: Avklar før du bygger

Still disse spørsmålene i fase 1, og skriv svarene i spesifikasjonen:

1. **Hvilke opplysninger samles, og hva skal hver av dem brukes til?** Opplysninger uten formål samles ikke.
2. **Hvem er brukerne, og hvor gamle er de?** Er mange under 18, gjelder ekstra varsomhet, særlig for
   markedsføring. Under 13 år trengs foresattes samtykke for nettjenester.
3. **Hvem er behandlingsansvarlig** (juridisk navn, org.nr., adresse, e-post)?
4. **Deles noe med andre** (samarbeidspartnere, sponsorer)? Det krever eget samtykke eller avtale.
5. **Hvor lenge trengs opplysningene?** Sett en konkret slettefrist for hver type.
6. **Hvilke leverandører behandler data, og i hvilket land?**

## Del 2: Grunnregler

- **Dataminimering:** samle bare det som trengs for formålet. Det du ikke har, kan ikke lekke, og du slipper
  innsynskrav, sletting og avviksmeldinger for det. Eksempel: en avstemning trenger bare å vite at det er én
  person, ikke hvem. Be om anonym id fra innloggingstjenesten og lagre den som en enveis hash.
- **Frivillig samtykke:** samtykke kan ikke være prisen for å bruke tjenesten. «Alle som stemmer blir lagt i
  kundelisten» er ikke et gyldig samtykke.
- **Markedsføring på e-post og SMS krever forhåndssamtykke** (markedsføringsloven § 15):
  - Ja/Nei er aldri forhåndsvalgt. Ingen avkrysning som står på fra før.
  - Teksten sier nøyaktig hvem som sender, hva de sender, og hvem opplysningene deles med.
  - «Ja» bekreftes via e-post (dobbel bekreftelse), fordi hvem som helst kan skrive inn en annens adresse.
    Før bekreftelsen sendes ingenting og deles ingenting.
  - Lagre svaret, tidspunktet, bekreftelsen og nøyaktig tekstversjon. Du må kunne bevise samtykket.
  - Det skal være like lett å trekke samtykket som å gi det, og da slettes eller sperres opplysningene.
- **Vil eieren ha leads fra en innlogging eller konkurranse?** Bygg det som et eget, frivillig steg etter
  hovedhandlingen, med egen tekst og egen bekreftelse, og bare for dem som er gamle nok. Aldri som en skjult
  følge av å logge inn.
- **Deling med partnere** skjer som en logget eksport av bekreftede samtykker, aldri ved at partneren får
  tilgang til systemet eller nøklene.
- **Informasjonskapsler og sporing:** nødvendige kapsler (økt, robotsjekk) krever ikke samtykke. Analyse og
  annonsesporing gjør det. Den enkleste løsningen er å la være: ingen sporing, ingen banner. Trengs statistikk,
  velg et verktøy uten kapsler og uten persondata.
- **Tredjepartsinnhold** (innebygd musikk, video, kart, fonter) sender besøkendes IP til leverandøren. Selvhost
  fonter og bilder, og last innebygde spillere først når brukeren trykker.

## Del 3: Personvernerklæringen

Skriv den etter at siden er bygget, og sjekk hver påstand mot koden. En erklæring som lover noe annet enn det
siden gjør, er verre enn ingen. Den skal ha:

- hvem som er behandlingsansvarlig, og hvordan de nås,
- hvilke opplysninger som samles, per formål, med behandlingsgrunnlag (samtykke, avtale, berettiget interesse),
- hvem som mottar dem: leverandører (hosting, database, CRM, e-post, innlogging) og partnere, med land og
  overføringsgrunnlag for dem utenfor EØS (EU–US Data Privacy Framework eller standardkontrakter),
- lagringstid per type, og at sletting skjer automatisk,
- rettighetene: innsyn, retting, sletting, trekke samtykke, klage til Datatilsynet,
- informasjonskapsler og innebygd innhold,
- aldersgrenser (f.eks. at Vipps-innlogging krever at brukeren er minst 15 år).

Skriv den i vanlig språk, med luft mellom avsnittene. Unge brukere skal kunne forstå den.

## Del 4: Sjekkliste før lansering

- [ ] Databehandleravtale med hver leverandør som behandler persondata (finnes oftest i kontoinnstillingene).
- [ ] Avtale med partnere som mottar data.
- [ ] Alle `[plassholdere]` i regler og erklæring er fylt ut. Utrullingen bør stoppe hvis noen står igjen.
- [ ] Slettejobben virker, også i CRM-et, og er testet.
- [ ] Samtykke kan trekkes, og det er testet.
- [ ] Logger, feilmeldinger og driftsrapporter inneholder ikke persondata.
- [ ] Rapporter og varsler bruker antall og avkortede adresser, aldri navn, e-post eller id-er.
- [ ] Konkurranse med premie: reglene sier hvem som kan delta, frister, hvordan vinneren kåres, og premien.
      Få en jurist til å lese dem.
- [ ] En plan for avvik: hvem varsles, og vurdering av melding til Datatilsynet innen 72 timer.
