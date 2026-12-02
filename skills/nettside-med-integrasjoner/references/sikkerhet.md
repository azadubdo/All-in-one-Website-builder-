# Sikkerhet

Skriv et sikkerhetsdesign (`docs/sikkerhet.md`) før backend bygges, og la eieren godkjenne det. Bruk lista under
som mal, stryk det som ikke gjelder, og legg til det som er spesielt for siden. Kjør den samme lista som
gjennomgang før lansering og etter større endringer, og rapporter funn som Kritisk / Høy / Middels / Lav med et
konkret forslag.

## Innhold
1. Hemmeligheter og kontoer
2. Nettleser og HTTP
3. Inndata og utdata
4. Innlogging og økter
5. Misbruk og roboter
6. Database
7. Kode, avhengigheter og CI
8. Logging og overvåking
9. Tester før lansering
10. Beredskap

## 1. Hemmeligheter og kontoer
- Hemmeligheter ligger bare i plattformens hemmelighetslager, adskilt per miljø. Aldri i `.env` som sjekkes
  inn, i Notion, e-post eller chat. Før et register uten verdier: navn, hva den brukes til, hvor den ligger,
  hvordan den byttes.
- Hver integrasjon får sin egen nøkkel med **minste tilgang** (f.eks. CRM-nøkkel låst til én base og bare
  skrivetilgang), eid av en tjenestebruker i firmaet, ikke en privatperson.
- Alle kontoer (domene, DNS, database, CRM, betaling, kode) er personlige med tofaktor (app eller passkey,
  ikke SMS), og har 2–3 navngitte eiere. Gjenopprettingskoder i passordhvelv. Gå gjennom tilgangene før
  lansering, og fjern tilgang samme dag noen slutter.
- **Domenet:** tofaktor og overføringslås hos registraren, automatisk fornyelse, DNSSEC, SPF med `-all`, DKIM og
  DMARC `p=reject`. Rydd bort gamle DNS-poster og gamle webhotell.
- Sjekk at nøkler havner på **riktig prosjekt** når flere like prosjekter ligger i samme konto. List navnene
  etterpå og bekreft.

## 2. Nettleser og HTTP
- **CSP uten `'unsafe-inline'`:** `default-src 'none'; script-src 'self' <robotsjekk>; style-src 'self';
  img-src 'self'; font-src 'self'; connect-src 'self'; frame-src <det som trengs>; form-action 'self';
  base-uri 'none'; object-src 'none'; frame-ancestors 'none'`. Start som Report-Only (med `report-uri`) i to
  uker, og håndhev når rapportene bare er støy fra nettleserutvidelser og in-app-nettlesere.
- HSTS (1 år), `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`,
  `Cross-Origin-Opener-Policy: same-origin`.
- **CSRF:** endrende kall er POST + JSON + nøyaktig `Origin`. Innloggede handlinger har i tillegg et
  CSRF-token = HMAC(økt-id) som gjelder hele økten.
- Ingen CORS-hoder. Plattformens standarddomener (forhåndsvisning, `*.workers.dev`) er stengt, så siden bare
  nås via domenet og brannmuren.
- Nettleseren laster bare egne filer pluss det som er helt nødvendig (robotsjekk, en innebygd spiller).
  Tredjepartsinnhold som sender IP (kart, video, musikk) lastes først etter et trykk.

## 3. Inndata og utdata
- Valider alt på serveren: lengder, tegnsett (avvis kontroll- og nullbreddetegn, normaliser Unicode), formater.
  Lenker parses med en URL-parser og sjekkes mot nøyaktig vert og sti. Lagre bare id-en, bygg lenken selv.
- Utdata alltid som tekst (`textContent` eller en escapende mal), også i admin og i e-postmaler.
- Serverkall til andres tjenester (forhåndsvisning, bilder): fast vertsliste, ingen videresendinger, kort
  tidsavbrudd, størrelses- og typegrense.

## 4. Innlogging og økter
- OIDC (Vipps, Google, BankID): authorization code med PKCE (S256), `state` og `nonce` (32 byte), lagret på
  serveren i 10 minutter og brukt én gang. Godta bare `id_token` med riktig algoritme fra utstederens nøkler,
  riktig `iss` (aldri testmiljø i produksjon), `aud`, utløp og nonce. Kast access token hvis det ikke trengs.
