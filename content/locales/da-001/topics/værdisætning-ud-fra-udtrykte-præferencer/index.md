# Værdisætning ud fra udtrykte præferencer

Metoder med udtrykte præferencer (stated preference) skønner værdien af et ikke-markedsomsat gode ved
direkte at spørge folk, hvad de ville være villige til at betale for det, eller hvad de ville kræve i
kompensation for at opgive det, typisk gennem et struktureret spørgeskema, der beskriver et hypotetisk
scenarie. Betinget værdisætning (contingent valuation) er den bedst kendte teknik i familien.

## Hvorfor det er vigtigt

Green Book bilag 2 (supplerende vejledning om værdisætning af ikke-markedsomsatte virkninger) anbefaler
metoder med udtrykte præferencer til goder, der slet ingen observerbar markedstransaktion har at udlede
værdi fra – luftkvalitet, biodiversitet, beskyttelse mod oversvømmelse, eksistensværdien af et landskab,
som man måske aldrig besøger
(<https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>).
Defra har offentliggjort sin egen vejledning om udtrykte præferencer til miljøvurderinger, netop fordi så
meget af miljøværdien (bevarelse af levesteder, vandkvalitet) slet ikke har noget stedfortrædende marked, i
modsætning til fx støj, som i det mindste hænger sammen med observerbare huspriser (se
[værdisætning ud fra afslørede præferencer](../værdisætning-ud-fra-afslørede-præferencer/)).

Udtrykte præferencers centrale styrke – at de kan værdisætte bogstaveligt talt alt, også goder, som ingen
nogensinde har handlet med – er også kilden til deres troværdighedsproblem. Fordi deltagerne ikke faktisk
bruger penge, er undersøgelser med betinget værdisætning sårbare over for hypotetisk bias (folk overdriver
deres betalingsvilje, når der ikke er nogen reel budgetbegrænsning), indlejringseffekter (det samme gode
værdisættes forskelligt afhængigt af, hvad der ellers er med i undersøgelsen) og bias fra startpunktet i
design med budrunder. NOAA-panelet om betinget værdisætning fra 1993, der blev nedsat efter retssagerne om
olieudslippet fra Exxon Valdez, opstillede designstandarder – et binært folkeafstemningsformat, "ville du
betale £X, ja/nej", i stedet for åbne budrunder og obligatoriske påmindelser om deltagerens faktiske
budgetbegrænsning – som fortsat er referencestandarden for forsvarlige undersøgelser.

## Matematikken

```
Betinget værdisætning (folkeafstemningsformat):
  Præsentér et binært valg: "ville du betale £X om året for resultatet Y? ja/nej"
  Variér X tilfældigt på tværs af deltagerne.
  Tilpas betalingsviljen som funktion af andelen af ja-svar ved hvert X.

Gennemsnitlig WTP = arealet under den estimerede efterspørgselskurve
Samlet værdi      = Gennemsnitlig WTP × berørt befolkning

Variant med valgeksperiment (diskret valgmodellering):
  Præsentér deltagerne for gentagne valg mellem bundter af egenskaber
  (inklusive en omkostningsegenskab), og skøn implicitte priser for hver
  egenskab, der ikke er en omkostning, ud fra de afvejninger, deltagerne afslører.
```

Varianten med valgeksperiment foretrækkes generelt i nuværende britisk praksis frem for betinget
værdisætning med ét spørgsmål, fordi det at tvinge deltagerne til gentagne gange at afveje flere egenskaber
mod omkostningen giver mere internt konsistente skøn, der er sværere at manipulere, end ét enkelt ja/nej-
spørgsmål.

## Regneeksempel

**Staten**: Defra bestiller en undersøgelse med betinget værdisætning for at værdisætte et program for
forbedring af vandkvaliteten i en flod. En undersøgelse i folkeafstemningsformat blandt 2.000 husstande viser,
at 62 % ville betale £40/år via et hypotetisk tillæg på vandregningen, og den estimerede efterspørgselskurve
giver en gennemsnitlig betalingsvilje på £28/år pr. husstand.

