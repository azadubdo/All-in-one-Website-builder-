# Arkitektur

## Innhold
1. Anbefalt oppsett
2. Datamodell og databaseroller
3. API-regler
4. Mønstre som gjør siden robust
5. Adminpanel
6. Repo-oppsett og testing

## 1. Anbefalt oppsett

Dette oppsettet er billig, raskt og har lite som kan gå galt. Bytt gjerne enkeltdeler, men behold prinsippene:
samme opphav for side og API, én database som fasit, og alle integrasjoner bak serveren.

```
Nettleser ──► dittdomene.no (én Worker: statiske filer + /api/* + /auth/*)
                 │  tilkoblingspool (api_rolle) ──► Postgres i EU
                 │  delt teller (fartsgrenser)        fillager i EU (bilder)
                 └─ tidsstyrt jobb hvert minutt: utboks ──► CRM og e-post; daglig sletting

Admin ──► admin.dittdomene.no (bak en tilgangsport med firmaets Google/Microsoft-innlogging)
             └─ egen admin-Worker ── tilkoblingspool (admin_rolle) ──► samme database
```

| Del | Anbefalt | Hvorfor |
|---|---|---|
| Side + API | Cloudflare Workers med statiske filer | Side og API på samme opphav gir enkel CSRF/CSP og ingen CORS |
| Database | Postgres i EU (f.eks. Supabase) via Hyperdrive, **caching av** | Reglene kan ligge i databasen; EU-lagring forenkler personvernet. Med cache på ser nødbrytere og utboks gamle data |
| Fillager | R2 i EU-jurisdiksjon | Bilder serveres fra eget domene, ingen tredjepart får besøkendes IP |
| Fartsgrenser | Durable Object (atomisk teller) | Tellere i minne eller KV kan omgås ved samtidige kall |
| Robotvern | Turnstile + WAF | Gratis, uten sporing |
| Admin-innlogging | Cloudflare Access foran eget subdomene | Ingen egen passordhåndtering; 2FA håndheves i Google/Microsoft |
| CRM | Airtable/HubSpot e.l., bare via serveren | Databasen er fasit; CRM er en kopi for oppfølging |
| E-post | Transaksjonstjeneste i EU (f.eks. Brevo) | Egen avsender, SPF/DKIM/DMARC |
| Kode | Privat GitHub-repo + Actions | Tester, hemmelighetsskanning og manuell utrulling med godkjenning |

Frontend: vanlig HTML, CSS og JavaScript i filer er nok for de fleste sider. Rammeverk er ikke nødvendig, og
færre avhengigheter betyr mindre angrepsflate og raskere side på mobil. Fonter selvhostes (Google Fonts sender
besøkendes IP til Google).

## 2. Datamodell og databaseroller

- **RLS på alle tabeller**, uten policyer for de offentlige rollene (`anon`/`authenticated`). Nettleseren skal
  ikke kunne nå databasen selv om en nøkkel lekker.
- **Egne roller:** `api_rolle` (bare INSERT/SELECT der det trengs, aldri UPDATE/DELETE på det som ikke skal
  endres, aldri DDL), `admin_rolle` (godkjenning; farlige handlinger bare via egne funksjoner), og en
  migrasjonsrolle som bare brukes fra CI. Ta rettigheter fra innebygde tjenesteroller du ikke bruker.
- **Regler i databasen:** unike nøkler og CHECK-er for det som aldri skal kunne skje to ganger. Eksempel:
  «maks 3 stemmer, én per kandidat» = kolonnen `slot` (1–3) med UNIQUE(velger, slot) og UNIQUE(velger, kandidat).
  Da holder regelen også ved 20 samtidige kall.
- **Tid fra databasen** (`now()` i samme transaksjon) for åpent/stengt, aldri klientens klokke.
- **Tilfeldige UUID-er** som id, så ingen kan gjette seg til andres rader. Ukjent, ventende og fjernet gir samme 404.
- **Myk sletting der det trengs sporbarhet** (stryk med tidspunkt, begrunnelse og hvem), og en **audit-logg som
  bare kan legges til i**.
- **Pseudonymiser** eksterne id-er: lagre `HMAC(id, hemmelig pepper)`, aldri rå id. Pepperen ligger bare i
  hemmelighetslageret og i passordhvelvet, aldri i databasen eller backup.
- **Migrasjoner:** nummererte filer, kjøres bare fra CI, med sjekksum. Endre aldri en som er kjørt. Sett fast
  `search_path` på funksjoner.

## 3. API-regler

- Alle endrende kall: POST, `Content-Type: application/json`, nøyaktig `Origin` (og `Sec-Fetch-Site:
  same-origin`), ellers 403. Ingen CORS-hoder.
