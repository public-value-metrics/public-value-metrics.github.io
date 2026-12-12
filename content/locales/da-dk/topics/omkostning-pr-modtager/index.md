# Omkostning pr. modtager

Omkostning pr. modtager er programmets samlede omkostning divideret med antallet af unikke personer, der
har modtaget en ydelse – alle, der er blevet berørt, uanset om deres situation faktisk ændrede sig. Det er
det hurtigste effektivitetstal, en organisation kan frembringe, fordi "hvem betjente vi" næsten altid
allerede står i sagsbehandlingssystemet, mens "hvem fik hjælp" som regel ikke gør.

## Hvorfor det er vigtigt

Bevillingsgivere beder konstant om omkostning pr. modtager, og af forsvarlige grunde: tallet er
tilgængeligt med det samme, det kan sammenlignes på tværs af en portefølje af meget forskellige
programmer, og det er ærligt om rækkevidde på en måde, som påstande om resultater – der tager længere tid
at verificere og er lettere at overdrive – ikke er. Den britiske Charities SORP (Statement of Recommended
Practice), der styrer, hvordan velgørende organisationer rapporterer efter FRS 102, kræver, at
bestyrelsens årsberetning beskriver, hvad der er opnået i forhold til formålene, men de fleste mindre
organisationers interne regnskaber falder stadig tilbage på enhedsomkostninger baseret på rækkevidde,
fordi de er billige at frembringe og lette at revidere.

Faren er at behandle omkostning pr. modtager, som om den besvarede det spørgsmål, den ikke kan besvare:
om pengene virkede. Se [omkostning pr. resultat](../omkostning-pr-resultat/) for det mål, der faktisk besvarer
det, og [resultater versus output](../resultater-versus-output/) for den underliggende skelnen. Omkostning pr.
modtager er et legitimt mål til prioritering og rækkevidde – det fortæller en bevillingsgiver, hvor
langt pengene rækker – men en lav omkostning pr. modtager kan betyde enten reel effektivitet eller en
ydelse, der er så tynd, at den intet ændrer.

## Matematikken

```
Omkostning pr. modtager = Programmets samlede omkostning / Antal unikke betjente personer

Til sammenligning:
Omkostning pr. resultat = Programmets samlede omkostning / Antal personer, der opnår det definerede resultat

Omkostning pr. modtager er altid ≤ omkostning pr. resultat, fordi gruppen med resultater er en
delmængde (ofte en lille) af gruppen af modtagere.
```

## Regneeksempel

**Fødevarebank, samme år som eksemplet om omkostning pr. resultat**:

- Programmets samlede omkostning: £450.000
- Unikke husstande betjent (tre eller flere madpakker): 1.800

```
Omkostning pr. modtager = £450.000 / 1.800 = £250 pr. betjent husstand
```

Sammenlign de to mål side om side:

| Mål | Nævner | Resultat |
|---|---|---|
| Omkostning pr. modtager | 1.800 betjente husstande | £250 |
| Omkostning pr. resultat | 630 husstande, der opnår fødevaresikkerhed | £714 |

En bevillingsgiver, der kun ser £250, kunne konkludere, at det er en meget effektiv organisation. En
bevillingsgiver, der ser begge tal, kan stille det mere nyttige spørgsmål: er afstanden mellem
rækkevidde (1.800) og resultat (630) et hul i dataindsamlingen, et hul i designet eller et ærligt udtryk
for, hvor svært det er at opnå fødevaresikkerhed med fødevarehjælp alene?

**Velgørende organisation med jobtræning, illustrativt**: omkostning pr. modtager (tilmeldt) = £2.000;
omkostning pr. resultat (varig beskæftigelse efter 6 måneder) = £11.000, fordi kun 18 % af de tilmeldte
gennemfører programmet og finder varigt arbejde. At de to tal adskiller sig med en faktor fem, er
almindeligt overalt, hvor gennemførelses- eller holdbarhedsraterne er lave – en organisation med
jobtræning og en fødevarebank er strukturelt identiske på dette punkt.

## Sammenhængen med softwareudvikling

Omkostning pr. modtager er standardmålet i software til nonprofitorganisationer, fordi det er det mål,
der falder ud af en modtagerpost uden yderligere arbejde: opret en sag, registrér en ydelse, tæl rækker.
At bygge et system, der også understøtter omkostning pr. resultat, betyder, at man bevidst tilføjer en
anden førsteklasses enhed – en resultathændelse, dateret og defineret uafhængigt af ydelsesleveringen –
og modstår fristelsen til at lade "sag lukket" stå i stedet for "resultat opnået". Når man afgrænser en
platform til tilskudsforvaltning eller CRM, så spørg, hvilket af de to mål hvert dashboard faktisk viser,
og mærk det derefter; at blande dem sammen i én "effekt"-flise er en af de hyppigste årsager på
softwareniveau til faldgruberne nedenfor. Se [databaser over enhedsomkostninger](../databaser-over-enhedsomkostninger/)
for benchmarking af begge mål, når de først er mærket korrekt.

## Faldgruber

- **At præsentere omkostning pr. modtager som effekt.** Den måler rækkevidde, ikke forandring. Mærk
  dashboards og rapporter "omkostning pr. betjent person", ikke "omkostning pr. hjulpet person".
- **Dobbelttælling på tværs af programmer.** En person, der modtager både madpakker og gældsrådgivning
  fra samme organisation, er én modtager, ikke to, hvis nævneren skal beskrive unik rækkevidde; beslut og
  dokumentér, hvilken konvention der bruges.
- **At antage, at et lavere tal altid er bedre.** En åben frokostklub vil altid slå en intensiv
  sagsbehandlingsindsats på omkostning pr. modtager, fordi det koster mindre at berøre nogen let. Det
  siger intet om, hvilken der skaber mest varig forandring pr. pund.
- **At bytte nævner i stilhed mellem rapporter.** Et tal for omkostning pr. modtager, der i én
  årsberetning er opgjort mod "tilmeldte" og i den næste mod "gennemførte", kan ikke sammenlignes fra år
  til år; angiv nævneren hver gang.

## Kilder

- Charity Commission for England and Wales, guidance on charity reporting. <https://www.gov.uk/government/organizations/charity-commission>
- Charities SORP (FRS 102). <https://www.charitysorp.org/>
- New Philanthropy Capital (NPC), "Four Pillar Approach." <https://www.thinknpc.org/resource-hub/four-pillar-approach/>
