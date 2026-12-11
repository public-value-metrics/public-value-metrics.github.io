# Kostpris af forsinkelse i offentlige programmer (CoD)

Kostpris af Forsinkelse er den offentlige værdi tabt pr. tidsenhed, et program, tjeneste, eller systemændring *ikke endnu* er leveret. Det er master-bro-målingen i dette kapitel: det omdanner »go-live gled seks måneder« til pund pr. uge, eller til WELLBY'er pr. uge, sådan at forsinkelse kan argumenteres om i samme valuta som business-casen selv.

## Hvorfor det betyder noget

Reinertsens regel — »hvis du kun kvantificerer en ting, kvantificér Kostpris af Forsinkelse« — rejser ind i regeringen næsten uændret, fordi offentlige programmer er usædvanligt eksponerede for det: business-cases godkendes mod en forecastet fordelstrøm, men strømmen starter kun flydende ved go-live, og hver uges glidning er en uges tabt værdi, ingen prissætter på risikoregistret. National Audit Offices gentagne granskning af Universal Credits udrulning (se dens »Rolling Out Universal Credit«-rapporter, <https://www.nao.org.uk/>) illustrerer mønstret: tidsplans-glidning blev sporet og rapporteret, men pund-pr.-uge-kostprisen af *ikke endnu* at levere det reformerede system til næste tranche af krævere blev sjældent angivet som en overskrifts-figur, selv om det er tallet, der skulle have drevet prioritering og eskalering. Uden en CoD-figur ser et forsinket program ud som et tidsplans-problem for leverings-bestyrelsen; med en, er det et værdi-erosions-problem for regnskabsføreren.

## Beregningen

```
CoD = fordel pr. tidsenhed tabt, mens uleveret   (£/uge eller
     WELLBY'er/uge)

Samlet forsinkelses-tab = CoD × forsinkelses-varighed

Fordelstrømme at summere for offentlige programmer:
  kontant-frigørende besparelser   (svindel-/fejl-reduktion,
undgåede temporære kostpriser)
+ ikke-kontant kapacitet frigjort  (sagsbehandler-/officer-
timer × belastet kostpris)
+ velvære-fordel        (WELLBY'er × £13.000/WELLBY, HMT Green
                         Book velvære-supplerende-vejledning,
                         2019-priser)
```

For borgervendte tjenester, denominér i velvære så vel som penge — se [velvære-justerede-livsår](../velvære-justerede-livsår/) for den underliggende enhed, og [alternativ-kostpris i offentlig udgift](../alternativkostning-i-offentlige-udgifter/) for, hvad det forsinkede pund ellers kunne have finansieret.

## Gennemregnet eksempel

**Lokal myndighed**: en boligydelse-system-opgradering skærer overbetalings-fejl med £150/krav/år over 20.000 live-krav.

```
Årlig fordel = 150 × 20.000 = £3.000.000/år
CoD = 3.000.000 / 52 ≈ £57.700/uge
En 12-måneders-implementerings-forsinkelse kostpris-sætter
52 × 57.700 ≈ £3.000.000 i undgåelig fejl.
```

**Centralregerings-agentur**: en handicap-ydelse-vurderings-tjeneste, leveret seks måneder (26 uger) senere end planlagt, betyder, 200.000 krævere/år venter et gennemsnit tre uger længere på en beslutning. Hver ekstra uge af finansiel usikkerhed modelleres som en −0,0018 WELLBY (liv-tilfredshed-point) effekt:

```
WELLBY-tab pr. kræver = 3 × 0,0018 = 0,0054
Årligt WELLBY-tab = 200.000 × 0,0054 = 1.080 WELLBY'er/år
CoD_velvære = 1.080 / 52 ≈ 20,8 WELLBY'er/uge
CoD_penge = 20,8 × £13.000 ≈ £270.000/uge af velvære-værdi
```

En 26-ugers-forsinkelse »kostpris-sætter« derfor groft 540 WELLBY'er — værd omkring £7 millioner ved Green Books velvære-værdisætning — og omrammer en missed go-live-dato som en borger-velfærd-begivenhed, ikke en projekt-styrings-fodnote.

## Forbindelse til softwareudvikling

CoD er, hvad gør [DORA-målinger](../dora-målinger-for-offentlig-værdi/) og [flowmålinger](../flowmålinger-i-statslig-levering/) finansielt læsbare: ledetid i pipeline × CoD er penge (eller velvære) brændt i køer, før det overhovedet når en borger. Konkret:

- **Prioritering**: rangordn en backlog efter CoD ÷ varighed snarere end efter interessent-senioritet — software-ingeniør-analogen til Green Books krav om at vurdere muligheder på værdi, ikke på hvem spørger.
- **Indkøb**: en 12-18-måneders framework-indkøbscyklus har en CoD; at prissætte den ændrer urgens-casen for accelererede ruter, og fødrer direkte ind i [byg-versus-køb](../byg-versus-køb-i-regeringen/)-beslutninger, hvor tid-til-værdi er en beslutningsdriver.
- **Fordelscase**: hver CoD-figur citeret ved godkendelse bør genopstå ved [fordelsrealisering](../fordelsrealisering/) — hvis forsinkelses-kostprisen var rigtig, bør den accelererede fordel være målbar efter go-live.

## Faldgruber

- **At antage lineær CoD.** Nogle offentlige tjenester har deadline-formet værdi (en statutorisk compliance-dato — CoD springer til enforcement-risiko-niveauer efter datoen, nær nul før) snarere end en jævn ugentlig rate. Klasseficér urgens-profilen, før du multiplicerer.
- **CoD på output, ingen behøver.** Forsinkelse har kun en kostpris, hvis den uleverede ting har værdi; et system, ingen vil bruge, har nul CoD, uanset hvor sent det er.
- **Dobbelttælling af forsinkelse og diskontering.** [Social diskonteringsrate](../samfundsmæssig-diskonteringsrate/) prissætter allerede tid på multi-års-vurderings-horisonter; CoD er den inden-i-horisont, operationelle version for uger og måneder. Brug CoD for tidsplans-glidning, NPV-skift for multi-års-Refasering.

## Kilder

- Reinertsen DG, *The Principles of Product Development Flow*, Celeritas Publishing, 2009.
- HM Treasury, Green Book supplementary guidance: wellbeing. <https://www.gov.uk/government/publications/green-book-supplementary-guidance-wellbeing>
- National Audit Office, reports on Universal Credit rollout. <https://www.nao.org.uk/>