- Rekkefølge i et innsendingsendepunkt: Origin → idempotensnøkkel → fartsgrense → honeypot → replay → åpent/stengt
  → robotsjekk → validering → lagring. Billige avvisninger først, så dyre tjenester ikke kan misbrukes.
- Feilformat alltid `{"error":{"code","fields"?,"retryAfter"?}}`. Aldri stack traces eller interne meldinger.
- Kroppsstørrelse begrenses før lesing. Ukjente stier og metoder gir 404.
- `Cache-Control: no-store` på alt som er personlig eller endrende. Bare åpne lister mellomlagres (5–10 s),
  aldri med `Set-Cookie`.
- Konfigurasjonen sjekkes ved oppstart: mangler en hemmelighet, er den for kort eller er den en kjent testnøkkel
  i produksjon, skal bare den berørte funksjonen slås av (eller API-et nekte å starte), aldri kjøre halvveis.

## 4. Mønstre som gjør siden robust

- **Utboks (outbox):** lagringen og «jobber som skal sendes» skrives i samme transaksjon. En tidsstyrt jobb
  sender dem til CRM og e-post med nye forsøk og økende ventetid. Utboksen inneholder bare id-er, aldri
  persondata. Da mister du ingen påmelding selv om CRM-et er nede, og brukeren slipper å vente.
- **Idempotens:** skjemaet lager en nøkkel som beholdes til innsendingen er bekreftet. Dobbeltklikk og «Prøv
  igjen» gir aldri to rader. Det samme for e-post: merk «sender nå» før kallet, og send aldri på nytt når
  utfallet er ukjent (logg det i stedet).
- **Nødbrytere:** admin kan stenge påmelding, stemming eller salg med én knapp, uten utrulling. Alt logges.
- **Dobbel bekreftelse:** lenken i e-posten endrer ingenting, den åpner en side der mottakeren trykker en knapp
  (POST). Ellers kan e-postfiltre som forhåndsåpner lenker «bekrefte» for brukeren.
- **Signerte lenker** har formål og versjon i seg (`confirm.v1.<id>.<utløp>.<signatur>`), så en lenke for ett
  formål aldri kan brukes til et annet.
- **Mellomlagring av lister:** svaret er likt for alle og lagres i 10 sekunder, så tusen besøkende blir ett
  databasekall.
- **Automatisk sletting:** en daglig jobb sletter etter lagringstiden som står i personvernerklæringen, også i
  CRM-et.
- **Nedlasting av eksterne bilder på serveren** ved godkjenning (type og størrelse sjekkes), så siden aldri
  viser innhold fra andres servere direkte.

## 5. Adminpanel

- Eget subdomene, ikke lenket fra siden, bak en tilgangsport som bare slipper inn firmaets e-postdomene.
  Serveren verifiserer likevel portens signerte token (signatur, mottaker, utløp) på hvert kall og slår opp
  e-posten i en `admins`-tabell.
- **Roller:** moderator (det daglige) og eier (sletting, nødbrytere, eksport, stryking). Én felles
  tilgangssjekk for alle admin-ruter. Felt som kan endres står på en tillatt-liste.
- **Farlige handlinger** krever fersk innlogging (≤ 10 min) og skriftlig begrunnelse. Store inngrep (f.eks.
  stryke mer enn 50 stemmer) krever at en annen eier godkjenner.
- **Dashbord:** varsler øverst (det som krever handling), nøkkeltall, status for hver integrasjon, enkle
  diagrammer og en topp-liste. Eieren skal slippe å spørre en utvikler om «hvordan går det».
- Eksport til regneark: celler som starter med `=`, `+`, `-`, `@` får apostrof foran (formelinjeksjon).

## 6. Repo-oppsett og testing

```
web/      statiske sider (offentlig)         api/     Worker-kode, konfig
admin/    adminpanelets filer                db/      migrasjoner og databasetester
e2e/      nettlesertester                    docs/    spesifikasjon, sikkerhet, drift, beslutninger
```

- **Enhetstester** for regler, validering og innloggingssjekker. **Databasetester** mot en ekte Postgres-motor
  (f.eks. PGlite) for RLS, roller og kappløp. **Ende-til-ende** i nettleser på mobil og PC, med falske utgaver
  av eksterne tjenester (robotsjekk, innlogging).
- Tester som låser reglene: «ingen `}::jsonb`», «ingen inline script», «samtykke aldri forhåndsvalgt»,
  «konfig med testnøkkel stopper i produksjon».
- Kjente feller: databasedriveren kan kode JSON dobbelt (`${JSON.stringify(x)}::text::jsonb`); testmotoren
  oppfører seg ikke alltid som produksjonsdriveren, så test driveravhengig kode gjennom en ekte tilkobling;
  flere `Set-Cookie` må sendes som egne linjer.
