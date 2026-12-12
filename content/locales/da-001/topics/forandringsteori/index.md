# Forandringsteori

En forandringsteori er en eksplicit årsagskæde, kortlagt baglæns fra et langsigtet mål til de
forudsætninger og aktiviteter, der skal være på plads, for at det kan nås, sammen med de antagelser, der
forbinder hvert led. Den bygges ved at begynde med det resultat, man ønsker, og gentagne gange spørge "hvad
skal være sandt umiddelbart før dette, for at det kan ske?", indtil man når aktiviteter, man faktisk kan
levere – hvilket er den modsatte retning af en [logikmodel](../logikmodel/), og derfor supplerer de to
hinanden i stedet for at kunne bytte plads.

## Hvorfor det er vigtigt

Metoden med baglæns kortlægning blev formaliseret af Center for Theory of Change og ActKnowledge på
grundlag af evaluatoren Carol Weiss' arbejde med at gøre programmers antagelser eksplicitte, så de kunne
testes i stedet for at blive taget for givet. Britisk evaluering af tilskud har optaget dette direkte: HM
Treasurys Magenta Book behandler en forandringsteori som udgangspunktet for ethvert evalueringsdesign, og
bevillingsgivere som National Lottery Community Fund kræver, at ansøgere formulerer en, før de vil
finansiere et forslag. Grunden til, at det betyder noget for en softwareudvikler, er, at en forandringsteori
er det dokument, der bør afgøre, hvad systemet skal måle – hvis årsagskæden siger, at "anvendelsen af
ydelser afhænger af, at ansøgerne får en personlig beregning", er det en påstand, der kan testes, og som
produktet kan instrumenteres til at underbygge eller afvise.

## Matematikken

En forandringsteori er strukturel snarere end numerisk. Hvert led bør bære både en antagelse og en
indikator, der kan vise, at antagelsen er forkert:

```
Langsigtet resultat (målet)
  ↑ forudsætning + antagelse + indikator
Mellemliggende resultat N
  ↑ forudsætning + antagelse + indikator
  ...
Mellemliggende resultat 1
  ↑ forudsætning + antagelse + indikator
Aktiviteter / indsatser
  ↑ afsatte ressourcer
Input
```

Strukturen indgår direkte i [effektevalueringsmetoder](../effektevalueringsmetoder/), som findes for at
teste, om antagelserne i hvert led faktisk holder, og i [kontrafaktisk analyse](../kontrafaktisk-analyse/),
som tester, om det langsigtede resultat ville være sket alligevel.

## Regneeksempel

**Kommune (forebyggelse af hjemløshed)**: det langsigtede resultat er varige lejemål efter 12 måneder for
husstande i risiko for udsættelse.

- Forudsætning: husstandene har en realistisk og overkommelig afdragsplan for restancer.
  Antagelse: planer forhandlet af en sagsbehandler er mere holdbare end retskendte.
  Indikator: % af planerne, der stadig er aktive efter 6 måneder.
- Forudsætning: husstandene søger de ydelser, de har ret til.
  Antagelse: en digital ydelsesberegner øger antallet af korrekte ansøgninger i forhold til papirblanketter.
  Indikator: andelen af korrekte ansøgninger før og efter udrulningen af værktøjet.
- Aktiviteter: visitation ved sagsbehandler, digital ydelsesberegner, forhandling om restancer.

I en pilotgruppe på 120 husstande holdt antagelsen om ydelsesberegneren for 102 husstande (85 %), som
efterfølgende søgte korrekt, dokumenteret af en efterfølgende procesevaluering – hvilket giver
programteamet evidens for netop det led i stedet for én samlet påstand fra ende til anden om forebygget
hjemløshed.

**Velgørende organisation (mentorordning for unge)**: det langsigtede resultat er færre bortvisninger fra
skolen. Baglæns kortlagte forudsætninger: bedre følelsesregulering → en tillidsfuld én-til-én-relation til
en mentor → stabil ugentlig kontakt over to semestre. Teorien gør det eksplicit, at hvis forudsætningen om
"stabil ugentlig kontakt" ikke opfyldes (fx på grund af udskiftning blandt mentorerne), forudsiger den, at
resultatet ikke vil følge – en påstand, der kan testes og falsificeres, ikke et håb.

## Sammenhængen med softwareudvikling

En forandringsteori bør forme et produkts datamodel, før der bygges et eneste dashboard: identificér, hvilke
led der har brug for en indikator, og instrumentér netop for dem i stedet for at falde tilbage på det, der er
lettest at logge. Den disciplinerer også samtaler om køreplanen – en funktion, der ikke svarer til noget led
i kæden, er ikke oplagt værd at bygge. Se [logikmodel](../logikmodel/) for den fremadrettede ansvarskæde,
der bygges, når teorien er aftalt, [socialt afkast af investeringer](../socialt-afkast-af-investeringer/) for en
metode, der afhænger af en forandringsteori til at afgrænse, hvilke resultater der skal værdisættes, og
[resultater versus output](../resultater-versus-output/) for den skelnen, som leddene med mellemliggende
resultater bygger på.

## Faldgruber

- **At forveksle den med en logikmodel.** En forandringsteori er kausal og forklarende (hvorfor vi tror, det
  virker); en logikmodel er sekventiel og beskrivende (hvad der sker i hvilken rækkefølge). Laver man kun den
  ene, mangler enten "hvorfor" eller ansvarssporet.
- **At lade antagelserne være underforståede.** Hele værdien ved baglæns kortlægning er at bringe
  antagelser, der kan testes, frem i lyset; en forandringsteori, der blot opstiller kasser og pile uden at
  navngive, hvad der kan gøre hvert led forkert, er pynt.
- **At bygge den én gang og lægge den på hylden.** En forandringsteori skrevet til en ansøgning om midler og
  aldrig taget op igen holder op med at være nyttig, i det øjeblik evidensen begynder at modsige et led.
- **At springe interessenternes input over.** En forandringsteori bygget udelukkende af bestillere uden input
  fra frontmedarbejdere eller modtagere har en tendens til at indeholde antagelser, som ingen af dem, der
  leverer tjenesten, faktisk tror på.

## Kilder

- Center for Theory of Change. <https://www.theoryofchange.org/>
- ActKnowledge. <https://www.actknowledge.org/>
- HM Treasury, Magenta Book (2020), Chapter 3. <https://www.gov.uk/government/publications/the-magenta-book>
- National Lottery Community Fund, theory of change guidance. <https://www.tnlcommunityfund.org.uk/>
