# Værdien af åbne data

Værdien af åbne data er problemet med at skønne over, hvad offentlige data er værd, når de ikke har nogen pris: de sælges ikke, så der er ingen indtægtslinje, og alligevel skaber det beviseligt økonomisk og social aktivitet længere nede i kæden at frigive dem (vejrdata, køreplaner, postnummergrænser, virksomhedsregistre). At værdisætte dem godt er vigtigt, fordi både "det er gratis at frigive" og "det er værdiløst" er forkert, og en softwareudvikler, der skal beslutte, om et API eller et datasæt skal åbnes, har brug for et bedre argument end nogen af dem.

## Hvorfor det er vigtigt

Det mest citerede skøn ovenfra kommer fra McKinsey Global Institutes rapport fra 2013, "Open data: Unlocking innovation and performance with liquid information", som anslog den potentielle årlige værdi af åbne data inden for syv områder – uddannelse, transport, forbrugsvarer, elektricitet, olie og gas, sundhed og forbrugerfinansiering – til $3.000–5.000 mia. om året globalt gennem mekanismer som øget gennemsigtighed, mere effektiv tilpasning af udbud til efterspørgsel og nye produkter og tjenester bygget på dataene. Tallet er et scenarieskøn, ikke et målt resultat, og det citeres rutinemæssigt forkert, som om det var indtægter, staten kunne indkassere direkte, mens værdien for det meste tilfalder tredjeparter – virksomheder, forskere, borgere – der bruger dataene, hvilket netop er pointen med at åbne dem i stedet for at sælge dem. Det britiske Open Data Institute, der blev grundlagt i 2012 af Sir Tim Berners-Lee og Sir Nigel Shadbolt, har siden opbygget en samling af mere detaljerede casestudier nedefra – sektor for sektor, datasæt for datasæt – som er langt mere nyttige til en reel business case end McKinseys overskriftstal, fordi de viser mekanismen bag værdiskabelsen, ikke kun dens samlede størrelse.

## Matematikken

Åbne data har ingen markedspris, så værdisætningsmetoder træder i stedet; tre tilgange går igen, og ingen af dem er tilstrækkelig alene:

```
1. Metoden med undgåede omkostninger / genanskaffelsesomkostning:
   værdi ≈ hvad brugerne ville have betalt for selv at frembringe eller
   licensere tilsvarende data – en nedre grænse, der ser bort fra værdi skabt
   af anvendelser, som den oprindelige producent aldrig forudså

2. Metoden med markedsanalogi / aktivitet længere nede i kæden:
   værdi ≈ indtægter eller besparelser skabt af virksomheder/tjenester bygget
   på dataene (fx navigationsapps bygget på åbne kort- og trafikdata) –
   indfanger reel økonomisk aktivitet, men er svær at tilskrive rent til
   selve frigivelsen af dataene (se additionalitet og dødvægt)

3. Metoden med betinget værdisætning / udtrykte præferencer:
   værdi ≈ hvad brugerne siger, de ville betale, eller den tid, de siger,
   det sparer dem – se værdisætning ud fra udtrykte præferencer for den
   generelle metode og dens bias

Ingen af dem giver et tal, der er lige så rent som en markedspris; troværdige
business cases for åbne data triangulerer på tværs af to eller flere og siger
udtrykkeligt, hvilken mekanisme der gør arbejdet.
```

## Regneeksempel

**Illustrativ frigivelse af nationale kort- og adressedata** (metode efter casestudier i ODI-stil, tal, der illustrerer den skala, sådanne studier typisk finder):

```
Skøn over undgåede omkostninger:
  Virksomheder, der ellers ville licensere tilsvarende data til adressematchning
  kommercielt, til en anslået gennemsnitlig licensomkostning på £4.000/år,
  på tværs af anslået 15.000 SMV'er, der nu bruger det gratis åbne datasæt
  = 15.000 × £4.000 = £60.000.000/år alene i undgåede licensomkostninger

Skøn over aktivitet længere nede i kæden (mere spekulativt, kræver et kontrafaktisk scenarie):
  Nye produkter til ruteplanlægning og logistik bygget på de åbne data, som
  ikke ville eksistere eller ville være væsentligt ringere uden dem –
  kræver en sammenligning med det kontrafaktiske scenarie, hvor dataene forblev
  lukkede eller kommercielt licenserede (kontrafaktisk analyse), fordi noget
  af aktiviteten ville finde sted alligevel på betalte data til en højere
  pris, hvilket er dødvægt i betydningen "værdi skabt ved at åbne dem"

En forsvarlig business case rapporterer tallet for undgåede omkostninger som
den solide nedre grænse og behandler tallet for aktivitet længere nede i kæden
som et scenarie for den øvre grænse, ikke som en kendsgerning.
```

## Sammenhængen med softwareudvikling

For udviklere er det praktiske spørgsmål om værdien af åbne data som regel snævrere end de nationale overskriftstal: øger det at åbne netop dette API eller datasæt (i stedet for at holde det bag en partneraftale) genbruget nok til at retfærdiggøre den løbende omkostning ved at dokumentere, versionere og supportere det som en offentlig grænseflade? Den vedligeholdelsesomkostning er reel og er modstykket til økonomien med at bygge én gang og genbruge ofte i [staten som platform](../staten-som-platform/) – de to emner er nære fætre, det ene om fælles kode og infrastruktur, det andet om fælles data. Enhver påstand om værdien af åbne data bør tjekkes mod [additionalitet og dødvægt](../additionalitet-og-dødvægt/), før den kommer ind i en business case: aktivitet, der ville være sket alligevel på kommercielt licenserede data, er ikke værdi, som *åbningen* skabte.

## Faldgruber

- **At citere McKinseys tal på $3.000–5.000 mia. som specifikt for Storbritannien eller som dette datasæts andel**: det er et globalt scenarieskøn for syv sektorer fra 2013 – at bruge det som en præcis multiplikator for et enkelt nationalt datasæt giver et forkert billede af, hvad tallet er.
- **Intet kontrafaktisk scenarie**: at tage æren for al økonomisk aktivitet længere nede i kæden, der er bygget på åbne data, uden at spørge, hvor meget af den ville være sket alligevel på betalte eller licenserede data til en højere pris (se [additionalitet og dødvægt](../additionalitet-og-dødvægt/) og [kontrafaktisk analyse](../kontrafaktisk-analyse/)).
- **At forveksle produktionsomkostning med skabt værdi**: et datasæt, der var dyrt at indsamle, er ikke automatisk værdifuldt at frigive, og et billigt er ikke automatisk af lav værdi – værdien følger brugen længere nede i kæden, ikke omkostningen længere oppe.
- **At overse den løbende vedligeholdelsesomkostning ved "åben"**: at offentliggøre et enkeltstående CSV-udtræk er ikke den samme forpligtelse som at drive et dokumenteret, versioneret og supporteret åbent API – at underfinansiere det sidste efter lanceringsmeddelelsen er en almindelig fejl.

## Kilder

- McKinsey Global Institute, "Open data: Unlocking innovation and performance with liquid information" (2013). <https://www.mckinsey.com/business-functions/mckinsey-digital/our-insights/open-data-unlocking-innovation-and-performance-with-liquid-information>
- Open Data Institute. <https://theodi.org/>
