# Målinger af borgertilfredshed

Målinger af borgertilfredshed viser, hvordan folk bedømmer deres direkte oplevelse af en offentlig
tjeneste – adskilt fra tilliden til institutionerne generelt og adskilt fra, om tjenesten faktisk
skabte et godt resultat. En tjeneste kan være vellidt og virkningsløs eller virkningsfuld og upopulær;
afstanden mellem de to er i sig selv diagnostisk information, som et leveranceteam bør holde øje med.

## Hvorfor det er vigtigt

Tilfredshed måles i to forskellige højder, som rutinemæssigt blandes sammen. På tjenesteniveau
krævede Storbritanniens nu nedlagte Performance Platform, og kræver dagens GOV.UK Service Manual, en
tilfredshedsundersøgelse for hver tjeneste (typisk en femtrinsskala fra "meget tilfreds" til "meget
utilfreds", gennemført i forbindelse med transaktionen) som en af fire obligatoriske nøgletal for
tjenesten – se [servicestandarder og transaktionsmålinger](../servicestandarder-og-transaktionsmålinger/).
På institutionsniveau måler Civil Service People Survey hvert år medarbejdernes engagement og
oplevelser i alle centraladministrationens ministerier, og separat undersøger OECD's program "Trust in
Government" befolkningens tillid til den nationale regering i medlemslandene. Programmet følger et
langsigtet mønster af fald og genopretning, der i høj grad formes af kriser (både finanskrisen i 2008
og covid-19-pandemien gav skarpe, synlige udsving i OECD's tillidstal). Grunden til, at udviklere af
borgerrettede tjenester skal holde tilfredshed og resultat adskilt, er en kendt fejl i tjenestedesign:
en smukt designet, brugervenlig digital formular til ansøgning om en ydelse kan score meget høj
tilfredshed, mens den bagvedliggende politik – reglerne for berettigelse, sagspukler,
ydelsernes størrelse – ikke stiller ansøgeren bedre. Tilfredshed måler brugerfladen; den måler ikke den
værdi, der leveres bag den.

## Matematikken

```
Nettotilfredshed = % tilfredse (eller meget tilfredse) − % utilfredse (eller meget utilfredse)
                    (neutrale svar/ved ikke indgår ikke i nogen af leddene, men tælles
                    med i svargrundlaget, når hver procentdel beregnes)

Afstand mellem tilfredshed og resultat = tilfredshedsscore − score for resultatopfyldelse
                    (begge normaliseret til 0–100; en stor positiv afstand viser en tjeneste,
                    der "føles god", men leverer for lidt i substansen)

Tillidsindeks (efter OECD's model) = % af respondenterne, der svarer "ja" til
                    "har du tillid til [den nationale regering]?"
                    fulgt som tidsserie, typisk opdelt efter
                    alder, indkomst og uddannelse
```

## Regneeksempel

**Kommunal tjeneste for elektronisk opkrævning af ejendomsskat (council tax)**: en
tilfredshedsundersøgelse, der vises ved gennemført transaktion, har 2.400 respondenter: 1.650
tilfredse/meget tilfredse, 250 utilfredse/meget utilfredse og 500 neutrale.

```
Nettotilfredshed = (1.650/2.400 × 100) − (250/2.400 × 100)
                  = 68,75 % − 10,42 %
                  = +58,3 nettotilfredshed
```

Isoleret set ser det stærkt ud. Men undersøgelsen vises kun for brugere, der *gennemfører*
transaktionen – en kendt målebias (se faldgruberne nedenfor). Sammenholdt med gennemførelsesraten fra
[servicestandarder og transaktionsmålinger](../servicestandarder-og-transaktionsmålinger/) viser det
sig, at kun 71 % gennemfører, hvilket betyder:

```
Den reelle tilfredshed i hele brugergruppen er ikke målt for de 29 %, der opgav forløbet –
sandsynligvis den mest utilfredse gruppe, da det at opgive i sig selv er et stærkt negativt
signal, som undersøgelsen aldrig opfanger.
```

**Illustration på nationalt niveau (strukturen i en tillidsserie efter OECD's model)**: tilliden til
den nationale regering opgøres til 42 % i år 1, falder til 34 % i år 2 (et kriseår) og retter sig til
39 % i år 3 – et forløb, der er typisk for det mønster af chok og delvis genopretning, som OECD
dokumenterer i medlemslandene efter større kriser.

## Sammenhængen med softwareudvikling

Instrumenter tilfredshedsundersøgelser ved hvert meningsfuldt udgangspunkt i et brugerforløb, ikke kun
ved gennemførelse – den hyppigste udviklerfejl på området, og en, der i det stille forvandler et
tilfredshedsmål til et forfængelighedsmål præget af overlevelsesbias. Vis så vidt muligt
tilfredshedsscoren sammen med et mål for gennemførelse eller resultat på samme dashboard, så et team
ikke kan fejre stigende tilfredshed, mens gennemførelsen i stilhed falder (se
[omkostning pr. transaktion](../omkostning-pr-transaktion/) og [digital inklusion](../digital-inklusion/)
for, hvem der i første omgang udelukkes fra stikprøver om digital tilfredshed – ikke-digitale brugere
og brugere med assisteret digital adgang er systematisk underrepræsenteret i undersøgelser inde i
tjenesten). Data om tilfredshed og tillid indgår også direkte i legitimitetsbenet i
[Moores strategiske trekant](../offentlig-værdi/) og hører hjemme i perspektiverne "kunde" og
"legitimitet" i et [scorecard for offentlig værdi](../scorecard-for-offentlig-værdi/) – se
[målinger af tillid og legitimitet](../målinger-af-tillid-og-legitimitet/) for modstykket på
institutionsniveau til dette mål på tjenesteniveau.

## Faldgruber

- **Overlevelsesbias i undersøgelser ved gennemførelse**: brugere, der opgiver et forløb, ser aldrig
  undersøgelsen, så en høj tilfredshedsscore inde i tjenesten kan eksistere side om side med en lav
  gennemførelsesrate og en stor, usynlig gruppe utilfredse, der ikke gennemførte.
- **At bruge tilfredshed som indikator for resultat**: en veldesignet brugerflade til en dårligt
  designet politik scorer godt på tilfredshed og dårligt på resultat – rapportér altid begge, aldrig den
  ene som erstatning for den anden.
- **Små, ikke-repræsentative stikprøver rapporteret med falsk præcision**: en tilfredshedsscore fra
  nogle hundrede selvudvalgte respondenter angivet med én decimal antyder en sikkerhed, som
  stikprøvens størrelse ikke kan bære.
- **At undlade demografisk opdeling**: nationale tal for tillid og tilfredshed, der ikke er opdelt
  efter alder, indkomst, handicap eller digital adgang, kan skjule meget forskellige oplevelser på
  tværs af grupper – et mønster, som OECD's egne udgivelser om Trust in Government udtrykkeligt opdeler
  efter.

## Kilder

- OECD, "Trust in Government." <https://www.oecd.org/en/topics/trust-in-government.html>
- UK Cabinet Office, "Civil Service People Survey" results.
  <https://www.gov.uk/government/collections/civil-service-people-survey-results>
- GOV.UK Service Manual, "Measuring Success." <https://www.gov.uk/service-manual/measuring-success>