- Be bare om de opplysningene du trenger (`openid` gir en anonym id).
- Økt-cookie: tilfeldig id (≥ 128 bit) som slås opp på serveren, lagret hashet. `__Host-`-prefiks, `Secure`,
  `HttpOnly`, `SameSite=Lax` (admin: `Strict`). Ny id ved innlogging. Tidsavbrudd ved inaktivitet og maks
  levetid. Utlogging er POST og sletter økten på serveren.
- In-app-nettlesere (Instagram, Snapchat, TikTok) kan returnere i en annen nettleser: test det, og godta en
  ubrukt, fersk `state` selv om login-cookien mangler.

## 5. Misbruk og roboter
- Fartsgrenser per IP (IPv6 på /64) og per bruker, i en delt atomisk teller. Svar 429 med `Retry-After`.
  IP-grenser er bare flomvern med høye tak (skoler og mobilnett deler adresse); bruker-id er hovednøkkelen.
- Robotsjekk (Turnstile) foran skjema og innlogging, og sjekk vertsnavn og handling i svaret. Honeypot-felt.
- Klientens IP hentes bare fra plattformens betrodde hode (`CF-Connecting-IP`).
- Juks vurderes av et menneske: logg mønstre (mange brukere fra samme adresse, topper, jevne mellomrom), vis dem
  i admin, og la eieren stryke med begrunnelse. Ingen automatisk stryking.

## 6. Database
Se `references/arkitektur.md` del 2. Kjør plattformens sikkerhetsrådgiver etter hver migrasjon, og test at de
offentlige rollene ikke har noen rettigheter.

## 7. Kode, avhengigheter og CI
- Få kjøretidsavhengigheter, eksakte versjoner, minst 14 dager gamle (ferske pakker er der forsyningskjede-
  angrep oppdages). Lockfil, `npm ci --ignore-scripts`, `npm audit` i CI (høy/kritisk stopper).
- Hemmelighetsskanning (gitleaks) lokalt og i CI. Falske nøkler i tester må ha lav entropi.
- Actions låst til full commit-SHA. Ingen hemmeligheter til pull requests fra forks. Kortlevde utrullingsnøkler
  låst til kontoen og domenet. Utrulling krever godkjenning (Required reviewers).
- Utrullingsjobben stopper selv ved feil oppsett: plassholdere igjen, testnøkler i produksjon, juridiske sider
  ikke ferdige, databasecache på.

## 8. Logging og overvåking
- Logger har bare faste felt (`{route, name}`), aldri cookies, tokens, skjemafelt, e-post eller hele IP-adresser.
  Feil fra eksterne tjenester logges som «tjeneste + statuskode». Slå ikke på logging som lagrer IP og nettleser
  for hvert kall.
- IP og nettleserinfo lagres bare i en egen jukstabell, og slettes etter 30 dager.

## 9. Tester før lansering
- **Kappløp:** 20 samtidige kall gir nøyaktig det regelen tillater.
- **Tid:** falsk klokke rundt åpning og stenging.
- **Innlogging:** gjenbrukt `state`, feil nonce, feil mottaker, utløpt token, testmiljø-token i produksjon,
  `alg=none`.
- **CSRF** fra fremmed opphav gir 403.
- **XSS:** en liste med angrepsstrenger i alle felt, sjekket på siden, i admin, i e-post og i eksport.
- **Fartsgrenser** gir 429.
- **Direkte kall** utenom brannmuren feiler.
- **Mobil:** hele flyten fra Instagram, Snapchat og TikTok, og i privat modus på iOS og Android.
- **Last:** forventet topp i 10 minutter med falske eksterne tjenester, uten tapte eller doble rader.

## 10. Beredskap
- Nødbrytere testet. En énsides plan per hemmelighet: hvordan den byttes, og hva som slutter å virke.
- Ved mistanke om lekkasje: stopp, bytt nøkkel, finn omfanget, og vurder melding til Datatilsynet innen 72
  timer.
- Daglig backup hos databaseleverandøren, og en gjenopprettingstest før lansering.
- Endringsfrys i de viktigste dagene, unntatt sikkerhetsrettelser.
