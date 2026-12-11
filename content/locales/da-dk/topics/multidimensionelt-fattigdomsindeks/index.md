# Multidimensionelt fattigdomsindeks (MPI)

MPI måler fattigdom som overlappende deprivationer, en person oplever samtidigt — i sundhed, uddannelse, og levestandarder — snarere end som indkomst alene faldende under en linje. Det blev udviklet af Oxford Poverty and Human Development Initiative (OPHI) med Sabina Alkire og James Foster, og er blevet offentliggjort sammen med UNDP i hver Human Development Report siden 2010, sammen med [Human Development Index](../indeks-for-menneskelig-udvikling/).

## Hvorfor det betyder noget

Indkomstfattigdoms-linjer misser mennesker, der har nok kontant-indkomst men mangler rent vand, skolegang, eller overlever et barns død — og de misser faktaen, at deprivationer klyngesamler: en husholdning uden elektricitet er disproportionalt sandsynlig også at mangle sanitation og have et underernæret barn. Alkire-Foster-metoden, som MPI er bygget på, tæller hver persons deprivationer over ti indikatorer grupperet ind i tre lige-vægtede dimensioner — sundhed, uddannelse, levestandarder — og klasseficerer kun nogen som »MPI-fattig,« hvis deres vægtede deprivations-score krydser en fast tærskel, og fanger overlap, et sæt separate enkelt-indikator-statistikker ikke kan. OPHI offentliggør den fulde metodologi og lande-data på <https://ophi.org.uk/multidimensional-poverty-index/>; den globale MPI, den vedligeholder sammen med UNDP, dækker nu over 110 lande. For software bygget for anti-fattigdom-programmer — kontant-overførsler, socialomsorgs-triage, hjælp-målretning — er MPIs indikator-sæt ofte det nærmeste til en standardiseret deprivations-skema allerede valideret over dusinvis af nationale statistikkontorer.

## Beregningen

```
10 indikatorer, 3 dimensioner, hver dimension vægtet 1/3:

Sundhed (1/3):            ernæring (1/6), børnedødelighed (1/6)
Uddannelse (1/3):          år i skolegang (1/6), skolefremmøde
                          (1/6)
Levestandarder (1/3):      madlavnings-brændstof, sanitation,
                          drikkevand, elektricitet, bolig,
                          aktiver (1/18 hver)

Deprivationsscore (c) = sum af vægte af indikatorer, en person
                        er deprivet i

person er "MPI-fattig", hvis c ≥ 1/3 (fattigdoms-afskæringen,
k = 33%)

H (hovedtælling-rate)  = antal MPI-fattige / samlet befolkning
A (intensitet)          = gennemsnitlig deprivations-score
                         blandt de MPI-fattige alene

MPI = H × A
```

Fordi MPI multiplicerer *andelen*, der er fattige, med *hvor* fattige de er, kan to regioner med samme hovedtælling-rate have meget forskellige MPI-scores, hvis deprivationer er mere alvorlige i en — samme »ingen substitution over dimensioner«-logik bag HDIs geometriske gennemsnit.

## Gennemregnet eksempel

**National undersøgelse af 1.000 mennesker**: 350 identificeres som multidimensionalt fattige (deprivations-score ≥ 33 %). Blandt netop de 350 fattige individer er den gennemsnitlige deprivations-score 45 %.

```
H = 350 / 1000                = 0,350
A = 0,45
MPI = H × A = 0,350 × 0,45    = 0,1575
```

**At sammenligne to distrikter med lige hovedtælling**: Distrikt A har H = 0,30 og A = 0,40 (mange fattige, moderat deprivede); Distrikt B har H = 0,30 og A = 0,60 (samme antal fattige, men mere alvorligt deprivede — manglende elektricitet *og* sanitation *og* skolefremmøde samtidigt).

```
MPI_A = 0,30 × 0,40 = 0,120
MPI_B = 0,30 × 0,60 = 0,180
```

Samme hovedtælling-rate, 50 % højere MPI i Distrikt B — et målrettessystem baseret på hovedtælling-fattigdom alene ville rangordne de to distrikter identisk og misse, at Distrikt B behøver dybere intervention.

## Forbindelse til softwareudvikling

- Sagsstyrings- og berettigelsessystemer for sociale programmer lagrer ofte allerede flere af de ti indikatorer (bolig, skolefremmøde, sundhedsmarkører) i separate siloer; Alkire-Foster-tællingsmetoden er et klargjort skema for at kombinere dem til en deprivations-score i stedet for at bygge en skræddersyet scoringsmodel fra bunden.
- Hovedtælling-/intensitets-opdelingen (H × A) er et generelt nyttigt mønster for ethvert dashboard, der rapporterer »hvor mange er påvirket« sammen med »hvor dårligt« — at kollapse begge til et tal, som rå prævalens-statistikker gør, skjuler netop den sag, der behøver mest ressource.
- MPI-stil-indikator-dashboards kobles naturligt med [kostpris pr. modtager](../kostpris-pr-modtager/)-rapportering for anti-fattigdom-programmer: kostpris pr. point af MPI-reduktion er en forsvarlig enhed for at sammenligne meget forskellige interventioner (kontant-overførsel vs. sanitations-infrastruktur).

## Faldgruber

- **At behandle de ti indikatorer som universelle.** OPHIs globale MPI-indikatorer er kalibreret for tvær-land-sammenlignelighed; nationale MPI'er (mange lande, inklusive flere i Sydasien og Afrika, offentliggør deres egne) tilpasser indikatorer og vægte til lokal kontekst, og de to er ikke direkte sammenlignelige.
- **At rapportere H alene.** Hovedtælling-rate ignorerer intensitet helt; rapporter eller beregn altid A sammen med det, eller MPI selv.
- **At antage MPI-fattig og indkomst-fattig er samme befolkning.** OPHIs egne lande-briefer viser typisk kun partiel overlap mellem de to; et program, der kun målretter indkomst-fattige, vil systematisk misse en meningsfuld andel af de multidimensionalt fattige.

## Kilder

- Oxford Poverty and Human Development Initiative. »Multidimensional Poverty Index.«
  <https://ophi.org.uk/multidimensional-poverty-index/>
- Alkire S, Foster J. »Counting and Multidimensional Poverty Measurement.« Journal of Public
  Economics, 2011.
- UNDP & OPHI. »Global Multidimensional Poverty Index« (annual report).
