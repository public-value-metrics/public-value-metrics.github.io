# Offentlig værdi

Offentlig værdi er den værdi, som en offentlig eller social organisation skaber for borgerne samlet set –
ikke kun de output, den frembringer, eller de penge, den bruger, men om samfundet er bedre stillet, fordi
organisationen findes og handlede, som den gjorde. Mark Moores "strategiske trekant" fra 1995 er
standardtesten: et offentligt initiativ er kun berettiget, når det er *legitimt og har opbakning*,
*skaber reel værdi* og *kan leveres driftsmæssigt* – alle tre på én gang.

## Hvorfor det er vigtigt

Værdi i den private sektor er forholdsvis let at prissætte: indtægter minus omkostninger, afgjort af kunder,
der kan gå deres vej. Offentlig værdi har intet tilsvarende markedssignal. Et fængselsvæsen, en
skattemyndighed og et team for børnebeskyttelse frembringer alle noget, som borgerne ikke bare kan sige nej
tak til at købe, og "kunden" (skatteyderen, den dømte, barnet) er ofte ikke den samme person som den
politiske principal, der bevilger budgettet. Moores *Creating Public Value: Strategic Management in
Government* (Harvard University Press, 1995) leverer den manglende disciplin: en leder bør kunne angive (1)
hvilken offentlig værdi initiativet skaber, (2) hvor legitimiteten og finansieringen til at forfølge den
kommer fra – en minister, et byråd, et mandat, et tilskud – og (3) om organisationen faktisk kan levere det
med de mennesker, den teknologi og de processer, den har. Et program, der kun scorer godt på et eller to af
trekantens ben, er endnu ikke berettiget, uanset hvor velment det er.

Det har praktisk betydning, fordi de fleste softwarefejl i den offentlige sektor ikke er teknologiske fejl.
Et system kan være teknisk fremragende og driftsmæssigt leverbart og alligevel fejle, fordi ingen i det
legitimerende miljø – ministre, kontroludvalg, offentligheden – faktisk ønskede det, systemet optimerer
for. Den digitale tjeneste for Universal Credit og NHS' National Programme for IT nævnes begge i britisk
forvaltningslitteratur som tilfælde, hvor trekantens ben for drift og legitimitet var ude af trit med
benet for formål.

## Matematikken

Offentlig værdi er en ramme, ikke en formel, men den strukturerer ellers vage investeringssager i tre
spørgsmål, der kan testes:

```
Test efter den strategiske trekant – gå kun videre, hvis alle tre holder:

1. Legitimitet og opbakning: Hvem har godkendt dette, og bakker det godkendende
   miljø (parlament, minister, byråd, bestyrelse, den offentlige mening) stadig
   op, efterhånden som ressourcerne bindes?

2. Offentlig værdi: Hvilket konkret, beskriveligt gode skaber dette for
   borgerne eller samfundet – sikkerhed, sundhed, muligheder, tillid, retfærdighed –
   og for hvem?

3. Driftsmæssig kapacitet: Kan organisationen faktisk levere det med det
   nuværende personale, den nuværende teknologi, partnere og juridiske
   hjemmel – eller en troværdig plan for at skaffe dem?
```

Et svagt initiativ fejler typisk på mindst ét ben: teknisk leverbart, men uden mandat (et pilotprojekt om
datadeling, som ingen har godkendt); populært, men umuligt at levere (en lovet digital tjeneste uden
udviklingskapacitet); eller godkendt og leverbart, men tomt for værdi (et dashboard, som ingen bruger).

## Regneeksempel

**Kommune**: et kommunalt digitalt team foreslår et AI-værktøj til visitering af ansøgninger om
boligstøtte.

- *Legitimitet*: kommunens økonomiudvalg har godkendt en strategi med digitalt som udgangspunkt, men de
  folkevalgte med ansvar for social sikring har ikke specifikt godkendt automatiske afgørelser – et hul,
  ikke grønt lys.
