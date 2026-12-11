# Teknisk gæld som offentlig-værdi-erosion

Teknisk gæld er Ward Cunninghams 1992-metafor for den impliceret fremtidige kostpris af expedient tidligere kode-beslutninger: en **hovedstol** (afhjælpnings-arbejdet skyldt) og en **rente** (det løbende træk, det udøver på levering). I en legacy statslig IT-ejendom betales den rente direkte ud af offentlig værdi — langsommere statutorisk-ændring-levering, højere fejlrater på borgervendte tjenester, og en skrumpende pool af mennesker, der sikkert kan røre systemet overhovedet.

## Hvorfor det betyder noget

Legacy mainframe- og COBOL-æra-systemer over britiske statslige departementer — HMRC og DWP blandt de mest citerede — bærer en veldokumenteret og eskalerende risiko, National Audit Office har flaget gentagne gange, inklusive i sin rapport *Digital Transformation in Government* (<https://www.nao.org.uk/>): ældende platforme, der er dyre at ændre, i stigende grad svære at sikre, og afhængige af en specialist-arbejdsstyrke, der pensionerer hurtigere, end den erstattes. I modsætning til en privat-sektor-bunke sidder denne gæld direkte mellem borgere og deres statutoriske berettigelser — en ydelses-beregnings-motor, der ikke kan ændres sikkert, er en politik-leverings-begrænsning, ikke blot en ingeniør-ubekvemmelighed. 2013-genstarten af Universal-Credit-IT-programmet, da National Audit Office fandt, det oprindelige byg ikke ville levere value-for-money, og en substantiel del af software-aktivet skulle afskrives, er et canonisk eksempel på uprissat teknisk gæld, der indhenter et live, ministerielt synligt offentligt program.

## Beregningen

```
SQALE-hovedstol = Σ over violationer (afhjælpnings-tid) ×
                  udvikler-kostprisrate
Teknisk-gæld-rate (TDR) = afhjælpnings-kostpris / genud-
                  viklings-kostpris × 100
                  (SonarQube-grader: A ≤5%, B ≤10%, C ≤20%,
                  D ≤50%)

Rente (tallet, der retfærdiggør afbetaling):
  rente/år = Δ leverings-hastighed × værdi pr. enhed hastighed
           + Δ borgervendt-incident-rate × kostpris pr.
             incident
           + specialist-færdigheder-præmie × påvirket
             hovedtælling
Afbetalings-case = PV(rente undgået over horisont) −
                   afhjælpnings-kostpris
                   (diskonteret ved Green-Book-social-diskon-
                   teringsrate, se social-discount-rate.md)
```

Hovedstol angiver forpligtelsen; rente er, hvad gør investerings-casen til en offentlig-regnskaber-udvalg.

## Gennemregnet eksempel

En 250.000-linje krav-behandlings-motor skrevet i en legacy 4GL. Ved brug af CAST-Appmarq-benchmarket på groft $3,61 teknisk-gæld-hovedstol pr. linje kode (≈£2,85 ved typisk konvertering):

```
Hovedstol ≈ 250.000 × £2,85 ≈ £712.500
TDR ≈ 16% (grad C)
```

Målt rente: departementet beholder tre specialist-kontraktansatte ved en 40 %-dagrate-præmie over standard-senior-ingeniør-rater, fordi inhouse-færdigheder er attritede — en ekstra £180.000/år på et seks-persons-team. Systemet forårsager også fire major-behandlings-udfald/år, hver suspenderende beslutninger for omkring 5.000 krævere og redirecterende dem til kontaktcentret ved groft £25/opkald:

```
Rente ≈ £180.000 (færdigheder-præmie)
      + 4 × 5.000 × £25 = £500.000 (redirecteret-kontakt-
        kostpris)
      ≈ £680.000/år
```

Målrettet afhjælpning af de værst-præsterende moduler kostpris-sætter £1.200.000 og er modelleret at skære rente med 70 %:

```
Rente-reduktion = 0,70 × 680.000 = £476.000/år
Payback ≈ 1.200.000 / 476.000 ≈ 2,5 år
```

Målretningen betyder noget: at afhjælpe sjældent-rørt kode køber intet, fordi rente koncentrerer sig, hvor ændrings-frekvens og gæld-densitet begge topper.

## Forbindelse til softwareudvikling

Den offentlig-værdi-rammesætning, der opgraderer en teknisk-gæld-sag forbi »koden er gammel«: udtryk den legacy-ejendom som et inventar over, hvor tabt leverings-kapacitet koncentrerer sig, og forbind det eksplicit til [samlet ejerskabskostpris](../samlet-ejerskabskostpris-i-statslig-it/), da rente er en driftskostpris, der tilhører TCO-linjen, uanset om finans nogensinde har spurgt om det. Gæld-tunge systemer bærer også disproportional [cybersikkerheds](../statslig-cybersikkerhedsværdi/)-eksponering, fordi patch-kadence og gæld-densitet er korrelerede — et upatchbart legacy-system er teknisk gæld, hvis rente betales i incident-risiko snarere end pund. Og hver afhjælpnings-versus-funktion-afvejning er selv en [kostpris-af-forsinkelse](../kostpris-af-forsinkelse-i-offentlige-programmer/)-beslutning: at betale gæld ned forsinker den næste statutoriske ændring, som har sin egen CoD, der skal afvejes mod renten sparet.

## Faldgruber

- **Hovedstol-kun-rapportering.** Et stort, skræmmende afhjælpnings-estimat uden en rente-figur retfærdiggør intet til en udgifts-godkender.
- **Redskabs-genererede gæld-figurer taget litteralt.** SQALE-stil-skannere tæller regel-violationer; de misser den dyre type gæld — arkitektur-beslutninger og udokumenterede legacy-forretningsregler — mens de flager trivia.
- **»Genskrivningen undgår det alt sammen.«** Erstatningsprogrammer skal klare samme disciplin som enhver anden business-case — kontrafaktuel kostpris, succes-sandsynlighed, og diskontering — ikke en undtagelse fra det, som 2013-Universal-Credit-genstarten demonstrerede.
- **Gæld-nul-utopisme.** Det optimale gæld-niveau er ikke nul; gæld er leverage, der købte tidligere levering. Det live spørgsmål er altid rentesatsen, ikke om gæld eksisterer overhovedet.

## Kilder

- Cunningham W, »The WyCash Portfolio Management System«, OOPSLA experience report, 1992.
- CAST, technical debt estimation (Appmarq benchmark). <https://www.castsoftware.com/glossary/technical-debt-estimation>
- National Audit Office, *Digital Transformation in Government* and reports on Universal Credit. <https://www.nao.org.uk/>
