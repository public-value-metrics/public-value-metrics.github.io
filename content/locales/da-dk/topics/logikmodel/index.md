# Logikmodel

En logikmodel er et lineært diagram, der forbinder input, aktiviteter, output, resultater og effekt for et
program, læst fra venstre mod højre som en ansvarskæde: ressourcer går ind, aktiviteter finder sted,
output frembringes, resultater ændrer sig for modtagerne, og effekten opstår i en bredere eller længere
tidsskala. Det er den standardstruktur, som bevillingsgivere og revisorer forventer, at et program kan
rapportere efter, og den fremadrettede modpart til en baglæns kortlagt
[forandringsteori](../forandringsteori/).

## Hvorfor det er vigtigt

HM Treasurys Magenta Book angiver logikmodellen som et påkrævet element i designet af en
programevaluering, og bevillingsgivere som National Lottery Community Fund bygger deres ansøgnings- og
rapporteringsskabeloner op omkring netop denne kæde med fem kolonner. Dens værdi er, at den tvinger et
program til i ét diagram at angive, hvad det vil bruge, hvad det vil gøre med det, hvad det vil frembringe,
og – afgørende – hvad der bør ændre sig som følge deraf, med en detaljeringsgrad, som et afsnit prosa
har tendens til at sløre. En logikmodel med udfyldte kolonner for input og aktiviteter, men en tom eller
vag kolonne for resultater, kan diagnosticeres med et blik, og netop derfor beder bevillingsgivere om en.

## Matematikken

Logikmodellen er en strukturel kæde snarere end en formel:

```
Input           Aktiviteter       Output              Resultater            Effekt
(afsatte        (det, der gøres   (direkte, tællelige  (forandring for       (langsigtet
 ressourcer)     med dem)          produkter)           modtagerne)           forandring for befolkningen
                                                                               eller systemet)
```

Hver kolonne bør være mere specifik end den forrige: input er det, man bruger, aktiviteter er det, man
gør, output er det, der leveres uanset virkning, resultater er det, der ændrer sig som følge deraf – den
skelnen, der er behandlet fuldt ud i [resultater versus output](../resultater-versus-output/) – og effekt er
den varige, langsigtede forandring, som ofte kun delvis kan tilskrives programmet.

## Regneeksempel

**Kommune (digital gældsrådgivning)**:

- Input: et årligt budget på £180.000, 4,0 årsværk rådgivere, et sagsbehandlingssystem.
- Aktiviteter: opsøgende sessioner, individuelle samtaler om gældsrådgivning.
- Output: 900 gennemførte samtaler; 750 udstedte planer for gæld og ydelser.
- Resultater: af de klienter, der når opfølgningen efter 6 måneder, oplyser 60 % (450 af 750), at deres
  restancer er faldet, i gennemsnit med £1.200 pr. klient – £540.000 i samlet nedbringelse af
  restancer.
- Effekt: et målbart fald i ansøgninger som hjemløs blandt tjenestens klienter over to år, som kun delvis
  kan tilskrives denne tjeneste ved siden af andre indsatser (se
  [kontrafaktisk analyse](../kontrafaktisk-analyse/)).

**Velgørende organisation (henvisningspartnerskab for en fødevarebank)**:

- Input: £45.000, 1,5 årsværk koordinator, partnerskabsaftaler med 12 henvisende instanser.
- Aktiviteter: visitering af henvisninger, pakning og uddeling af madpakker.
- Output: 5.000 madpakker uddelt til 1.100 husstande.
- Resultater: 68 % af de adspurgte husstande (748 af 1.100) oplyser bedre fødevaresikkerhed ved en
  opfølgende opringning efter 4 uger.
- Effekt: bidrag til mindre lokal efterspørgsel efter kriseydelser, kun dokumenteret i samlet
  områdestatistik og ikke tilskriveligt denne organisation alene.

## Sammenhængen med softwareudvikling

Logikmodellen er tæt på at være en bogstavelig datamodel for et resultatsystem: input og aktiviteter er
driftsdata, man allerede har (udgifter, bemanding, sessionslogs); output er lette at instrumentere, fordi
de tælles ved leveringen; resultater kræver bevidst designet opfølgende dataindsamling (spørgeskemaer,
samkøring med administrative data), som ikke vil eksistere, medmindre nogen bygger den; effekt kræver som
regel sammenkædede, longitudinelle data eller data på befolkningsniveau ud over ethvert enkelt programs
systemer. Udviklere, der bygger rapporteringsværktøjer, bør presse bestillerne til at definere
indikatorer for resultater og effekt allerede i designfasen i stedet for at falde tilbage på et
dashboard med kun output, fordi det er det, transaktionsdataene allerede understøtter. Se
[socialt afkast af investeringer](../socialt-afkast-af-investeringer/) for en metode, der netop værdisætter
kolonnerne for resultater og effekt, og [gevinstrealisering](../gevinstrealisering/) for at følge, om
effektkolonnen faktisk blev indfriet.

## Faldgruber

- **At stoppe ved output.** Et dashboard, der viser gennemførte samtaler eller uddelte madpakker og
  antyder gavn, rapporterer aktivitet, ikke resultater – se [resultater versus output](../resultater-versus-output/).
- **Ingen angivet årsagsforbindelse mellem kolonnerne.** En logikmodel angiver kæden, men ikke hvorfor
  aktiviteterne skulle frembringe output, der skulle frembringe resultater; den begrundelse hører hjemme
  i en [forandringsteori](../forandringsteori/), og en logikmodel uden en bag sig er uafprøvet.
- **At behandle den som et engangsdokument til en ansøgning.** Logikmodeller, der kun laves for at
  opfylde en ansøgning om finansiering og aldrig opdateres, holder op med at afspejle, hvad programmet
  faktisk gør.
- **Snigende tilskrivning i effektkolonnen.** At påstå, at en forandring på befolkningsniveau alene er
  forårsaget af ét program uden et kontrafaktisk scenarie, overdriver, hvad evidensen understøtter.

## Kilder

- HM Treasury, Magenta Book (2020), Chapter 3. <https://www.gov.uk/government/publications/the-magenta-book>
- National Lottery Community Fund, logic model guidance. <https://www.tnlcommunityfund.org.uk/>
- W.K. Kellogg Foundation, "Logic Model Development Guide" (2004). <https://www.wkkf.org/resource-directory/resources/2004/01/logic-model-development-guide>
