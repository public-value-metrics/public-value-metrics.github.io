# Valuta for pengene (VFM)

Valuta for pengene er den britiske offentlige sektors formelle test af, om udgifterne opnår den bedst
mulige balance mellem omkostning og gevinst. HM Treasurys Green Book indrammer den gennem tre "E'er" –
economy (sparsommelighed), efficiency (produktivitet) og effectiveness (effektivitet) – mens lighed (equity) i
stigende grad fremføres som et omstridt fjerde. Enhver business case i den offentlige sektor, der klarer en
kritisk granskning, skal besvare alle tre udtrykkeligt, ikke blot påstå, at udgiften er "det værd".

## Hvorfor det er vigtigt

VFM er ikke et synonym for "billigt". Green Book (HM Treasury, 2022-udgaven) siger udtrykkeligt, at det at
købe den billigste mulighed (sparsommelighed) uden at tjekke, at den giver de tilsigtede resultater
(effektivitet), er en almindelig og dyr fejl – et indkøb, der sparer 10 % på enhedsomkostningen, men leverer
40 % mindre effekt, er dårligere valuta, ikke bedre. Rammen med de tre E'er tvinger en business case til at
skelne mellem tre reelt forskellige typer fejl: at betale for meget for input, at spilde input i omsætningen
til output og at frembringe output, der ikke omsættes til resultater, som nogen ønskede. Den britiske stats
udgiftskontrol – finansministeriets godkendelsespunkter, National Audit Offices (NAO) undersøgelser af
valuta for pengene og ministeriernes vurderinger fra den regnskabsansvarlige embedsmand – er bygget op
omkring denne tredelte test, så en teknisk business case, der kun behandler omkostningen (sparsommelighed),
vil ikke klare granskningen, selv om teknologien er sund.

Det "fjerde E", lighed, er omstridt, netop fordi det kan komme i konflikt med de tre andre: den mest
produktive måde at levere en tjeneste nationalt på er sjældent den mest retfærdige, da en koncentration af
leverancen dér, hvor borgerne er billigst at nå, ofte betyder, at de sværest tilgængelige betjenes for
dårligt. Revisionen af Green Book i 2020 reagerede på kritik (bl.a. fra finansudvalget i Underhuset i 2020 og
IPPR North) af, at rene cost-benefit-forholdstal systematisk favoriserede allerede velstående regioner, ved
at kræve, at vurderinger udtrykkeligt behandler fordelingsvirkningerne – se
[fordelingsvægtning](../fordelingsvægtning/).

## Matematikken

VFM er ikke et enkelt forholdstal, men en tredelt (eller firedelt) diagnose, der anvendes i rækkefølge:

```
Sparsommelighed: Købes input til den lavest rimelige omkostning for den
                 krævede kvalitet?  (£ pr. enhed input)

Produktivitet:   Hvor godt omsættes input til output?
                 (output / input, fx sager behandlet pr. sagsbehandlertime)

Effektivitet:    Frembringer output faktisk de tilsigtede resultater?
                 (opnåede resultater / tilsigtede resultater)

[Lighed]:        Fordeles omkostninger og gevinster retfærdigt i
                 befolkningen, eller koncentreres de hos dem, der har mindst brug for dem?
```

En VFM-fejl kan opstå på hvert trin uafhængigt: sparsommeligt indkøb med uproduktiv leverance; produktiv
leverance af det forkerte output; effektive resultater købt til en for høj pris. Se
[nøgletal i den offentlige sektor](../nøgletal-i-den-offentlige-sektor/) for, hvordan de omsættes til målbare indikatorer,
og [omkostningseffektivitetsanalyse i den offentlige sektor](../omkostningseffektivitetsanalyse-i-den-offentlige-sektor/)
for den formelle sammenligningsmetode.

## Regneeksempel

**Kommunalt kontaktcenter**: en kommune sammenligner to muligheder for et nyt sagsbehandlingssystem.

- *Mulighed A*: licens til £600.000 (den billigste), men medarbejderne bruger stadig i gennemsnit 22
  minutter pr. sag, fordi arbejdsgangen kræver manuel genindtastning mellem systemer – produktiviteten er
  dårlig.
- *Mulighed B*: licens til £900.000, integreret arbejdsgang, medarbejderne bruger i gennemsnit 9 minutter
  pr. sag.

