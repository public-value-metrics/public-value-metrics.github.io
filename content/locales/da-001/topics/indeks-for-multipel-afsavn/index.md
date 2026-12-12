# Indeks for multipel afsavn (IMD)

IMD (Index of Multiple Deprivation) er det officielle mål for relativt afsavn i små områder i England og
rangordner hvert af landets 32.844 Lower-layer Super Output Areas (LSOA'er, hver med omkring 1.500
indbyggere) fra 1 (mest ramt af afsavn) til 32.844 (mindst ramt). Det udgives af det, der i dag er
Ministry of Housing, Communities and Local Government (MHCLG, tidligere MHCLG/DCLG), senest som English
Indices of Deprivation 2019, og det styrer direkte statens finansiering, prioriteringen i
folkesundhedsarbejdet og berettigelsen til snesevis af lokale ordninger.

## Hvorfor det er vigtigt

Afsavn er ikke én ting – et kvarter kan være indkomstfattigt, men trygt, eller have tilstrækkelig
indkomst, men lide under dårlige sundhedsresultater og dårlige boliger. IMD's forgængere (der går
tilbage til miljøministeriets indikatorer for afsavn i 1970'erne) udviklede sig til den nuværende model
med syv områder, netop fordi målretning efter én indikator (fx ledighed alene) rutinemæssigt overså
områder med andre former for afsavn. IMD 2019 kombinerer indkomst, beskæftigelse, uddannelse, sundhed,
kriminalitet, barrierer for bolig og service samt levemiljø til én samlet rangplacering pr. LSOA, hvor
hvert område er bygget af sin egen kurv af indikatorer og vægtet efter MHCLG's metode. Fordi det
fungerer på niveauet for små områder (LSOA) i stedet for kommuneniveau, afslører det lommer af afsavn,
der er skjult inde i ellers velstående distrikter – grunden til, at det er IMD og ikke kommunens
gennemsnitsindkomst, som NHS England, undervisningsministeriets elevpræmie (pupil premium) og snesevis
af kommunale finansieringsformler faktisk tager udgangspunkt i. Software, der afgør berettigelse,
prioriterer opsøgende arbejde eller rapporterer effekt efter område i England, bør behandle IMD-decil
eller -rang som et førsteklasses input, ikke en eftertanke – og hvor et program bevidst sigter mod de
mest ramte områder, bør vurderingen anvende [fordelingsvægtning](../fordelingsvægtning/), der er
konsistent med den målretning, i stedet for at værdisætte et pund gevinst ens, uanset hvor det lander.

## Matematikken

```
7 områder, vægtet:
  Indkomst                             22,5 %
  Beskæftigelse                        22,5 %
  Uddannelse, færdigheder og oplæring  13,5 %
  Sundhedsmæssigt afsavn og handicap   13,5 %
  Kriminalitet                          9,3 %
  Barrierer for bolig og service        9,3 %
  Levemiljø                             9,3 %

Hver områdescore: indikatorerne standardiseres (rangordnes og transformeres
mod en normalfordeling) og kombineres ved eksponentiel transformation, så
højt afsavn på én indikator ikke helt kan udlignes af lavt afsavn på andre
inden for samme område.

Samlet IMD-score (LSOA) = Σ (områdescore × områdevægt)
Rangordn LSOA'erne efter samlet score → 1 (mest ramt) til 32.844 (mindst ramt)
Deciler: rang ÷ 3.284 (ca.), decil 1 = de 10 % af LSOA'erne, der er mest ramt
```

## Regneeksempel

**Samlet score for en LSOA** med illustrative standardiserede områdescorer (0 = intet signal om afsavn,
højere = mere afsavn):

```
Indkomst              0,35 × 0,225 = 0,07875
Beskæftigelse         0,30 × 0,225 = 0,06750
Uddannelse            0,20 × 0,135 = 0,02700
Sundhed               0,15 × 0,135 = 0,02025
Kriminalitet          0,10 × 0,093 = 0,00930
Barrierer for bolig   0,05 × 0,093 = 0,00465
Levemiljø             0,08 × 0,093 = 0,00744

Samlet score = 0,07875 + 0,06750 + 0,02700 + 0,02025
             + 0,00930 + 0,00465 + 0,00744  = 0,21489
```

Den samlede score rangordnes derefter mod scorerne for alle 32.844 LSOA'er. Hvis den placerer LSOA'en på
rang 2.950, ligger den i decil 1 (2.950 ÷ 3.284 ≈ 0,9, dvs. blandt de 10 % af kvartererne i England, der
er mest ramt af afsavn) – hvilket for mange finansieringsformler er den tærskel, der udløser berettigelse,
uanset hvordan den omgivende kommune i gennemsnit scorer.

## Sammenhængen med softwareudvikling

- Enhver tjeneste, der geokoder brugere til postnummer eller LSOA, kan koble sig på MHCLG's
  offentliggjorte opslagstabel for IMD (en gratis, versioneret CSV-fil) og tilføje afsavnsdecil som
  kovariat – til målretning af opsøgende arbejde, prioritering af sagsmængde eller rapportering af
  resultater efter afsavnsbånd uden at indsamle nye personoplysninger.
- IMD-decil er et standardtjek for lighed i offentlige digitale tjenester: krydstabulering af brug,
  frafald eller tilfredshed efter IMD-decil afslører adgangshuller, som et samlet mål skjuler – se
  [digital inklusion](../digital-inklusion/) og [målinger af borgertilfredshed](../målinger-af-borgertilfredshed/).
- Fordi IMD-rang er relativ (den summerer altid til et fast sæt af placeringer i hele England), kan den
  ikke vise, om afsavnet nationalt stiger eller falder over tid – kun hvor områderne placerer sig i
  forhold til hinanden i den pågældende udgave; byg ikke dashboards for absolutte tendenser på rå
  IMD-rang alene.

## Faldgruber

- **At sammenligne IMD-placeringer på tværs af udgaver (2015 mod 2019) som en tidsserie** – de
  underliggende indikatorer, geografier og metoder ændrer sig alle mellem udgaverne; MHCLG fraråder
  udtrykkeligt at bruge ændrede placeringer som bevis for, at et område er blevet mere eller mindre ramt
  af afsavn.
- **At anvende IMD på LSOA-niveau på enkeltpersoner** – en LSOA i decil 1 rummer stadig husstande uden
  afsavn, og en LSOA i decil 10 rummer stadig husstande med afsavn; IMD beskriver områder, ikke
  mennesker, og at bruge det som indikator for den enkeltes berettigelse fejlklassificerer i begge
  retninger.
- **At overse detaljerne på områdeniveau til fordel for den samlede placering** – to LSOA'er med
  identiske samlede scorer kan have helt forskellige profiler på områderne (den ene præget af afsavn i
  sundhed, den anden af kriminalitet); en målretningsordning, der sigter mod ét problem, bør bruge den
  relevante områdescore, ikke den blandede samlede score.

## Kilder

- Ministry of Housing, Communities and Local Government. "English Indices of Deprivation 2019."
  <https://www.gov.uk/government/statistics/english-indices-of-deprivation-2019>
- MHCLG. "The English Indices of Deprivation 2019: Technical Report."
