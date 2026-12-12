# Målinger af tillid og legitimitet

Legitimitet og opbakning er et af de tre ben i Mark Moores "strategiske trekant" i *Creating Public Value*
(1995) – ved siden af selve den offentlige værdi og den driftsmæssige kapacitet – og det er det ben, der
oftest ikke bliver målt, fordi legitimitet i modsætning til et budget eller en optælling af output ikke har
noget oplagt enkelt tal knyttet til sig. Målinger af tillid og legitimitet er den familie af
stedfortrædende mål, som regeringer bruger til at udfylde det hul: undersøgelser af tilliden til
institutioner, tilsynsorganers vurderinger af tillid, data om klager og klagesager samt indikatorer for
politisk og lovgivningsmæssig opbakning.

## Hvorfor det er vigtigt

Moores argument er, at en offentlig leder, der leverer reel værdi, men mister politisk og folkelig
legitimitet, før eller siden vil miste det godkendende miljø, der skal til for at blive ved med at levere
den – finansieringen skæres, mandater indsnævres, og tjenesten sultes, uanset hvor gode dens resultater er.
Legitimitet er derfor ikke en efterrationalisering inden for kommunikation, der skrues fast på et
leverancescorecard; det er et bærende input til, om formålet overhovedet kan fortsætte, og derfor står det
som et ligeværdigt perspektiv i et [scorecard for offentlig værdi](../scorecard-for-offentlig-værdi/) frem for som
en fodnote. OECD's undersøgelsesprogram "Trust in Government" er det førende tværnationale forsøg på at
kvantificere dette: det følger andelen af borgere i OECD's medlemslande, der siger, at de har tillid til
deres nationale regering, og de langsigtede data viser, at tilliden er meget følsom over for chok – både
finanskrisen i 2008 og covid-19-pandemien gav skarpe udsving på nationalt niveau, ofte kun fulgt af delvis
genopretning, og OECD's analyse finder konsekvent, at oplevet *kompetence* (leverer staten det, den siger,
den vil) og oplevet *retfærdighed/integritet* (ses staten at handle uden korruption eller favorisering) er de
to stærkeste drivkræfter bag tillidstallet, adskilt fra tilfredsheden med en enkelt transaktion. Regeringer
forsøger i stigende grad også at gøre legitimitet operationel på et mere detaljeret niveau – Storbritanniens
uafhængige tilsynsmyndigheder og inspektorater (National Audit Office, Parliamentary and Health Service
Ombudsman, sektortilsyn som Ofsted og Care Quality Commission) fungerer som institutionaliserede kontroller
af legitimitet, der omsætter "har offentligheden stadig tillid til denne tjeneste" til vurderinger, der kan
revideres.

## Matematikken

Tillid og legitimitet er et emne formet som en ramme, hvis brugbare kvantitative stedfortrædere er:

```
Indeks for tillid til institutioner (i OECD-stil)
  = % af deltagerne, der svarer "ja" til et spørgsmål om tillid til regeringen,
    fulgt over tid og opdelt efter demografisk gruppe

Sæt af stedfortrædere for legitimitet (intet enkelt tal kan erstatte begrebet):
  - Klager givet medhold pr. 1.000 brugere (data fra ombudsmand eller interne klager)
  - Succesrate for domstolsprøvelse/klager over myndighedens afgørelser
  - Vurdering fra uafhængigt tilsyn/inspektorat (fx bånd fra "fremragende" til "utilstrækkelig")
  - Tillidsafstemninger i lovgivende organer/kontroludvalg eller hyppighed af kritiske rapporter
  - Antal anmodninger om aktindsigt og andelen af udleveringer/afslag som stedfortræder
    for oplevet åbenhed

Legitimitet underbygges, den beregnes ikke: en forsvarlig vurdering af legitimitet
trianguleres fra flere af ovenstående i stedet for at bygge på én enkelt stedfortræder.
```

## Regneeksempel

**National skattemyndighed**: triangulering af legitimitet til en årlig rapport om offentlig værdi.

