# Scorecard for offentlig værdi

Scorecardet for offentlig værdi tilpasser Robert Kaplan og David Nortons balanced scorecard fra 1992 – bygget
til virksomheder, der optimerer overskud på tværs af perspektiverne økonomi, kunder, interne processer samt
læring og vækst – til organisationer, hvis bundlinje er et formål, ikke en avance. Det tvinger en offentlig
myndighed til at rapportere sin præstation på flere uafhængige dimensioner på én gang i stedet for at
koge alt ned til ét tal, der skjuler afvejningerne.

## Hvorfor det er vigtigt

Kaplan og Nortons oprindelige argument i Harvard Business Review var, at et enkelt økonomisk mål er en
bagudrettet indikator, der intet fortæller om, *hvorfor* præstationen vil ændre sig i næste kvartal. I den
private sektor var løsningen fire sammenhængende perspektiver. I den offentlige sektor leverer Mark Moores
"strategiske trekant" (fra *Creating Public Value*, 1995) den tilsvarende struktur: en tjeneste skal på én
gang levere **offentlig værdi** (formålets resultat), opretholde **legitimitet og opbakning** (politisk og
folkelig støtte) og være **driftsmæssigt mulig** (kunne leveres med de ressourcer og den kapacitet, der
faktisk er til rådighed). Paul Nivens *Balanced Scorecard: Step-by-Step for Government and Nonprofit
Agencies* (2003) er praktikerens manual til at oversætte Kaplan og Nortons fire kasser til denne trekant –
typisk ved at omdøbe "økonomi" til "forvaltning af ressourcer", sætte "formål" øverst i stedet for
"aktionærværdi" nederst og behandle kunde- og interessentperspektiverne som ligeværdige i stedet for
underordnet overskuddet. Grunden til, at det betyder noget for et leveranceteam, er, at en offentlig digital
tjeneste, der kun vurderes på et økonomisk mål eller et effektivitetsmål (fx omkostning pr. transaktion),
systematisk vil underinvestere i de dimensioner for legitimitet og resultater, som det økonomiske mål ikke
kan se.

## Matematikken

Scorecardet for offentlig værdi er en ramme, ikke en formel, men strukturen ligger fast og er værd at
gengive præcist:

```
Perspektiv            Spørgsmål i den offentlige sektor         Eksempel på indikator
--------------------------------------------------------------------------------
Formål / resultater   Opnår vi den offentlige værdi, vi          Resultatmål for befolkningen
                       findes for at skabe?                     (se resultater versus output)
Forvaltning af        Bruger vi offentlige midler effektivt      Omkostning pr. resultat,
  ressourcer           og inden for de bevilgede rammer?         budgetafvigelse
Kunde / bruger        Kan brugere og borgere få adgang til       Gennemførelsesrate, tilfredshed
                       og gavn af tjenesten?
Legitimitet /         Bakker politiske principaler, tilsyns-    Tillidsmål, revisionsfund,
  opbakning            organer og offentligheden stadig op?     klager givet medhold
Interne processer /   Har vi kapaciteten og processerne til     Personaleomsætning, gennemløbstid,
  læring               at blive ved med at forbedre os?          puklens alder

Et forsvarligt scorecard rapporterer 3–5 indikatorer pr. perspektiv, valgt så
intet enkelt perspektiv kan manipuleres, uden at skaden viser sig i et andet.
```

## Regneeksempel

**Kommunal voksenafdeling på socialområdet**: et scorecard for en rehabiliteringsindsats (kortvarig støtte
til at hjælpe folk med at genvinde selvstændighed efter et hospitalsophold) rapporterer:

```
Formål:        68 % af brugerne har ikke længere brug for løbende hjælp efter 6 uger (mål 65 %)
Forvaltning:   omkostning pr. gennemført rehabiliteringsforløb = £1.850 (budgetforudsætning £2.000)
Kunde:         brugertilfredshed 82 %, gennemsnitlig ventetid før start 4,1 dage
Legitimitet:   3 klager givet medhold pr. 1.000 forløb; tilsynsrådet for beskyttelse af
               voksne vurderer indsatsen som "god"
Proces:        andel ubesatte stillinger 14 %, gennemsnitlig sagsmængde 23 (forsvarligt loft: 25)
```

Læst isoleret ligner tallene for formål og forvaltning en ligetil succeshistorie: under budget og over
resultatmålet. Læst sammen med procesrækken viser andelen af ubesatte stillinger på 14 % over for et loft
for sagsmængden på 25, at det gode resultat købes ved at køre tæt på uforsvarlige bemandingsniveauer – en
advarsel, som formålstallet alene aldrig ville vise, og netop den fejl, som et nøgletal med kun ét
perspektiv (se [nøgletal i den offentlige sektor](../nøgletal-i-den-offentlige-sektor/)) indbyder til.

## Sammenhængen med softwareudvikling

For et team, der bygger et internt eller offentligt dashboard, er scorecardet et direkte argument mod en
enkelt widget med en "sundhedsscore": byg ét panel pr. perspektiv, og modstå pres fra produktsiden for at
sammenfatte dem i et trafiklys, fordi sammenfatningen netop er der, hvor informationen om afvejningerne
ødelægges. Det passer også direkte på produktteams OKR-strukturer: et OKR for formål uden et parret OKR
for forvaltning eller proces genskaber den fejl med ét enkelt mål, som Kaplan og Norton skrev imod i 1992.
Se [offentlig værdi](../offentlig-værdi/) for Moores underliggende teori om, hvad kassen "formål" faktisk bør
indeholde, og [målinger af tillid og legitimitet](../målinger-af-tillid-og-legitimitet/) for, hvordan
legitimitetsperspektivet fyldes med reelle indikatorer med kilder i stedet for en stedfortræder, som ingen
kan forsvare.

## Faldgruber

- **At koge scorecardet ned til én score**: at tage gennemsnittet af fire perspektiver til ét tal
  genindfører netop det problem – en dårlig legitimitetsscore skjult af en god forvaltningsscore – som
  scorecardet findes for at forhindre.
- **At kopiere den private sektors "økonomiske" perspektiv uændret**: en offentlig myndigheds
  forvaltningsperspektiv handler om at holde sig inden for bevilgede, ofte øremærkede, budgetter, ikke om
  at maksimere indtægter – Nivens omdøbning er ikke kosmetisk.
- **At vælge indikatorer, som det team, der ejer scorecardet, ensidigt kan flytte**: en indikator for
  legitimitet hentet fra det samme team, den bedømmer (fx selvrapporteret klagebehandling), er ikke
  uafhængig evidens.
- **At bygge scorecardet én gang og aldrig revidere vægte eller indikatorer**: Kaplan og Norton tænkte på
  en årlig strategigennemgang; et scorecard, der er frosset i årevis, glider væk fra det formål, det blev
  bygget til at følge.

## Kilder

- Robert S. Kaplan and David P. Norton, "The Balanced Scorecard: Measures That Drive Performance,"
  *Harvard Business Review*, January–February 1992.
- Paul R. Niven, *Balanced Scorecard: Step-by-Step for Government and Nonprofit Agencies*, Wiley,
  2003.
- Mark H. Moore, *Creating Public Value: Strategic Management in Government*, Harvard University
  Press, 1995.