- *Offentlig værdi*: hurtigere sagsbehandling (påstået gevinst: fra 10 dage til 2 dage) er kun reel værdi,
  hvis ansøgerne ikke fejlagtigt får afslag; påstanden om værdi skal omfatte nøjagtighed, ikke kun
  hastighed.
- *Driftsmæssig kapacitet*: kommunen har én dataanalytiker og ingen proces for overvågning af modellen, så
  den påståede behandlingstid på 2 dage kan ikke leveres i dag med den angivne fejlrate.

To af tre ben fejler. Moores ramme siger: gå ikke videre i det nuværende omfang – sikr først en udtrykkelig
godkendelse af automatiske afgørelser, og opbyg kapacitet til overvågning, ellers er den "offentlige værdi",
der påstås i business casen, fiktiv.

**Staten**: en skattemyndigheds tjeneste til selvangivelse online har stærk legitimitet (lovbestemt mandat)
og stærk driftsmæssig kapacitet (et eksisterende team leverer pålideligt), men svag offentlig værdi, hvis
anvendelsen er lav, fordi de digitalt udelukkede – se [digital inklusion](../digital-inklusion/) – skubbes
over i en kanal, de ikke kan bruge. Trekanten afslører det, et dashboard, der kun ser på leverancen, ville
skjule.

## Sammenhængen med softwareudvikling

Offentlig værdi er paraplybegrebet for hele dette repository: [valuta for pengene](../valuta-for-pengene/)
giver testen for sparsommelighed, produktivitet og effektivitet, om ressourcerne blev brugt godt;
[alternativomkostninger ved offentlige udgifter](../alternativomkostninger-ved-offentlige-udgifter/) prissætter, hvad
pengene ellers kunne have gjort; og [additionalitet og dødvægt](../additionalitet-og-dødvægt/),
[fortrængning og tilskrivning](../fortrængning-og-tilskrivning/) og
[kontrafaktisk analyse](../kontrafaktisk-analyse/) tester tilsammen, om den påståede værdi er reel og
ikke blot antaget. For udviklere er den strategiske trekant en nyttig præ-mortem for enhver
produktbeslutning i den offentlige sektor:

- Spørg, før en funktion afgrænses, hvem der godkendte den, og om godkendelsen stadig gælder – en funktion
  bygget til en minister, der siden er flyttet videre, kan i stilhed have mistet sit legitimitetsben.
- Behandl "kan vi bygge det" og "bør vi bygge det" som reelt separate spørgsmål; udviklingskapacitet
  besvarer kun trekantens tredje ben.
- Kravdokumenter for offentlige tjenester bør angive påstanden om offentlig værdi udtrykkeligt, ikke kun
  brugerhistorien, fordi værdi for brugeren og offentlig værdi ikke altid er det samme (se
  [resultater versus output](../resultater-versus-output/)).

## Faldgruber

- **At behandle driftsmæssig kapacitet som tilstrækkelig begrundelse.** "Vi kan bygge det" besvarer kun ét
  af trekantens ben; teams med stærk leveranceevne leverer rutinemæssigt ting, som ingen har godkendt et
  ønske om, og som ikke skaber noget beskriveligt offentligt gode.
- **At forveksle legitimitet med lovlighed.** Et program kan være lovligt og alligevel mangle den politiske
  og folkelige opbakning, der skal til for at holde det gennem en vanskelig leverancefase; juridisk dækning
  er ikke det samme som et mandat.
- **At antage, at offentlig værdi er det, det bestillende ministerium siger, den er.** Moores model kræver,
  at påstanden om værdi kan testes op mod borgernes faktiske interesser og ikke blot påstås af
  bevillingsgiveren – ellers falder rammen sammen til selvcertificering.

## Kilder

- Moore MH. *Creating Public Value: Strategic Management in Government*. Harvard University Press,
  1995.
- Moore MH. *Recognizing Public Value*. Harvard University Press, 2013.
- Benington J, Moore MH (eds). *Public Value: Theory and Practice*. Palgrave Macmillan, 2011.
- HM Treasury, "The Green Book: Central Government Guidance on Appraisal and Evaluation" (2022).
  <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
