# Teknisk gæld som udhuling af offentlig værdi

Teknisk gæld er Ward Cunninghams metafor fra 1992 for den underforståede fremtidige omkostning ved tidligere tiders hurtige kodebeslutninger: en **hovedstol** (det udbedringsarbejde, der skyldes) og en **rente** (den løbende bremse, gælden lægger på leverancen). I et gammelt offentligt it-landskab betales renten direkte af den offentlige værdi – langsommere levering af lovændringer, flere fejl i tjenester rettet mod borgerne og en skrumpende gruppe af mennesker, der overhovedet kan røre systemet sikkert.

## Hvorfor det er vigtigt

Gamle mainframe- og COBOL-systemer i britiske ministerier – HMRC og DWP er blandt de oftest nævnte – bærer en veldokumenteret og voksende risiko, som National Audit Office gentagne gange har påpeget, bl.a. i sin rapport *Digital Transformation in Government* (<https://www.nao.org.uk/>): aldrende platforme, der er dyre at ændre, stadig sværere at sikre og afhængige af en specialiseret arbejdsstyrke, der går på pension hurtigere, end den erstattes. I modsætning til en pukkel i den private sektor står denne gæld direkte mellem borgerne og deres lovbestemte rettigheder – en beregningsmotor for ydelser, der ikke kan ændres sikkert, er en begrænsning for gennemførelsen af politik, ikke blot en ulempe for udviklerne. Genstarten af it-programmet for Universal Credit i 2013, hvor National Audit Office konstaterede, at den oprindelige løsning ikke ville give valuta for pengene, og en væsentlig del af softwareaktivet måtte afskrives, er et kanonisk eksempel på uprissat teknisk gæld, der indhenter et levende offentligt program, som ministrene står i fuldt lys med.

## Matematikken

```
SQALE-hovedstol = Σ over overtrædelser (udbedringstid) × udviklerens timesats
Teknisk gældsandel (TDR) = udbedringsomkostning / omkostning ved genudvikling × 100
                    (SonarQube-karakterer: A ≤5 %, B ≤10 %, C ≤20 %, D ≤50 %)

Rente (tallet, der retfærdiggør afdrag):
  rente/år = Δ leveringshastighed × værdi pr. enhed hastighed
           + Δ hændelsesrate i borgerrettede tjenester × omkostning pr. hændelse
           + tillæg for specialistkompetencer × berørt antal ansatte
Sagen for afdrag = NV(undgået rente over horisonten) − udbedringsomkostning
                   (tilbagediskonteret med Green Books samfundsmæssige
                   diskonteringsrate, se samfundsmæssig diskonteringsrate)
```

Hovedstolen angiver forpligtelsen; renten er det, der gør investeringssagen over for et statsrevisorudvalg.

## Regneeksempel

En sagsbehandlingsmotor for krav på 250.000 linjer skrevet i et gammelt 4GL-sprog. Med CAST Appmarqs benchmark på omkring $3,61 i hovedstol for teknisk gæld pr. kodelinje (≈£2,85 ved typisk omregning):

```
Hovedstol ≈ 250.000 × £2,85 ≈ £712.500
TDR ≈ 16 % (karakter C)
```

Målt rente: ministeriet beholder tre specialiserede konsulenter med et tillæg på 40 % på dagsatsen i forhold til almindelige satser for seniorudviklere, fordi de interne kompetencer er forsvundet – ekstra £180.000/år på et team på seks. Systemet forårsager også fire store driftsstop i sagsbehandlingen om året, som hver stiller afgørelser for omkring 5.000 ansøgere i bero og sender dem videre til kontaktcentret til omkring £25/opkald:

```
Rente ≈ £180.000 (kompetencetillæg)
      + 4 × 5.000 × £25 = £500.000 (omkostning ved omdirigeret kontakt)
      ≈ £680.000/år
```

Målrettet udbedring af de dårligst fungerende moduler koster £1.200.000 og forventes ifølge modellen at skære renten med 70 %:

```
Rentereduktion = 0,70 × 680.000 = £476.000/år
Tilbagebetaling ≈ 1.200.000 / 476.000 ≈ 2,5 år
```

Målretningen er afgørende: at udbedre kode, der sjældent røres, køber intet, fordi renten samler sig, hvor både ændringshyppighed og gældstæthed topper.

## Sammenhængen med softwareudvikling

Perspektivet med offentlig værdi, der løfter en sag om teknisk gæld ud over "koden er gammel": udtryk det gamle it-landskab som en oversigt over, hvor den tabte leveranceevne er koncentreret, og forbind det udtrykkeligt med [samlede ejeromkostninger](../samlede-ejeromkostninger-for-offentlig-it/), da renten er en driftsomkostning, der hører hjemme i TCO-linjen, uanset om økonomiafdelingen nogensinde har bedt om den. Gældstyngede systemer har også uforholdsmæssigt stor eksponering for [cybersikkerhed](../værdien-af-cybersikkerhed-i-den-offentlige-sektor/), fordi rytmen for programrettelser og gældstætheden hænger sammen – et gammelt system, der ikke kan rettes, er teknisk gæld, hvis rente betales i hændelsesrisiko frem for pund. Og enhver afvejning mellem udbedring og nye funktioner er i sig selv en beslutning om [omkostningen ved forsinkelse](../omkostningen-ved-forsinkelse-i-offentlige-programmer/): at afdrage på gælden forsinker den næste lovændring, som har sin egen CoD, der skal vejes op mod den sparede rente.

## Faldgruber

- **Rapportering kun af hovedstolen**: et stort, skræmmende skøn over udbedringen uden et rentetal retfærdiggør intet over for den, der skal godkende udgiften.
- **Værktøjsgenererede gældstal taget bogstaveligt**: scannere i SQALE-stil tæller regelovertrædelser; de overser den dyre form for gæld – arkitekturbeslutninger og udokumenterede gamle forretningsregler – mens de markerer bagateller.
- **"Omskrivningen undgår det hele"**: erstatningsprogrammer skal leve op til den samme disciplin som enhver anden business case – kontrafaktisk omkostning, sandsynlighed for succes og diskontering – ikke en undtagelse fra den, som genstarten af Universal Credit i 2013 viste.
- **Utopien om nul gæld**: det optimale gældsniveau er ikke nul; gæld er gearing, der købte en tidligere leverance. Det levende spørgsmål er altid renten, ikke om der overhovedet findes gæld.

## Kilder

- Cunningham W, "The WyCash Portfolio Management System", OOPSLA experience report, 1992.
- CAST, technical debt estimation (Appmarq benchmark). <https://www.castsoftware.com/glossary/technical-debt-estimation>
- National Audit Office, *Digital Transformation in Government* and reports on Universal Credit. <https://www.nao.org.uk/>
