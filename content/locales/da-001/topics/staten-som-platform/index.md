# Staten som platform (GaaP)

Staten som platform (Government as a Platform) er strategien om at bygge fælles, genbrugelige komponenter – en notifikationstjeneste, en betalingstjeneste, en identitetstjeneste – én gang, centralt, så hundredvis af enkelte offentlige tjenester bruger dem i stedet for hver at bygge deres egne. Den gentænker offentlig digital infrastruktur som et spørgsmål om platformsøkonomi: værdien ligger ikke i den enkelte integration, men i at marginalomkostningen for det *næste* team, der tager den i brug, nærmer sig nul.

## Hvorfor det er vigtigt

GDS fremlagde strategien formelt i publikationen "Government as a Platform" fra 2015 med det argument, at staten havde bygget de samme funktioner – modtagelse af betalinger, notifikation af brugere, identitetsverifikation, adresseopslag – hver for sig i tjeneste efter tjeneste, hver med sin egen indkøbsproces, sikkerhedsvurdering og løbende supportbyrde. Alternativet var et lille antal fælles platforme, bygget til en høj standard én gang og genbrugt overalt: GOV.UK Notify til at sende e-mails, sms'er og breve, GOV.UK Pay til at modtage onlinebetalinger og GOV.UK One Login (efterfølgeren til det tidligere identitetsprogram GOV.UK Verify) til identitetsverifikation. Den skala, platformene har nået, er det tydeligste bevis på, at strategien virkede: GOV.UK Pay har behandlet transaktioner for over £10 mia. på tværs af omkring 1.800 enkelte tjenester – og hvor det tog omkring fire år at behandle den første milliard pund, behandler den nu så meget på omkring fem måneder – mens GOV.UK Notify har sendt mere end 9 milliarder beskeder på vegne af over 1.500 offentlige organisationer. Hver eneste af de tjenester, der har taget dem i brug, har undgået at bygge, sikre og vedligeholde sin egen betalingsgateway eller beskedpipeline.

## Matematikken

```
Udviklingsomkostning pr. tjeneste (uden platform) = N tjenester × omkostningen ved at bygge,
  sikkerhedsvurdere og drive ét system til betaling/notifikation/identitet

Platformsomkostning = fast udviklingsomkostning for platformen
                    + marginalomkostning pr. tjeneste, der tager den i brug (integration,
                      konfiguration, løbende support fra platformteamet)

Genbrug går i nul, når:
  platformens udviklingsomkostning < N × (udviklingsomkostning pr. tjeneste − marginal
  integrationsomkostning)

For en moden platform nærmer marginalomkostningen pr. ekstra bruger sig
transaktions-/beskedgebyret alene – den faste omkostning afskrives over hele
statens portefølje, ikke over ét ministeriums budget, og derfor finansieres
GaaP-komponenter som regel centralt i stedet for at blive opkrævet med
fuld omkostningsdækning hos de første brugere.
```

## Regneeksempel

**En kommune tager GOV.UK Pay i brug i stedet for at bygge en betalingsgateway**:

```
Overslag for egenudvikling:
  arbejde med PCI-DSS-overholdelse + integration + løbende vedligeholdelse
  ≈ £85.000 i udvikling + £22.000/år i vedligeholdelse

Ibrugtagning af GOV.UK Pay:
  Integrationsindsats ≈ £12.000 (udviklertid)
  Transaktionsgebyrer: kortbetalinger fra borger til stat opkræves typisk
  med en lille procentsats + et fast gebyr pr. transaktion, uden at kommunen
  selv bærer en separat PCI-DSS-byrde
  ≈ £12.000 én gang, løbende omkostning variabel med mængden, ikke fast

Besparelse det første år ≈ £85.000 − £12.000 = £73.000, før den undgåede
vedligeholdelse på £22.000/år og den undgåede compliance-risiko ved overhovedet
at opbevare kortdata i et kommunalt drevet system er medregnet – den anden
kategori er den sikkerhedsværdi, der behandles under
værdien af cybersikkerhed i den offentlige sektor.
```

Skalér de £73.000 op over de omkring 1.800 tjenester, der nu bruger GOV.UK Pay, og den samlede undgåede udviklingsomkostning i staten løber op i flere hundrede millioner – det er platformsøkonomien, ikke den enkelte integration, der er stedet, hvor strategiens værdi reelt ligger.

## Sammenhængen med softwareudvikling

Staten som platform er et direkte argument i [udvikle eller købe i den offentlige sektor](../udvikle-eller-købe-i-den-offentlige-sektor/): når der findes en fælles, vurderet og veldrevet komponent, er det meget sjældent det bedre valg målt på [valuta for pengene](../valuta-for-pengene/) at bygge en skræddersyet pendant, og det dumper næsten pr. definition punkt 13 i [standarden for digitale tjenester](../standarden-for-digitale-tjenester/) ("brug og bidrag til åbne standarder, fælles komponenter og mønstre"). Det ændrer også formen på [samlede ejeromkostninger for offentlig it](../samlede-ejeromkostninger-for-offentlig-it/): ibrugtagning af en platform bytter en stor post for anlæg og vedligeholdelse ud med en mindre, forbrugsafhængig driftsomkostning, som er lettere at forudsige og lettere at stoppe finansieringen af, hvis en tjeneste nedlægges. Åbent genbrug af komponenter har en fætter i [værdien af åbne data](../værdien-af-åbne-data/) – begge er strategier for at behandle noget, staten frembringer én gang, som fælles infrastruktur i stedet for som et ministerielt aktiv.

## Faldgruber

- **Skyggeudvikling**: teams bygger i stilhed deres egen betalings- eller notifikationsintegration, fordi platformens onboarding er langsommere end at gøre det selv – et problem med friktion i styringen, ikke med teknologien, og det udhuler i stilhed den genbrugsøkonomi, som hele strategien hviler på.
- **At underfinansiere platformteamet i forhold til den værdi, det skaber**: værdien tilfalder de ministerier, der bruger platformen, mens omkostningen ligger hos platformteamet, hvilket skaber en kronisk risiko for underinvestering, medmindre finansieringen er centraliseret og beskyttet – en udgave af fællesressourcernes tragedie.
- **At måle platformens succes alene på brug**: tal for ibrugtagning (tilsluttede tjenester, sendte beskeder) er en førende indikator, ikke bevis for værdi; den reelle test er regnestykket over undgåede udviklingsomkostninger og undgåede risici ovenfor.
- **At behandle "platform" som synonym for "monolit"**: GaaP-komponenter lykkes, fordi hver af dem gør én ting godt med en snæver, stabil grænseflade – at samle urelaterede funktioner i én "platform" genskaber problemet med skræddersyet udvikling i en anden skala.

## Kilder

- Government Digital Service, Government as a Platform. <https://www.gov.uk/government/publications/government-as-a-platform>
- GOV.UK Notify. <https://www.notifications.service.gov.uk/>
- Government Digital Service blog, "GOV.UK Pay at 10: how it started and how it's going". <https://gds.blog.gov.uk/2026/09/02/gov-uk-pay-at-10-how-it-started-and-how-its-going/>
