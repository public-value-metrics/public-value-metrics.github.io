# Omkostningen ved forsinkelse i offentlige programmer (CoD)

Omkostningen ved forsinkelse (Cost of Delay, CoD) er den offentlige værdi, der går tabt pr. tidsenhed, så længe et program, en tjeneste eller en systemændring *endnu ikke* er leveret. Den er hovedbroen mellem emnerne i denne gruppe: den omregner "idriftsættelsen blev udskudt et halvt år" til pund pr. uge eller WELLBY'er pr. uge, så forsinkelsen kan diskuteres i samme valuta som selve business casen.

## Hvorfor det er vigtigt

Reinertsens regel – "hvis du kun kvantificerer én ting, så kvantificér omkostningen ved forsinkelse" – kan overføres til den offentlige sektor næsten uændret, fordi offentlige programmer er usædvanligt udsatte for den: business cases godkendes ud fra en forventet strøm af gevinster, men strømmen begynder først at løbe ved idriftsættelsen, og hver uges forsinkelse er en uges tabt værdi, som ingen prissætter i risikoregistret. National Audit Offices gentagne gennemgange af udrulningen af Universal Credit (se rapporterne "Rolling Out Universal Credit", <https://www.nao.org.uk/>) illustrerer mønstret: forsinkelserne i tidsplanen blev fulgt og rapporteret, men omkostningen i pund pr. uge ved *endnu ikke* at levere det reformerede system til den næste gruppe ansøgere blev sjældent angivet som et overskriftstal, selv om det er netop det tal, der burde have styret prioritering og eskalering. Uden et CoD-tal ligner et forsinket program et tidsplanproblem for leverancebestyrelsen; med et er det et problem med værdierosion for den regnskabsansvarlige embedsmand.

## Matematikken

```
CoD = gevinst pr. tidsenhed, der går tabt, så længe der ikke er leveret   (£/uge eller WELLBY'er/uge)

Samlet tab ved forsinkelse = CoD × forsinkelsens varighed

Gevinststrømme, der skal lægges sammen for offentlige programmer:
  kontantfrigørende besparelser (færre fejl og mindre svindel, undgåede midlertidige udgifter)
+ frigjort kapacitet uden kontanter (sagsbehandler-/medarbejdertimer × belastet omkostning)
+ trivselsgevinst                (WELLBY'er × £13.000/WELLBY, HMT Green Books
                                  supplerende vejledning om trivsel, 2019-priser)
```

For borgerrettede tjenester bør man opgøre i trivsel såvel som i penge – se [trivselsjusterede leveår](../trivselsjusterede-leveår/) for den underliggende enhed og [alternativomkostninger ved offentlige udgifter](../alternativomkostninger-ved-offentlige-udgifter/) for, hvad det forsinkede pund ellers kunne have finansieret.

## Regneeksempel

**Kommune**: en opgradering af systemet til boligstøtte nedbringer fejludbetalinger med £150 pr. sag om året på tværs af 20.000 aktive sager.

```
Årlig gevinst = 150 × 20.000 = £3.000.000/år
CoD = 3.000.000 / 52 ≈ £57.700/uge
En forsinkelse af implementeringen på 12 måneder koster 52 × 57.700 ≈ £3.000.000 i undgåelige fejl.
```

**Statslig styrelse**: en tjeneste til vurdering af handicapydelser, der leveres seks måneder (26 uger) senere end planlagt, betyder, at 200.000 ansøgere om året i gennemsnit venter tre uger længere på en afgørelse. Hver ekstra uges økonomiske usikkerhed modelleres som en virkning på −0,0018 WELLBY (point for livstilfredshed):

```
WELLBY-tab pr. ansøger = 3 × 0,0018 = 0,0054
Årligt WELLBY-tab = 200.000 × 0,0054 = 1.080 WELLBY'er/år
CoD_trivsel = 1.080 / 52 ≈ 20,8 WELLBY'er/uge
CoD_penge = 20,8 × £13.000 ≈ £270.000/uge i trivselsværdi
```

En forsinkelse på 26 uger "koster" derfor omkring 540 WELLBY'er – omkring £7 mio. værd efter Green Books værdisætning af trivsel – og forvandler en overskredet idriftsættelsesdato til en begivenhed for borgernes velfærd, ikke en fodnote i projektstyringen.

## Sammenhængen med softwareudvikling

CoD er det, der gør [DORA-målinger](../dora-målinger-for-offentlig-værdi/) og [flowmålinger](../flowmålinger-i-offentlig-levering/) økonomisk læsbare: gennemløbstid i pipelinen × CoD er penge (eller trivsel), der brændes af i køer, før de nogensinde når en borger. Konkret:

- **Prioritering**: rangordn en backlog efter CoD ÷ varighed i stedet for efter interessenternes anciennitet – softwareudviklingens pendant til Green Books krav om at vurdere muligheder på værdi, ikke på hvem der spørger.
- **Indkøb**: et indkøb via rammeaftale på 12–18 måneder har en CoD; at prissætte den ændrer argumentet for hurtigere indkøbsveje og indgår direkte i beslutninger om [udvikle eller købe](../udvikle-eller-købe-i-den-offentlige-sektor/), hvor tid til værdi er en beslutningsfaktor.
- **Gevinstcase**: ethvert CoD-tal, der nævnes ved godkendelsen, bør dukke op igen ved [gevinstrealisering](../gevinstrealisering/) – hvis omkostningen ved forsinkelse var reel, bør den fremskyndede gevinst kunne måles efter idriftsættelsen.

## Faldgruber

- **At antage en lineær CoD**: nogle offentlige tjenester har en værdi formet af en frist (en lovbestemt dato for overholdelse – CoD springer op til et niveau med risiko for sanktioner efter datoen og er tæt på nul før) frem for en jævn ugentlig sats. Klassificér hasteprofilen, før du ganger.
- **CoD på output, som ingen har brug for**: forsinkelse har kun en omkostning, hvis det, der ikke er leveret, har værdi; et system, som ingen vil bruge, har en CoD på nul, uanset hvor forsinket det er.
- **At tælle forsinkelse og diskontering dobbelt**: den [samfundsmæssige diskonteringsrate](../samfundsmæssig-diskonteringsrate/) prissætter allerede tid over flerårige vurderingshorisonter; CoD er den driftsmæssige udgave inden for horisonten, i uger og måneder. Brug CoD til forsinkelser i tidsplanen og forskydning af nutidsværdien til flerårig omplanlægning.

## Kilder

- Reinertsen DG, *The Principles of Product Development Flow*, Celeritas Publishing, 2009.
- HM Treasury, Green Book supplementary guidance: wellbeing. <https://www.gov.uk/government/publications/green-book-supplementary-guidance-wellbeing>
- National Audit Office, reports on Universal Credit rollout. <https://www.nao.org.uk/>
