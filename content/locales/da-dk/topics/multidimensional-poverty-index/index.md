# Multidimensional Poverty Index (MPI)

MPI måler fattigdom som overlappende afsavn, som en person oplever på samme tid – i sundhed, uddannelse
og levestandard – i stedet for alene som en indkomst under en grænse. Det blev udviklet af Oxford Poverty
and Human Development Initiative (OPHI) med Sabina Alkire og James Foster og er blevet offentliggjort
sammen med UNDP i hver Human Development Report siden 2010 ved siden af
[Human Development Index](../human-development-index/).

## Hvorfor det er vigtigt

Indkomstbaserede fattigdomsgrænser overser mennesker, der har nok kontantindkomst, men mangler rent vand
eller skolegang eller har mistet et barn – og de overser, at afsavn klumper sig sammen: en husstand uden
elektricitet har uforholdsmæssigt stor sandsynlighed for også at mangle sanitet og have et underernæret
barn. Alkire-Foster-metoden, som MPI er bygget på, tæller hver persons afsavn på tværs af ti indikatorer
grupperet i tre ligevægtede dimensioner – sundhed, uddannelse og levestandard – og klassificerer kun en
person som "MPI-fattig", hvis vedkommendes vægtede afsavnsscore krydser en fast tærskel, og indfanger
dermed et overlap, som en række separate statistikker for enkeltindikatorer ikke kan. OPHI offentliggør
den fulde metode og data for landene på <https://ophi.org.uk/multidimensional-poverty-index/>; det globale
MPI, som OPHI vedligeholder sammen med UNDP, dækker nu over 110 lande. For software bygget til
programmer mod fattigdom – kontantoverførsler, visitering i socialforsorgen, målretning af bistand – er
MPI's indikatorsæt ofte det nærmeste, man kommer et standardiseret skema for afsavn, der allerede er
valideret på tværs af snesevis af nationale statistikkontorer.

## Matematikken

```
10 indikatorer, 3 dimensioner, hver dimension vægtet 1/3:

Sundhed (1/3):           ernæring (1/6), børnedødelighed (1/6)
Uddannelse (1/3):        antal skoleår (1/6), skolegang (1/6)
Levestandard (1/3):      brændsel til madlavning, sanitet, drikkevand,
                         elektricitet, bolig, aktiver (1/18 hver)

afsavnsscore (c) = summen af vægtene for de indikatorer, en person har afsavn i

en person er "MPI-fattig", hvis c ≥ 1/3 (fattigdomsgrænsen, k = 33 %)

H (andel fattige)  = antal MPI-fattige / samlet befolkning
A (intensitet)     = gennemsnitlig afsavnsscore blandt de MPI-fattige alene

MPI = H × A
```

Fordi MPI ganger *andelen*, der er fattige, med *hvor* fattige de er, kan to regioner med samme andel
fattige have meget forskellige MPI-scorer, hvis afsavnene er mere alvorlige i den ene – den samme logik om
"ingen substitution mellem dimensioner" som bag HDI's geometriske gennemsnit.

## Regneeksempel

**National undersøgelse af 1.000 personer**: 350 identificeres som multidimensionelt fattige
(afsavnsscore ≥ 33 %). Blandt netop disse 350 fattige personer er den gennemsnitlige afsavnsscore 45 %.

```
H = 350 / 1000                = 0,350
A = 0,45
MPI = H × A = 0,350 × 0,45    = 0,1575
```

**Sammenligning af to distrikter med samme andel fattige**: distrikt A har H = 0,30 og A = 0,40 (mange
fattige, moderat afsavn); distrikt B har H = 0,30 og A = 0,60 (samme antal fattige, men mere alvorligt
afsavn – mangler elektricitet *og* sanitet *og* skolegang på samme tid).

```
MPI_A = 0,30 × 0,40 = 0,120
MPI_B = 0,30 × 0,60 = 0,180
```

Samme andel fattige, 50 % højere MPI i distrikt B – et målretningssystem baseret alene på andelen af
fattige ville rangordne de to distrikter ens og overse, at distrikt B har brug for en dybere indsats.

## Sammenhængen med softwareudvikling

- Systemer til sagsbehandling og berettigelse i sociale programmer gemmer ofte allerede flere af de ti
  indikatorer (bolig, skolegang, sundhedsmarkører) i separate siloer; Alkire-Fosters tællemetode er et
  færdigt skema til at kombinere dem til én afsavnsscore i stedet for at bygge en skræddersyet
  scoringsmodel fra bunden.
- Opdelingen i andel og intensitet (H × A) er et generelt nyttigt mønster for ethvert dashboard, der
  rapporterer "hvor mange er berørt" ved siden af "hvor hårdt" – at koge begge ned til ét tal, som rå
  forekomststatistik gør, skjuler netop det tilfælde, der har brug for flest ressourcer.
- Dashboards med indikatorer i MPI-stil passer naturligt sammen med rapportering af
  [omkostning pr. modtager](../omkostning-pr-modtager/) for programmer mod fattigdom: omkostning pr. point
  reduktion i MPI er en forsvarlig enhed til at sammenligne meget forskellige indsatser
  (kontantoverførsel mod saniteringsinfrastruktur).

## Faldgruber

- **At behandle de ti indikatorer som universelle** – OPHI's globale MPI-indikatorer er kalibreret til
  sammenlignelighed på tværs af lande; nationale MPI'er (mange lande, heriblandt flere i Sydasien og
  Afrika, offentliggør deres egne) tilpasser indikatorer og vægte til den lokale kontekst, og de to kan
  ikke sammenlignes direkte.
- **Kun at rapportere H** – andelen af fattige ser helt bort fra intensiteten; rapportér eller beregn
  altid A ved siden af, eller selve MPI.
- **At antage, at MPI-fattige og indkomstfattige er den samme gruppe** – OPHI's egne landeoversigter
  viser typisk kun et delvist overlap mellem de to; et program, der kun sigter mod de indkomstfattige,
  vil systematisk overse en betydelig andel af de multidimensionelt fattige.

## Kilder

- Oxford Poverty and Human Development Initiative. "Multidimensional Poverty Index."
  <https://ophi.org.uk/multidimensional-poverty-index/>
- Alkire S, Foster J. "Counting and Multidimensional Poverty Measurement." Journal of Public
  Economics, 2011.
- UNDP & OPHI. "Global Multidimensional Poverty Index" (årlig rapport).
