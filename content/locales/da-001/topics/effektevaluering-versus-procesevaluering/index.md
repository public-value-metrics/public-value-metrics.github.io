# Effektevaluering versus procesevaluering

Effektevaluering spørger, om et program forårsagede de tilsigtede resultater. Procesevaluering spørger,
om programmet faktisk blev leveret som designet – til hvem, i hvilken dosis og med hvilke barrierer og
fremmende faktorer undervejs. Det er forskellige spørgsmål, der kræver forskellige metoder, og HM
Treasurys Magenta Book behandler det som standardpraksis at bestille begge sammen, fordi et svagt
resultat eller et nulresultat for effekten ikke kan tolkes alene: det kan ikke fortælle, om programmets
underliggende teori var forkert, eller om en god teori simpelthen aldrig blev leveret ordentligt.

## Hvorfor det er vigtigt

Offentlige evalueringer har gang på gang ikke fundet nogen målbar effekt af et program uden at have en
procesevaluering, der kunne forklare hvorfor – så bestillerne ikke kunne skelne mellem "denne idé virker
ikke" (teorisvigt) og "denne idé blev aldrig rigtig afprøvet" (implementeringssvigt). Medical Research
Councils vejledning i procesevaluering af komplekse indsatser, offentliggjort i BMJ i 2015 og bredt citeret
sammen med Magenta Book, formaliserede troskab, dosis og rækkevidde som de centrale ting, en
procesevaluering skal måle. At bestille en effektevaluering uden en procesevaluering risikerer, at man
opgiver et reelt sundt programdesign, fordi det blev leveret til halvdelen af den tiltænkte målgruppe
med en brøkdel af den tiltænkte intensitet – en fejl, som en systemudvikler er godt placeret til at
forhindre, fordi leverancens troskab netop er det, driftsdatasystemer kan registrere næsten i realtid.

## Matematikken

```
Procesevaluering spørger:
 - Blev det leveret til målgruppen, i den planlagte dosis/intensitet?
 - Svarede leverancen til designet i logikmodellen/forandringsteorien?
 - Hvilke barrierer eller fremmende faktorer påvirkede leverancen?
 Metoder: tjek af troskab mod forudfastsatte tærskler, casestudier, interview,
          administrative leverancedata.

Effektevaluering spørger:
 - Hvad ændrede sig, og hvor meget af ændringen kan tilskrives programmet?
 Metoder: RCT, DiD, PSM, RDD – se effektevalueringsmetoder – mod et kontrafaktisk scenarie.

Samlet diagnose:
 Ingen effekt  + høj troskab  → teorisvigt: modellen selv skabte ikke resultatet
 Ingen effekt  + lav troskab  → implementeringssvigt: modellen blev aldrig ordentligt afprøvet
 Effekt fundet + høj troskab  → gentag med sikkerhed
 Effekt fundet + lav troskab  → undersøg nærmere: effekten kan være skrøbelig eller stedspecifik
```

## Regneeksempel

**Kommune (forældreprogram)**: en effektevaluering med forskel-i-forskelle finder en ændring på +2
procentpoint i et mål for børns trivsel – ikke statistisk signifikant. Procesevalueringen, der kørte
sideløbende, viser, at programmet kun nåede 210 af de 500 familier i målgruppen (42 % rækkevidde), og at
kun 95 af dem nåede den forudfastsatte tærskel for troskab på fremmøde til mindst 75 % af sessionerne –
19 % af den oprindeligt planlagte rækkevidde. Konklusion: det svage effektresultat stemmer overens med et
implementeringssvigt, ikke med evidens for, at programmodellen ikke virker; det rette svar er at rette
op på den henvisningsvej, der forårsagede frafaldet på 58 %, ikke at opgive programdesignet.

**Velgørende organisation (program for digitale færdigheder)**: en effektevaluering finder en stærk
effekt (+18 procentpoint på en score for digital selvtillid), og en sideløbende procesevaluering
bekræfter 92 % troskab mod det planlagte forløb på alle 12 leveringssteder. Samlet kan bevillingsgiveren
skalere programmet med sikkerhed, fordi effekten er vist at holde konsekvent i stedet for at være
resultatet af ét usædvanligt godt sted.

## Sammenhængen med softwareudvikling

Data til procesevaluering er præcis det, leverancesystemer er godt placeret til at registrere: fremmøde
mod plan, sessionsdosis og frafald på hvert trin i en henvisnings- eller tilmeldingstragt – den samme
tragtanalyse, som udviklere allerede bygger til produktfunktioner, blot anvendt på et socialt programs
leverancepipeline. At give programledere mål for troskab og rækkevidde næsten i realtid i stedet for at
vente på en evaluering ved tilskuddets afslutning gør, at en defekt henvisningsvej kan rettes midt i
programmet i stedet for først at blive opdaget, når finansieringsperioden er slut. Se
[effektevalueringsmetoder](../effektevalueringsmetoder/) for de årsagsdesign, procesevaluering parres
med, [forandringsteori](../forandringsteori/) og [logikmodel](../logikmodel/) for det design,
procesevalueringen tjekker troskab mod, og [gevinstrealisering](../gevinstrealisering/) for at følge
leverancen helt frem til de resultater, der blev lovet.

## Faldgruber

- **At bestille effektevaluering alene.** Et nulresultat eller et svagt resultat kan så ikke tolkes som
  teorisvigt eller implementeringssvigt, hvilket netop er den skelnen, der betyder noget for, hvad man
  skal gøre bagefter.
- **At behandle procesevaluering som et blødt tilvalg.** Den kræver samme stringens og forudfastsatte
  kriterier for troskab som effektdesignet, ellers falder den sammen til anekdoter, når resultaterne
  kommer.
- **At forveksle "til tiden og inden for budgettet" med "leveret som designet".** Procesevaluering tjekker
  troskab mod modellen – dosis, målgruppe, indhold – ikke projektstyringens RAG-status.
- **Ikke at forhåndsregistrere tærskler for troskab.** At beslutte bagefter, hvad der tæller som
  "tilstrækkelig dosis", får enhver forklaring på et skuffende effektresultat til at ligne bortforklaringer.

## Kilder

- HM Treasury, Magenta Book (2020). <https://www.gov.uk/government/publications/the-magenta-book>
- Moore G, et al., "Process evaluation of complex interventions: Medical Research Council
  guidance." BMJ 2015;350:h1258. <https://www.bmj.com/content/350/bmj.h1258>
- National Audit Office, programme evaluation reports. <https://www.nao.org.uk/>
