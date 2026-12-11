# Resultat-baseret ansvarlighed (OBA)

Resultat-baseret ansvarlighed, også kaldet Results-Based Accountability (RBA), er Mark Friedmans ramme for at skille to spørgsmål, offentlig sektors rapportering vanemæssigt blander sammen: »gør befolkningen det godt?« (befolkningsansvarlighed) og »gør dette specifikke program det godt?« (præstationsansvarlighed). At sammenblande de to er, i Friedmans fortælling, den enkelte mest almindelige grund til, at veldrevne programmer bliver beskyldt for befolkningstendenser, de aldrig havde magten til at flytte.

## Hvorfor det betyder noget

Friedman satte rammen op i *Trying Hard Is Not Good Enough* (2005), og argumenterede for, at det meste offentlige rapportering enten drukner beslutningstagere i befolkningsniveau-statistikker, intet enkelt organ kontrollerer (teenagegraviditetsrate, arbejdsløshedsrate, levetidforventning), eller drukner dem i programniveau-aktivitetstællinger (klienter set, henvisninger lavet), der ikke siger noget om, om nogens liv forbedredes. RBAs bidrag er et lille, disciplineret vokabular, der holder de to adskilte: befolkningsresultater (velvære-betingelser for en hel befolkning, som »børn fødes sunde«) tilhører intet enkelt organ og kræver mange partnere, der bevæger sig sammen; præstationsmålinger (hvor godt et specifikt program betjener sine specifikke klienter) tilhører et organ og bør kun bedømmes mod, hvad det organ faktisk kan påvirke. Friedmans »tre præstationsspørgsmål« — hvor meget gjorde vi, hvor godt gjorde vi det, og er nogen bedre stillet? — er nu indbygget over amerikansk stat- og amtshumanservicekontrahering og, via den RBA-tilpassede konsulentfirma og værktøjskasse Clear Impact, bredt brugt i britisk og Commonwealth-lokal-regerings-bestilling. De praktiske indsatser er kontraktlige: et boligprogram bør ikke affundes, fordi byens hjemløshedsrate steg fra makroøkonomiske årsager uden for dens rækkevidde, men det bør absolut affundes, hvis dets egne klienter ikke huses.

## Beregningen

```
Befolkningsansvarlighed (det "store billede" et fællesskab,
en region, eller en nation deler):
  Resultat     — en velvære-betingelse (f.eks. "indbyggere er
                økonomisk sikre")
  Indikator(er) — en måling af den betingelse (f.eks. arbejds-
                løshedsrate, median-husholdningsindkomst)
  → intet enkelt program ejer indikatoren; bevægelse kræver
    mange bidragydere

Præstationsansvarlighed (hvad et program er ansvarligt for):
  Hvor meget gjorde vi?    — aktivitetsvolumen (klienter
                             betjent, enheder leveret)
  Hvor godt gjorde vi det? — kvalitet/effektivitet (% der
                             fuldfører program, kostpris pr.
                             klient)
  Er nogen bedre stillet?  — resultatet, der betyder noget
                             (% i beskæftigelse 6 måneder
                             efter program, før/efter eller
                             mod en sammenligningsgruppe)

Et program bedømmes på det tredje præstationsspørgsmål, aldrig
direkte på befolkningsindikatoren, med undtagelse af hvor dets
skala og design plausibelt kunne flytte den alene.
```

## Gennemregnet eksempel

**Bykommuneret beskæftigelsesstøtteprogram**, 500 deltagere/år, kontraheret af en lokal myndighed under en RBA-stil-præstationsramme:

```
Befolkningsindikator (kontekst, ikke programmets scorecard):
  Byens arbejdsløshedsrate: 6,2% (op fra 5,8% det foregående
  år, drevet af en fabrikslukning uden for programmets
  kontrol)

Præstationsmålinger (programmets faktiske ansvarlighed):
  Hvor meget:    500 deltagere tilmeldt (mål 480) — opfyldt
  Hvor godt:     78% fuldførelsesrate; kostpris pr. fuldfører =
                £340.000 / 390 fuldførere ≈ £872
  Bedre stillet: af 390 fuldførere, 260 i varig beskæftigelse
                ved 6 måneder = 66,7% versus en matchet
                sammenligningsgruppes 41% (se kontrafaktisk
                analyse)
```

Under en befolkningsansvarlighed-læsning ser programmet ud til at fejle — byens arbejdsløshedsrate steg under dets vagt. Under RBAs præstationsansvarlighed-læsning lykkes programmet: det nåede sit volumenmål, holdt kvalitet stabil, og producerede et beskæftigelsesresultat 25,7 procentpoint over en matchet sammenligningsgruppe, mens befolkningsindikatoren bevægede sig af grunde (en fabrikslukning) helt uden for programmets kontrol.

## Forbindelse til softwareudvikling

RBA kortlægger direkte på en velkendt SRE-distinktion: befolkningsindikatorer er som forretningsniveau-nordstjernemålinger, intet enkelt ingeniørteam ejer ende-til-ende (firmaindtægt, markedsandel), mens præstationsmålinger er som et teams egne SLO'er — de ting, det teams designbeslutninger faktisk flytter. Et dashboard, der rapporterer begge uden at mærke, hvilken er hvilken, inviterer netop den fejltilskrivning RBA blev bygget til at forhindre: en vagtingeniør, der bliver beskyldt for en måling, et afhængighedsteam kontrollerer. Når man bestiller eller bygger rapporteringsredskaber for resultatkontrakter, byg »hvor meget/hvor godt/bedre stillet«-triaden som førsteklasse, separat-filtrerbare felter snarere end en enkelt blandet KPI — det er samme disciplin som at skille ledende og laggende indikatorer i [KPI'er i den offentlige sektor](../kpier-i-den-offentlige-sektor/). RBA er også ansvarlighedslogikken under [betaling-efter-resultater og sociale virkningsobligationer](../betaling-efter-resultater-og-sociale-virkningsobligationer/): en PbR-kontrakt kan kun fair betale på »bedre stillet«-præstationsmålingen, aldrig på befolkningsindikatoren, med undtagelse af hvor interventionen genuint er den dominerende driver af den.

## Faldgruber

- **At betale eller straffe et program mod en befolkningsindikator, det ikke kan kontrollere.** Dette er den enkelte fejl RBA eksisterer for at forhindre; spor altid, om programmet er en stor eller lille bidragyder til befolkningsresultatet, før konsekvenser knyttes til det.
- **At rapportere »hvor meget« som var det »bedre stillet«.** Aktivitetstællinger (klienter set) er de letteste data at indsamle og de mindst informative; insister på, »er nogen bedre stillet«-spørgsmålet besvares med rigtige resultatdata, ideelt mod en kontrafaktual (se [kontrafaktisk analyse](../kontrafaktisk-analyse/)).
- **At behandle RBA-indikatorer som faste for altid.** Friedmans metode er eksplicit iterativ — en »data, historie, hvad fungerer, handlingsplan«-cyklus — ikke en enkeltstående scorecard-designøvelse.
- **Ingen sammenligningsgruppe for »bedre stillet«.** En før/efter-ændring uden en kontrafaktual sammenblander programeffekt med den tendens, befolkningen ville have vist alligevel.

## Kilder

- Mark Friedman, *Trying Hard Is Not Good Enough: How to Produce Measurable Improvements for
  Customers and Communities*, Trafford Publishing, 2005.
- Clear Impact, »What is Results-Based Accountability?«
  <https://clearimpact.com/results-based-accountability/>
