# Målinger af social kapital

Målinger af social kapital kvantificerer de netværk, den tillid og den borgerdeltagelse, der får
lokalsamfund og institutioner til at fungere effektivt – det "bindevæv", der ikke har nogen linje på nogen
balance, men som synligt mindsker omkostninger og friktion, når det er til stede, og synligt øger dem, når
det mangler. Den moderne forståelse stammer fra Robert Putnams "Bowling Alone" (2000), som skelnede mellem
samlende kapital (bonding, bånd inden for en ensartet gruppe) og brobyggende kapital (bridging, bånd på tværs
af forskellige grupper); det britiske Office for National Statistics har siden bygget et fast sæt
indikatorer til at følge den nationalt.

## Hvorfor det er vigtigt

Putnams centrale empiriske påstand – dokumenteret gennem faldende medlemskab af amerikanske foreninger,
kirkegang og fagforeningsdeltagelse i slutningen af det 20. århundrede – var, at social kapital forudsiger
resultater, som konventionel økonomi har svært ved at forklare: mindre kriminalitet, bedre trivsel for
børn, mere effektivt lokalstyre, hurtigere økonomisk genopretning efter chok. Samlende kapital (stærke bånd
inden for en tæt sammentømret gruppe) er god for gensidig støtte, men kan stivne til indelukkethed;
brobyggende kapital (svagere bånd på tværs af forskellige grupper) er det, der typisk hænger sammen med
adgang til muligheder, informationsstrøm og tillid til institutioner. ONS tog det så alvorligt, at det
byggede en national indikatorramme – serien "Social Capital in the UK"
(<https://www.ons.gov.uk/peoplepopulationandcommunity/wellbeing/bulletins/socialcapitalintheuk/latest>)
følger fire søjler: personlige relationer, støtte fra sociale netværk, borgerengagement samt tillid og
normer for samarbejde, hver bygget af etablerede spørgeskemaspørgsmål (Community Life Survey,
Understanding Society). For offentlige digitale tjenester er social kapital dobbelt relevant: den er både et
resultat, som nogle programmer forsøger at opbygge (finansiering af lokal modstandskraft, social
ordination), og et input, der afgør, hvor godt en tjeneste faktisk tages i brug – en tjeneste, der rulles ud
i et lokalsamfund med høj tillid og gode netværk, vil sprede sig ved mund-til-mund på en måde, som en
identisk tjeneste i et område med lav tillid ikke vil.

## Matematikken

```
ONS' ramme med fire søjler (indikatorer, illustrativt):

Personlige relationer:          % der har nogen at regne med i en krise
Støtte fra sociale netværk:     % der kunne låne penge af venner/familie, hvis det var nødvendigt
Borgerengagement:               % der har arbejdet frivilligt eller handlet som borger de seneste 12 måneder
Tillid og samarbejdsnormer:     % der er enige i, at "de fleste mennesker er til at stole på"

ONS offentliggør ingen samlet score – søjlerne rapporteres bevidst
hver for sig, fordi en sammenlægning til ét indeks ville skjule,
hvilken søjle der specifikt er svag.

Putnams opdeling i samlende og brobyggende kapital (en ramme, ikke en formel):
  samlende kapital ≈ tætheden af bånd inden for en homogen gruppe
  brobyggende kapital ≈ hyppighed/styrke af bånd på tværs af forskellige grupper
```

## Regneeksempel

**Øjebliksbillede af social kapital i et kvarter**: en undersøgelse af et lokalområde i stil med Community
Life Survey viser, at 78 % har nogen at regne med i en krise (personlige relationer), 61 % kunne låne penge,
hvis det var nødvendigt (netværksstøtte), 24 % har arbejdet frivilligt det seneste år (borgerengagement), og
41 % er enige i, at "de fleste mennesker er til at stole på" (tillid og normer) – mod nationale gennemsnit på
omkring henholdsvis 85 %, 70 %, 30 % og 45 % (illustrativt, kalibrér mod den aktuelle ONS-udgivelse).
Området ligger under på hver søjle, men skarpest på tillid (41 % mod 45 % nationalt, en forskel på 4 point) og
borgerengagement (24 % mod 30 %, en forskel på 6 point) – hvilket peger på borgerengagement, ikke tillid,
som det største relative underskud, der er værd at investere målrettet i (fx et program med tilskud til
lokalsamfundet), frem for et generisk initiativ for at "opbygge tillid".

**Samlende mod brobyggende kapital i tjenestedesign**: et beskæftigelsesprogram i et tæt sammentømret
lokalsamfund oplever, at henvisninger spreder sig hurtigt inden for lokalsamfundet (høj samlende kapital:
rygtet spreder sig på få dage), men at programmet har svært ved at nå beboere uden for netværket (lav
brobyggende kapital: anvendelsen uden for kernesamfundet er næsten nul efter flere måneder). Den løsning,
det peger på, er ikke "mere markedsføring", men bevidst at bygge brobyggende bånd – partnerskaber med
organisationer, der står *uden for* det eksisterende netværk – fordi samlende kapital alene ikke kan løse et
problem med brobyggende kapital.

## Sammenhængen med softwareudvikling

- Digitale platforme, der formidler gensidig hjælp, frivilligt arbejde eller tilskud til lokalsamfund (fx en
  tjeneste, der "forbinder lokalt"), bygger bogstaveligt talt infrastruktur for brobyggende kapital; deres
  succesmål bør være mangfoldigheden i de skabte forbindelser, ikke kun antallet af transaktioner – se
  [staten som platform](../staten-som-platform/) for det bredere mønster af infrastruktur, som andre
  bygger værdi oven på.
- Hvor et programs forandringsteori udtrykkeligt sigter mod social kapital som resultat (en pulje til lokal
  modstandskraft, en tjeneste for social ordination), bør dets [forandringsteori](../forandringsteori/) og
  [logikmodel](../logikmodel/) navngive den konkrete søjle (tillid, borgerengagement, netværksstøtte), det
  forventer at flytte, i stedet for et udifferentieret resultat om at "opbygge fællesskab", der ikke kan
  måles mod ONS' baseline.
- Indikatorer for social kapital er et nyttigt lighedsperspektiv ved siden af
  [indeks for multipel afsavn](../indeks-for-multipel-afsavn/): et område kan være indkomstfattigt, men
  socialt rigt, eller omvendt, og de to peger mod meget forskellige indsatser.

## Faldgruber

- **At koge ONS' fire søjler ned til én samlet score** – ONS gør bevidst ikke det; ét tal skjuler, hvilken
  søjle der driver en lav værdi, og et gennemsnit dækker over forskellen på et lokalsamfund med høj tillid,
  men lavt borgerengagement, og et, der er det omvendte.
- **At antage, at social kapital altid er godt** – tæt samlende kapital i en indelukket gruppe kan aktivt
  modarbejde udefrakommende institutioner (herunder offentlige tjenester); Putnams egen analyse behandler
  samlende og brobyggende kapital som forskellige goder med forskellige, nogle gange modstridende,
  virkninger.
- **At bruge spørgeskemabaserede mål for social kapital som driftsmål i realtid** – de underliggende
  undersøgelser (Community Life Survey, Understanding Society) gennemføres årligt eller sjældnere; behandl
  data om social kapital som en langsomt bevægende kontekstindikator, ikke noget, et tjenestedashboard kan
  opdatere ugentligt.

## Kilder

- Putnam RD. "Bowling Alone: The Collapse and Revival of American Community." Simon & Schuster,
  2000.
- ONS. "Social capital in the UK: bulletins."
  <https://www.ons.gov.uk/peoplepopulationandcommunity/wellbeing/bulletins/socialcapitalintheuk/latest>
- Department for Digital, Culture, Media & Sport. "Community Life Survey" (årlig).