Sparsommelighed alene favoriserer A (£300.000 billigere). Men ved 40.000 sager om året koster A
40.000 × 22/60 = 14.667 personaletimer; B koster 40.000 × 9/60 = 6.000 personaletimer. Med en fuld
personaleomkostning på £28/time koster A £410.667/år i personaletid mod B's £168.000/år – en
produktivitetsforskel på £242.667/år, der opsluger den forudgående forskel i sparsommelighed på £300.000
inden for 14 måneder. VFM favoriserer B, når produktiviteten medregnes, ikke A.

**Tilskud til en velgørende organisation**: en bevillingsgiver sammenligner et tilskud på £50.000, der
opnår 200 vellykkede jobplaceringer (£250/placering – tilsyneladende fremragende sparsommelighed), med et
tilskud på £120.000, der opnår 350 placeringer, som holder i mere end 12 måneder, mod det første tilskuds
placeringer, hvoraf halvdelen ophører inden for 3 måneder. Effektiviteten – holdbare resultater – vender den
tilsyneladende VFM-rangorden: den reelle omkostning pr. *holdbar* placering er £250 ÷ 0,5 = £500 for det
første tilskud mod £120.000/350 ≈ £343 for det andet.

## Sammenhængen med softwareudvikling

VFM giver udviklingsteams en disciplin til at formulere business cases for teknologi, sådan som økonomi- og
revisionsfunktionerne faktisk vil læse dem:

- Angiv sparsommelighed, produktivitet og effektivitet som separate linjer i en business case, ikke ét
  sammenblandet "værdi"-tal – en bedømmer, der er oplært i Green Book, vil bede om netop den opdeling.
- Pas på med at optimere indkøbsomkostningen (sparsommelighed) på bekostning af integration og
  produktivitet i arbejdsgangen, en meget almindelig falsk besparelse i offentlig it (se
  [samlede ejeromkostninger for offentlig it](../samlede-ejeromkostninger-for-offentlig-it/) og
  [udvikle eller købe i den offentlige sektor](../udvikle-eller-købe-i-den-offentlige-sektor/)).
- Effektivitet kræver resultatdata, ikke kun optællinger af output – forbind leverancemålene med
  [resultater versus output](../resultater-versus-output/) og med reel evaluering via
  [kontrafaktisk analyse](../kontrafaktisk-analyse/) i stedet for at antage, at output medfører resultater.
- Når et system betjener regioner eller befolkningsgrupper ujævnt, er spørgsmålet om lighed en legitim
  VFM-indvending, ikke en separat "rar at have" – se [digital inklusion](../digital-inklusion/).

## Faldgruber

- **At sætte lighedstegn mellem VFM og laveste pris.** Sparsommelighed er en tredjedel (eller en fjerdedel)
  af testen; Green Book advarer udtrykkeligt mod indkøbsregler om "laveste omkostning", der ser bort fra
  produktivitet og effektivitet.
- **At måle output og kalde det resultater.** Gennemløb af sager (produktivitet) er ikke det samme som sager
  løst godt (effektivitet); se [resultater versus output](../resultater-versus-output/).
- **At behandle lighed som valgfri.** Siden Green Books opdatering i 2020 skal fordelingsvirkningen vurderes
  sammen med de traditionelle tre E'er, ikke skrues på bagefter; at eftermontere den, når en business case er
  godkendt, er langt sværere end at tage den med fra starten.
- **At sammenligne muligheder med forskellige mængder uden normalisering.** En VFM-sammenligning pr. enhed
  mellem muligheder, der betjener forskellige befolkninger, skal kontrollere for skala, ellers er
  produktivitetssammenligningen meningsløs.

## Kilder

- HM Treasury, "The Green Book: Central Government Guidance on Appraisal and Evaluation" (2022
  edition). <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- National Audit Office, "Framework to review programmes and projects" and VFM study methodology.
  <https://www.nao.org.uk/>
- HM Treasury, "The Magenta Book: Central Government Guidance on Evaluation" (2020).
  <https://www.gov.uk/government/publications/the-magenta-book>
- IPPR North, "Transport Infrastructure Investment: Determining Value for Money" (evidens til
  finansudvalgets gennemgang i 2020 af Green Books regionale skævhed).
