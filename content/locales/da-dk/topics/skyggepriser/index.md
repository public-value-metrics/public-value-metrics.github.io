# Skyggepriser

En skyggepris er en skønnet værdi, der tildeles et gode, en ressource eller en eksternalitet, der ikke har
nogen observerbar markedspris, eller hvis markedspris er forvrænget og ikke afspejler den reelle
samfundsmæssige værdi. Offentlige vurderinger bygger på et lille sæt officielle skyggepriser – kulstof,
fritid, ledig arbejdskraft – som offentliggøres centralt, så alle ministerier bruger det samme tal.

## Hvorfor det er vigtigt

Skyggepriser findes, fordi [samfundsøkonomisk cost-benefit-analyse](../samfundsøkonomisk-cost-benefit-analyse/) ikke
kan fungere uden en pengeværdi for hver omkostning og gevinst, og flere af de mest betydningsfulde – et ton
udledt kulstof, en times pendlertid, en time af ellers ledig arbejdskraft – har slet ingen markedspris
eller en markedspris, der giver et forkert billede af deres reelle samfundsmæssige omkostning. HM Treasury
og Department for Energy Security and Net Zero offentliggør i fællesskab den skyggepris på kulstof, der
bruges i alle britiske statslige vurderinger
(<https://www.gov.uk/government/publications/valuing-greenhouse-gas-emissions-in-policy-appraisal>), og den
er ikke udledt af nogen markedspris på kulstof, men af en målkonsistent tilgang: kulstofværdien sættes til
den marginale reduktionsomkostning, der skal til for at nå Storbritanniens lovfastsatte kulstofbudgetter,
hvilket er en grundlæggende anden logik end at observere, hvad kulstof faktisk handles til i EU's eller
Storbritanniens kvotehandelssystem.

Skyggelønsatsen følger en lignende logik på arbejdskraftsiden. At ansætte en person, der ellers ville have
været ledig, koster ikke samfundet hele lønnen – en del af lønnen er en overførsel fra sparede
ydelsesudbetalinger og tabt fritid/søgetid snarere end et nettonyt træk på samfundets ressourcer – så Green
Books vejledning sætter en skyggepris under markedslønnen for arbejdskraft, der hentes fra ledighed, som
afspejler den reelle alternativomkostning ved arbejdskraften (se
[alternativomkostninger ved offentlige udgifter](../alternativomkostninger-ved-offentlige-udgifter/)) frem for dens
markedspris.

## Matematikken

```
Skyggepris på kulstof (illustrativ struktur, aktuelle værdier fra det
officielle værktøj for kulstofværdier fra BEIS/DESNZ – brug ikke forældede tal):
  Værdi i kvotesektoren: baseret på prisforløb for kvoter i ETS
  Værdi uden for kvotesektoren (målkonsistent): sat til den marginale omkostning
    ved den reduktion, der skal til for at nå lovfastsatte kulstofbudgetter, stigende
    over tid, efterhånden som de lettere reduktionsmuligheder er udtømt
  Anvendes som: £/ton CO2e × ton udledt eller reduceret ved muligheden,
    tilbagediskonteret med den samfundsmæssige diskonteringsrate for fremtidige år

Skyggelønsats (SWR):
  SWR = Markedsløn − (værdien af sparet fritid/søgetid, der opgives
                      + værdien af ydelser, der ikke længere udbetales)
  Udtrykkes typisk som en brøkdel af markedslønnen (fx SWR = 0,6
    × markedsløn i et område med høj ledighed efter Green Book bilag A's
    vejledning om arbejdsmarkeder med ledig kapacitet)
```

Begge tal er politiske konventioner, der fastsættes centralt, ikke empiriske markedsobservationer – hele
pointen med en skyggepris er at erstatte et manglende eller forvrænget marked, så en vurdering, der bruger
en, skal henvise til den aktuelle officielle kilde i stedet for at udlede sit eget tal, netop så alle
ministeriers vurderinger kan sammenlignes.

## Regneeksempel

**Staten**: en vurdering af et projekt for sikring mod oversvømmelse skønner, at det undgår 400 ton CO2e i
udledninger om året (gennem mindre brug af nødudstyr og mindre indlejret kulstof fra undgået genopbygning)
over en vurderingsperiode på 30 år sammenlignet med en baseline med "minimumsindsats".

```
Illustrativ skyggepris på kulstof: £280/ton CO2e (år 1, stigende over
  vurderingsperioden efter den officielle skala for kulstofværdier uden for kvotesektoren)
Kulstofgevinst i år 1 = 400 × £280 = £112.000
```

Fordi den officielle skala lader kulstofværdien *stige* over vurderingsperioden (som afspejler strammere
kulstofbudgetter), skal analytikeren anvende den korrekte værdi for hvert enkelt år i strømmen over 30 år,
ikke en fast sats – at bruge værdien for år 1 hele vejen igennem ville undervurdere gevinsterne i de senere
år og forvrænge rangordenen i forhold til alternative design for sikring mod oversvømmelse med andre
kulstofprofiler.

**Kommune**: en kommunes program for beskæftigelsesstøtte til langtidsledige borgere får 150 personer i job
til £11 i timen. At værdisætte det med den fulde markedsløn ville kreditere programmet med £11 × arbejdede
timer som samfundsmæssig gevinst, men tilgangen med skyggelønsats anerkender, at det ikke var arbejdere,
der blev hentet fra andre job – den reelle alternativomkostning ved deres arbejdskraft før programmet var
lav.

```
Markedsløn: £11,00/time
Skyggelønsats (illustrativ, høj lokal ledighed): 0,6 × markedsløn = £6,60/time
Samfundsmæssig nettogevinst, der kan tilskrives pr. arbejdstime ≈ £11,00 − £6,60 = £4,40/time
  (den "ekstra" værdi, der skabes ved at flytte reelt ledig arbejdskraft ind i produktion,
   adskilt fra selve lønnen, der i vid udstrækning er en overførsel)
```

Derfor kan vurderinger af beskæftigelsesprogrammer i områder med høj ledighed vise en positiv samfundsmæssig
nettoværdi, selv når det samme program, gennemført i et område med fuld beskæftigelse, hvor fortrængt
arbejdskraft blot ville blive hentet fra andre job, ikke ville.

## Sammenhængen med softwareudvikling

Skyggepriser berører sjældent softwareleverancer direkte, men de har betydning, hver gang en business case
påstår en kulstofgevinst eller social gevinst fra en it-ændring – en konsolidering af datacentre, der
påstår kulstofbesparelser, eller en papirløs tjeneste, der påstår undgået kulstof fra tryk og porto, skal
bruge den aktuelle officielle skyggepris på kulstof i stedet for et opfundet tal og skal anvende den
korrekte skala år for år i stedet for en fast sats, præcis som med ethvert andet input til en vurdering
efter Green Book. Se [samlede ejeromkostninger for offentlig it](../samlede-ejeromkostninger-for-offentlig-it/)
og [værdien af cybersikkerhed i den offentlige sektor](../værdien-af-cybersikkerhed-i-den-offentlige-sektor/), som begge ofte
har brug for en skyggepris for et input, der er svært at værdisætte i penge (risiko for brud, nedetid),
ved siden af poster med direkte omkostninger.

## Faldgruber

- **At bruge et forældet tal for kulstof eller løn.** Begge værdier revideres med mellemrum af den centrale
  vejledning; en vurdering bygget på et erstattet tal vil ikke klare finansministeriets kontrol.
- **At anvende en fast skyggepris på kulstof over en vurdering på flere årtier.** Den officielle skala
  stiger over tid; at bruge værdien for år 1 hele vejen igennem giver en forkert profil for gevinster eller
  omkostninger.
- **At forveksle skyggelønnen med et fradrag i den løn, arbejderen faktisk får.** Skyggelønsatsen justerer
  *vurderingens* værdisætning af arbejdskraftinputtet, ikke den løn, arbejderen faktisk får udbetalt – at
  blande de to sammen indbyder (fejlagtigt) til at retfærdiggøre løn under markedsniveau.
- **At udlede en skræddersyet skyggepris i stedet for at bruge den officielle.** Skyggepriser er politiske
  konventioner, netop så vurderinger kan sammenlignes på tværs af ministerier; et lokalt opfundet tal, hvor
  velbegrundet det end er, bryder den sammenlignelighed.

## Kilder

- HM Treasury / Department for Energy Security and Net Zero. "Valuing greenhouse gas emissions in
  policy appraisal." <https://www.gov.uk/government/publications/valuing-greenhouse-gas-emissions-in-policy-appraisal>
- HM Treasury. "The Green Book: appraisal and evaluation in central government," Annex A (shadow
  price of labour, non-work time values).
  <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- Little IMD, Mirrlees JA. "Project Appraisal and Planning for Developing Countries." Heinemann,
  1974 (grundlæggende metode for skyggepriser).
