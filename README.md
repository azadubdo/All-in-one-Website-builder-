# Nettside med integrasjoner

En skill for Claude og andre AI-agenter som veileder deg steg for steg gjennom å bygge og drifte en ekte,
produksjonsklar nettside med integrasjoner: database, CRM, e-post, skjema, innlogging (Vipps/OIDC), betaling,
adminpanel, automasjoner, sikkerhet, GDPR og design.

Skillen er skrevet for eiere som ikke er utviklere. Agenten bygger siden riktig, og veileder deg gjennom det
bare du kan gjøre selv (kontoer, nøkler, juridiske valg), ett steg om gangen og i vanlig språk.

## Innhold

| Fil | Hva den dekker |
|---|---|
| [`SKILL.md`](skills/nettside-med-integrasjoner/SKILL.md) | Arbeidsmåten, de åtte fasene og reglene som aldri brytes |
| [`references/arkitektur.md`](skills/nettside-med-integrasjoner/references/arkitektur.md) | Anbefalt oppsett (Cloudflare Workers, Postgres/Supabase i EU), datamodell, API-regler, adminpanel |
| [`references/integrasjoner.md`](skills/nettside-med-integrasjoner/references/integrasjoner.md) | Database, CRM (Airtable/HubSpot), e-post (Brevo), robotvern (Turnstile), Vipps-innlogging, betaling |
| [`references/design.md`](skills/nettside-med-integrasjoner/references/design.md) | Prototype først, mobil først, tilgjengelighet, ingen AI-preg |
| [`references/sikkerhet.md`](skills/nettside-med-integrasjoner/references/sikkerhet.md) | Sikkerhetsdesign og sjekkliste før lansering |
| [`references/personvern.md`](skills/nettside-med-integrasjoner/references/personvern.md) | GDPR og markedsføringsloven (Norge/EØS) |
| [`references/drift.md`](skills/nettside-med-integrasjoner/references/drift.md) | Lansering, overvåking og driftsagenter |

## Slik installerer du

### Claude (claude.ai og skrivebordsappen)

1. Last ned [`nettside-med-integrasjoner.skill`](nettside-med-integrasjoner.skill) (åpne fila og trykk
   nedlastingsknappen).
2. Åpne innstillingene i Claude, gå til Skills, og last opp fila.

### Claude Code

Kopier mappa inn i skills-mappa di:

```bash
git clone https://github.com/azadubdo/All-in-one-Website-builder-.git
mkdir -p ~/.claude/skills
cp -r All-in-one-Website-builder-/skills/nettside-med-integrasjoner ~/.claude/skills/
```

Vil du bare ha den i ett prosjekt, kopier den til `.claude/skills/` i prosjektmappa i stedet.

### Andre AI-agenter

Skillen er vanlig Markdown. Gi agenten `skills/nettside-med-integrasjoner/SKILL.md` som instruks, og la den
lese filene i `references/` når den kommer til den aktuelle fasen.

## Slik bruker du den

Si hva du vil ha, med egne ord. For eksempel:

- «Lag en nettside til bedriften min»
- «Koble skjemaet til CRM»
- «Legg til Vipps-innlogging»
- «Er siden min trygg?»
- «Hva må jeg gjøre for GDPR?»
- «Gjør siden klar til lansering»

Agenten går gjennom fasene i rekkefølge: avklaring, design, arkitektur, sikkerhetsdesign, integrasjoner,
admin og automasjon, personvern og juss, lansering og drift.

## Skills som hører med (valgfritt)

Skillen virker alene, men bruker andre skills når de er installert: designskills (`ui-ux-pro-max`, `design`,
`design-system`, `brand`), sikkerhetsskills (`security-headers`, `csrf-protection`, `rate-limiting` m.fl.),
plattformskills (`supabase`, `cloudflare:*`, `vipps-developer:*`) og arbeidsflyt fra `superpowers`. Hele lista
står nederst i `SKILL.md`.

## Merk

Skillen er ikke juridisk rådgivning. Få en jurist til å lese personvernerklæringen, konkurranseregler og
avtaler om deling av data.