```
Stedfortræder for tillid i OECD-stil (ministeriespecifik tillidsundersøgelse):
  58 % af deltagerne siger, at de har tillid til, at myndigheden "behandler mig retfærdigt" (ned fra
  64 % to år tidligere)

Klagedata:
  Klager givet medhold: 4,2 pr. 1.000 kontakter med skatteydere (op fra 3,1 pr. 1.000)

Henvisninger til ombudsmanden:
  Henvisninger til det uafhængige Adjudicator's Office: 1.850 i årets løb, hvoraf
  61 % fik helt eller delvist medhold mod myndigheden (op fra 48 % året før)

Samlet læsning af alle tre: tilliden falder, klager givet medhold stiger, og
uafhængige afgørelser fra ombudsmanden går i stigende grad imod myndigheden –
tre uafhængige signaler, der peger i samme retning, og det er det, der gør
dette til et troværdigt fund om legitimitet i stedet for støj i en enkelt serie.
```

Hvis kun ét af disse tal bevægede sig, ville det være svag evidens; tre uafhængige mål, der bevæger sig
sammen over den samme periode, er det mønster, der gør en påstand om legitimitet forsvarlig.

## Sammenhængen med softwareudvikling

Mål for legitimitet frembringes sjældent af et enkelt teams dashboard, og det er i sig selv
designlektien: byg rapporteringspipelines, der kan indlæse og afstemme data fra uafhængige eksterne kilder
(ombudsmandens sagssystemer, feeds med tilsynsvurderinger, leverandører af undersøgelser), i stedet for at
opbygge rapporteringen af legitimitet som et rent internt mål, fordi internt hentede påstande om
legitimitet ("vi vurderer os selv som troværdige") har ringe bevisværdi – det samme uafhængighedsproblem,
som er nævnt for legitimitetsperspektivet i et [scorecard for offentlig værdi](../scorecard-for-offentlig-værdi/).
Datapipelines for klager og klagesager fortjener den samme stringens i datakvaliteten som enhver
resultatpipeline, der fodrer kontrakter med [betaling efter resultater](../betaling-efter-resultater-og-sociale-effektobligationer/),
da et underrapporteret eller dårligt kategoriseret klagedatasæt i stilhed undervurderer et
legitimitetsproblem, før det bliver synligt i en tillidsundersøgelse et år senere. Se
[målinger af borgertilfredshed](../målinger-af-borgertilfredshed/) for modstykket på transaktionsniveau til
dette mål på institutionsniveau og [offentlig værdi](../offentlig-værdi/) for Moores fulde ramme med den
strategiske trekant, som dette ben hører til.

## Faldgruber

- **At behandle tilfredshed som stedfortræder for legitimitet**: en borger kan være tilfreds med
  brugerfladen i en enkelt transaktion og samtidig mistro institutionen som helhed (eller omvendt) – se
  [målinger af borgertilfredshed](../målinger-af-borgertilfredshed/) for, hvorfor de to skal rapporteres hver
  for sig.
- **At bygge på et enkelt selvrapporteret mål**: en internt gennemført tillidsundersøgelse uden uafhængig
  bekræftelse (data fra ombudsmanden, tilsynsvurderinger) er let at afvise som egenbedømmelse; triangulér.
- **At se bort fra demografisk opdeling**: samlede nationale tillidstal kan dække over skarpt forskellig
  legitimitet blandt bestemte grupper (efter alder, etnicitet, indkomst eller region) – OECD's egne
  udgivelser om Trust in Government opdeler netop af den grund.
- **At læse et enkelt fald udløst af et chok som en varig tendens**: tillidstal bevæger sig skarpt omkring
  kriser (finanskrak, pandemier, opsigtsvækkende skandaler) og genopretter sig delvis; et enkelt datapunkt
  efter et chok bør ikke fremskrives til et langvarigt fald uden flere data.

## Kilder

- Mark H. Moore, *Creating Public Value: Strategic Management in Government*, Harvard University
  Press, 1995.
- OECD, "Trust in Government." <https://www.oecd.org/en/topics/trust-in-government.html>
- Parliamentary and Health Service Ombudsman, annual casework statistics.
  <https://www.ombudsman.org.uk/>
