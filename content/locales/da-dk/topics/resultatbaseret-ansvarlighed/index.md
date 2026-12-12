# Resultatbaseret ansvarlighed (OBA)

Outcomes-Based Accountability, også kaldet Results-Based Accountability (RBA), er Mark Friedmans ramme for
at adskille to spørgsmål, som rapportering i den offentlige sektor sædvanligvis blander sammen: "har
befolkningen det godt?" (ansvarlighed for befolkningen) og "klarer netop dette program sig godt?"
(ansvarlighed for præstation). At blande de to sammen er ifølge Friedman den mest udbredte grund til, at
veldrevne programmer får skylden for tendenser i befolkningen, som de aldrig havde magt til at flytte.

## Hvorfor det er vigtigt

Friedman fremlagde rammen i *Trying Hard Is Not Good Enough* (2005) og argumenterede for, at det meste
offentlige rapportering enten drukner beslutningstagerne i statistik på befolkningsniveau, som ingen
enkelt myndighed styrer (andelen af teenagegraviditeter, ledighedsprocenten, forventet levetid), eller
drukner dem i optællinger af aktivitet på programniveau (betjente klienter, foretagne henvisninger), som
intet siger om, hvorvidt nogens liv blev bedre. RBA's bidrag er et lille, disciplineret ordforråd, der
holder de to adskilt: resultater for befolkningen (trivselstilstande for en hel befolkning, som "børn
fødes sunde") tilhører ingen enkelt myndighed og kræver, at mange partnere bevæger sig sammen;
præstationsmål (hvor godt et konkret program betjener sine konkrete klienter) tilhører én myndighed og
bør kun vurderes op mod det, den myndighed faktisk kan påvirke. Friedmans "tre præstationsspørgsmål" –
hvor meget gjorde vi, hvor godt gjorde vi det, og har nogen det bedre? – er i dag indarbejdet i amerikanske
delstaters og countyers kontrakter på det sociale område og, via det RBA-orienterede konsulentfirma og
værktøjssæt Clear Impact, bredt anvendt i kommunale indkøb i Storbritannien og Commonwealth-landene. Det
praktiske, der står på spil, er kontraktmæssigt: et boligprogram bør ikke miste sin finansiering, fordi
byens hjemløshed steg af makroøkonomiske årsager uden for dets rækkevidde, men det bør absolut miste den,
hvis dets egne klienter ikke får en bolig.

## Matematikken

```
Ansvarlighed for befolkningen (det "store billede", som et lokalsamfund, en region eller en nation deler):
  Resultat      – en trivselstilstand (fx "indbyggerne er økonomisk trygge")
  Indikator(er) – et mål for den tilstand (fx ledighedsprocent, husstandenes medianindkomst)
  → intet enkelt program ejer indikatoren; bevægelse kræver mange bidragydere

Ansvarlighed for præstation (det, ét program er ansvarligt for):
  Hvor meget gjorde vi?    – aktivitetens omfang (betjente klienter, leverede enheder)
  Hvor godt gjorde vi det? – kvalitet/effektivitet (% der gennemfører programmet, omkostning pr. klient)
  Har nogen det bedre?     – det resultat, der betyder noget (% i beskæftigelse 6 måneder efter
                              programmet, før/efter eller mod en sammenligningsgruppe)

Et program vurderes på det tredje præstationsspørgsmål, aldrig direkte på befolkningens
indikator, medmindre dets omfang og design plausibelt kunne flytte den alene.
```

## Regneeksempel

**Kommunalt finansieret program for beskæftigelsesstøtte**, 500 deltagere om året, udbudt af en kommune
under en præstationsramme i RBA-stil:

```
Indikator for befolkningen (kontekst, ikke programmets scorecard):
  Byens ledighed: 6,2 % (op fra 5,8 % året før, drevet af lukningen af en fabrik
  uden for programmets kontrol)

Præstationsmål (programmets egentlige ansvarlighed):
  Hvor meget:  500 deltagere tilmeldt (mål 480) – opfyldt
  Hvor godt:   78 % gennemførelse; omkostning pr. gennemfører = £340.000 / 390 gennemførere ≈ £872
  Det bedre:   af 390 gennemførere er 260 i varig beskæftigelse efter 6 måneder = 66,7 %
               mod 41 % i en matchet sammenligningsgruppe (se kontrafaktisk analyse)
```

Læst som ansvarlighed for befolkningen ser programmet ud til at fejle – byens ledighed steg på dets vagt.
Læst som RBA's ansvarlighed for præstation lykkes programmet: det nåede sit mål for omfang, holdt
kvaliteten stabil og skabte et beskæftigelsesresultat 25,7 procentpoint over en matchet
sammenligningsgruppe, mens befolkningens indikator bevægede sig af årsager (en fabrikslukning), der lå helt
uden for programmets kontrol.

## Sammenhængen med softwareudvikling

RBA svarer direkte til en velkendt skelnen i SRE: befolkningsindikatorer er som overordnede nordstjernemål
for forretningen, som intet enkelt udviklingsteam ejer fra ende til anden (virksomhedens omsætning,
markedsandel), mens præstationsmål er som et teams egne SLO'er – de ting, teamets designbeslutninger
faktisk flytter. Et dashboard, der viser begge uden at markere, hvad der er hvad, indbyder præcis til den
fejlagtige tilskrivning, RBA blev bygget for at forhindre: en vagthavende udvikler, der får skylden for et
mål, som et andet team, man er afhængig af, styrer. Når man bestiller eller bygger rapporteringsværktøjer
til resultatkontrakter, så byg treklangen "hvor meget / hvor godt / har nogen det bedre" som
førsteklasses felter, der kan filtreres hver for sig, i stedet for ét blandet nøgletal – det er samme
disciplin som at adskille førende og bagudrettede indikatorer i [nøgletal i den offentlige sektor](../nøgletal-i-den-offentlige-sektor/).
RBA er også ansvarlighedslogikken under [betaling efter resultater og sociale effektobligationer](../betaling-efter-resultater-og-sociale-effektobligationer/):
en kontrakt om betaling efter resultater kan kun retfærdigt betale for præstationsmålet "har nogen det
bedre", aldrig for befolkningens indikator, medmindre indsatsen reelt er den dominerende drivkraft bag den.

## Faldgruber

- **At betale eller straffe et program ud fra en befolkningsindikator, det ikke kan styre**: det er netop
  den fejl, RBA findes for at forhindre; undersøg altid, om programmet er en stor eller lille bidragyder
  til befolkningens resultat, før der knyttes konsekvenser til det.
- **At rapportere "hvor meget", som om det var "har nogen det bedre"**: optællinger af aktivitet (betjente
  klienter) er de letteste data at indsamle og de mindst informative; insistér på, at spørgsmålet "har
  nogen det bedre" besvares med reelle resultatdata, helst mod et kontrafaktisk scenarie (se
  [kontrafaktisk analyse](../kontrafaktisk-analyse/)).
- **At behandle RBA-indikatorerne som faste for altid**: Friedmans metode er udtrykkeligt iterativ – en
  cyklus af "data, fortælling, hvad virker, handlingsplan" – ikke en enkeltstående øvelse i at designe et
  scorecard.
- **Ingen sammenligningsgruppe for "det bedre"**: en før/efter-ændring uden kontrafaktisk scenarie blander
  programmets effekt sammen med den tendens, befolkningen ville have vist alligevel.

## Kilder

- Mark Friedman, *Trying Hard Is Not Good Enough: How to Produce Measurable Improvements for
  Customers and Communities*, Trafford Publishing, 2005.
- Clear Impact, "What is Results-Based Accountability?"
  <https://clearimpact.com/results-based-accountability/>