```
Gennemsnitlig WTP = £28/husstand/år
Husstande i oplandet = 340.000
Samlet årlig værdi = £28 × 340.000 = £9,52 mio./år

Over en vurderingsperiode på 20 år med en diskonteringsrate på 3,5 % (annuitetsfaktor ≈ 14,2):
NV(gevinst) ≈ £9,52 mio. × 14,2 ≈ £135 mio.
```

Det samlede tal sammenlignes derefter med omkostningssiden i programmets
[samfundsøkonomiske cost-benefit-analyse](../samfundsøkonomisk-cost-benefit-analyse/). Green Book kræver, at denne
slags evidens fra udtrykte præferencer rapporteres sammen med sit konfidensinterval og sin
undersøgelsesmetode og ikke som et nøgent punktestimat, netop fordi det underliggende tal er mere
skrøbeligt end en markedspris.

**Velgørende organisation**: en kulturarvsfond spørger besøgende og ikke-besøgende om deres betalingsvilje
for at forhindre lukningen af en historisk bygning, som ingen af grupperne nødvendigvis besøger (dens
eksistensværdi). Fordi ikke-besøgende, der aldrig vil se bygningen, stadig angiver en positiv WTP, fanger
undersøgelsen eksistens- og arveværdi, som en simpel optælling af entréindtægter (en stedfortræder baseret på
afslørede præferencer) helt ville overse – hvilket viser udtrykte præferencers reelle fordel, hvor der ikke
findes nogen markedstransaktion af nogen art, der kan afsløre værdien.

## Sammenhængen med softwareudvikling

Metoder med udtrykte præferencer anvendes sjældent direkte i softwareudvikling, men udviklere, der bygger
platforme til borgerhøringer, værktøjer til borgerbudgetter eller infrastruktur til offentlige
undersøgelser, bygger ofte det instrument, som økonomien afhænger af. At få detaljerne i
undersøgelsesdesignet rigtige – tilfældige budbeløb, binær folkeafstemningsform frem for åbne spørgsmål,
udtrykkelige påmindelser om budgetbegrænsningen – er ikke en UX-finesse; det er det, der gør den
resulterende værdisætning forsvarlig under kritisk granskning, og en dårligt designet undersøgelse i en app
kan gøre måneders efterfølgende økonomisk analyse ugyldig. Se
[målinger af borgertilfredshed](../målinger-af-borgertilfredshed/) for den mere generelle disciplin at
indhente data om den offentlige mening, der skal kunne bære en analyse.

## Faldgruber

- **Åbne spørgsmål af typen "hvor meget ville du betale?".** De er langt mere udsatte for strategisk bias og
  forankringsbias end binær folkeafstemningsform; NOAA-panelets anbefaling af folkeafstemningsformatet
  findes, netop fordi åben indhentning fungerer dårligt.
- **Ingen påmindelse om deltagerens faktiske budgetbegrænsning.** Uden den overstiger den udtrykte WTP
  rutinemæssigt, hvad de samme mennesker ville betale, når en reel budgetafvejning er i spil – hypotetisk
  bias.
- **Oversete indlejringseffekter.** Det samme gode værdisat alene eller som del af et større bundt giver
  forskellige WTP-skøn; rapportér, hvad der ellers eventuelt indgik i undersøgelsens ramme.
- **At behandle en enkelt undersøgelses punktestimat som afgjort.** Green Book-praksis forventer et interval
  og en drøftelse af kendte bias, ikke et nøgent tal, der føres videre ind i cost-benefit-tabellen, som om det
  var en markedspris.

## Kilder

- HM Treasury. "The Green Book," Annex 2: valuing non-market impacts.
  <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- Defra. "Valuing environmental impacts: practical guidelines" (vejledning om betinget værdisætning og
  valgeksperimenter). <https://www.gov.uk/government/collections/valuing-environmental-impacts>
- Arrow K, et al. "Report of the NOAA Panel on Contingent Valuation." Federal Register, 1993.
- Mitchell RC, Carson RT. "Using Surveys to Value Public Goods: The Contingent Valuation Method."
  Resources for the Future, 1989.
