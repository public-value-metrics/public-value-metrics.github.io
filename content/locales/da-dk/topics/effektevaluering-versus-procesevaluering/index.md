# Effektevaluering versus procesevaluering

Effektevaluering spørger, om et program forårsagede dets tilsigtede resultater. Procesevaluering spørger, om programmet faktisk blev leveret som designet — til hvem, ved hvilken dosis, og med hvilke barrierer eller fremmende faktorer langs vejen. Disse er forskellige spørgsmål, der kræver forskellige metoder, og HM Treasurys Magenta Book behandler bestilling af begge sammen som standardpraksis, fordi et svagt eller nul-effektresultat er uforklarligt alene: det kan ikke sige dig, om programmets underliggende teori var forkert, eller om en god teori simpelthen aldrig blev ordentligt leveret.

## Hvorfor det betyder noget

Statslige evalueringer har gentagne gange fundet ingen målbar effekt fra et program, mens de ikke havde nogen procesevaluering til at forklare hvorfor — hvilket efterlod ordregivere ude af stand til at skelne »denne idé fungerer ikke« (teorisvigt) fra »denne idé blev aldrig faktisk prøvet ordentligt« (implementeringssvigt). Medical Research Councils vejledning om procesevaluering af komplekse interventioner, udgivet i BMJ i 2015 og bredt citeret sammen med Magenta Book, formaliserede troskab, dosis, og rækkevidde som de kerneting en procesevaluering skal måle. At bestille en effektevaluering uden en procesevaluering risikerer at opgive et genuint sundt programdesign, fordi det blev leveret til halvdelen af den tilsigtede befolkning ved en fraktion af den tilsigtede intensitet — en fejl en systembygger er godt placeret til at forhindre, fordi leveringstroskab er netop, hvad operationelle datasystemer kan fange i næsten-realtid.

## Beregningen

```
Procesevaluering spørger:
 - Blev det leveret til målbefolkningen, ved den planlagte
   dosis/intensitet?
 - Matchede levering logikmodel-/forandringsteori-designet?
 - Hvilke barrierer eller fremmende faktorer påvirkede
   levering?
 Metoder: troskabskontroller mod forhåndsspecificerede
          tærskler, casestudier, interviews, administrative
          leveringsdata.

Effektevaluering spørger:
 - Hvad ændrede sig, og hvor meget af den ændring kan
   tilskrives programmet?
 Metoder: RCT, DiD, PSM, RDD — se effektevalueringsmetoder —
          mod en kontrafaktual.

Kombineret diagnose:
 Ingen effekt + høj troskab  → teorisvigt: modellen selv
                               producerede ikke resultatet
 Ingen effekt + lav troskab  → implementeringssvigt: modellen
                               blev aldrig ordentligt testet
 Effekt fundet + høj troskab → gentag med tillid
 Effekt fundet + lav troskab → undersøg yderligere: effekten
                               kan være skrøbelig eller
                               stedspecifik
```

## Gennemregnet eksempel

**Lokal myndighed (forældreprogram)**: en effektevaluering ved brug af difference-in-differences finder en ændring på +2 procentpoint i en børnevelfærdsmåling — ikke statistisk signifikant. Procesevalueringen, kørt sideløbende, finder, at programmet kun nåede 210 af de 500 målrettede familier (42 % rækkevidde), og af dem fuldførte kun 95 den forhåndsspecificerede troskabstærskel på 75 %+ sessioner deltaget — 19 % af det oprindeligt planlagte rækkevidde. Konklusion: det svage effektresultat er konsistent med et implementeringssvigt, ikke evidens for, at programmodellen ikke fungerer; det passende svar er at fikse henvisningsvejen, der forårsagede 58 %-faldet, ikke at opgive programdesignet.

**Velgørenhedsorganisation (digital kompetenceprogram)**: en effektevaluering finder en stærk effekt (+18 procentpoint på en digital tillids-score), og en parallel procesevaluering bekræfter 92 % troskab mod det planlagte kursus over alle 12 leveringssteder. Kombineret kan finansieren skalere programmet med tillid, fordi effekten viser sig at holde konsistent snarere end at være produktet af et usædvanligt godt sted.

## Forbindelse til softwareudvikling

Procesevalueringsdata er netop, hvad leveringssystemer er godt placeret til at fange: fremmøde mod plan, sessionsdosering, og dropfald ved hvert stadie af en henvisningseller tilmeldingstragt — samme tragtanalytik ingeniører allerede bygger for produktfunktioner, anvendt på et socialt programs leveringspipeline i stedet. At fødre troskabs- og rækkeviddemålinger til programledere i næsten-realtid, snarere end at vente på en slut-af-bevilling-evaluering, lader en brudt henvisningsvej fikses midt-i-programmet i stedet for kun at blive opdaget, når finansieringsperioden er endt. Se [effektevalueringsmetoder](../effektevalueringsmetoder/) for de kausale design, procesevaluering er koblet med, [forandringsteori](../forandringsteori/) og [logikmodel](../logikmodel/) for designet, procesevaluering kontrollerer troskab mod, og [fordelsrealisering](../fordelsrealisering/) for sporing af levering igennem til de resultater, der blev lovet.

## Faldgruber

- **At bestille effektevaluering alene.** Et nul eller svagt resultat kan derefter ikke tolkes som teorisvigt eller implementeringssvigt, hvilket netop er den distinktion, der betyder noget for at beslutte, hvad der skal gøres næst.
- **At behandle procesevaluering som en blød tilføjelse.** Den behøver samme stringens og forhåndsspecificerede troskabskriterier som effektdesignet, eller den kollapser til anekdote, når resultaterne kommer ind.
- **At forveksle »til tiden og inden for budget« med »leveret som designet«.** Procesevaluering kontrollerer troskab mod modellen — dosis, målgruppe, indhold — ikke projektstyrings-RAG-status.
- **At ikke forhåndsregistrere troskabstærskler.** At beslutte efter faktum, hvad tæller som »tilstrækkelig dosis«, gør enhver forklaring af et skuffende effektresultat til at se ud som efterfølgende undskyldninger.

## Kilder

- HM Treasury, Magenta Book (2020). <https://www.gov.uk/government/publications/the-magenta-book>
- Moore G, et al., "Process evaluation of complex interventions: Medical Research Council
  guidance." BMJ 2015;350:h1258. <https://www.bmj.com/content/350/bmj.h1258>
- National Audit Office, programme evaluation reports. <https://www.nao.org.uk/>
