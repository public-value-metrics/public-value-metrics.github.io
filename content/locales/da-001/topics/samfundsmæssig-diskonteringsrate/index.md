# Samfundsmæssig diskonteringsrate

Den samfundsmæssige diskonteringsrate omregner fremtidige omkostninger og gevinster til nutidsværdier, så
programmer, hvis gevinster er spredt over årtier, kan sammenlignes på et fælles grundlag. HM Treasurys Green
Book foreskriver en faldende skala, der starter ved 3,5 % for de første 30 år, baseret på Ramsey-formlen – et
konkret tal, der kan citeres, og som er blevet et levende politisk og etisk stridsspørgsmål, hver gang det
anvendes på forpligtelser med lang horisont som klimapolitik eller infrastruktur.

## Hvorfor det er vigtigt

Et pund gevinst om 30 år er ikke det samme værd som et pund gevinst i dag, af grunde, der dels handler om
ren tidspræference (mennesker og samfund foretrækker gode ting før), dels om vækst (et fremtidigt samfund
forventes at være rigere, så et pund betyder mindre for det på marginalen). Green Books bilag 6 udleder den
britiske standarddiskonteringsrate fra Ramsey-formlen ved at kombinere en rate for ren tidspræference med
den forventede vækstrate i forbruget og elasticiteten for marginalnytten af forbrug, hvilket giver den
offentliggjorte rate på 3,5 % om året for år 0–30, faldende efter en offentliggjort skala for år 31 og frem
(ned til 1 % for år 301+). Skalaen findes, netop fordi 3,5 % konstant forrentet over et århundrede ville få
stort set enhver gevinst med lang horisont – et dige, der redder liv om 80 år, en kulstofreduktion, der
undgår skade om 100 år – til at se ubetydelig ud i nutidsværdi, hvilket finansministeriet vurderede som en
usandsynlig etisk konklusion for reelt langlivede beslutninger om infrastruktur og miljø.

Diskonteringsraten er omstridt, netop fordi valget ikke er en neutral teknisk parameter: det indeholder en
vurdering af, hvor meget et samfund bør ofre i dag for mennesker, der endnu ikke er født. Stern-rapporten
om klimaforandringernes økonomi (2006) brugte en diskonteringsrate tæt på nul (en ren tidspræference på
omkring 0,1 %) med det argument, at det er etisk uforsvarligt at diskontere fremtidige generationers velfærd
med noget i retning af markedsrenter, når skaden (katastrofale klimaforandringer) er uoprettelig. Kritikere
– især William Nordhaus – argumenterede for, at Sterns rate tæt på nul overdrev argumentet for umiddelbare
klimaudgifter ved at få næsten enhver nutidig omkostning til at se berettiget ud over for en knapt
diskonteret fremtidig gevinst. Uenigheden handlede ikke om matematikken; den handlede om, hvis etiske ramme
der skulle fastsætte raten, og den er fortsat standardillustrationen af, hvorfor diskonteringsraten er et
politisk valg og ikke blot et aktuarmæssigt input.

## Matematikken

Ramsey-formlen bag Green Books rate:

```
r = ρ + η·g

hvor:
  r = samfundsmæssig diskonteringsrate
  ρ = rate for ren tidspræference (utålmodighed + katastroferisiko)
  η = elasticiteten for marginalnytten af forbrug
  g = forventet årlig vækstrate i forbruget pr. indbygger
```

Green Books faldende skala (bilag 6, illustrativ – tjek den aktuelle udgave for den præcise offentliggjorte
tabel):

```
År 0–30:    3,5 %
År 31–75:   3,0 %
År 76–125:  2,5 %
År 126–200: 2,0 %
År 201–300: 1,5 %
År 301+:    1,0 %
```

Nutidsværdien af et fremtidigt beløb:

```
NV = FV / (1 + r)^t
```

## Regneeksempel

**Projekt for sikring mod oversvømmelse**: et projekt leverer £10 mio. i undgået oversvømmelsesskade i år 40.

Med en fast rate på 3,5 %: NV = 10.000.000 / (1,035)^40 ≈ £2,52 mio. – gevinsten ser lille ud.

Med Green Books faldende skala (3,5 % for år 0–30, derefter 3,0 %) forrentes der med 3,5 % de første 30 år og
med 3,0 % for år 31–40:

```
NV = 10.000.000 / [(1,035)^30 × (1,03)^10]
   = 10.000.000 / [2,807 × 1,344]
   ≈ 10.000.000 / 3,773
   ≈ £2,65 mio.
```

Den faldende skala hæver nutidsværdien af gevinster med lang horisont en smule i forhold til en fast høj
rate – skalaens udtrykkelige formål, da en fast rate på 3,5 % i et århundrede ville diskontere en gevinst på
£100 mio. i år 100 ned til under £3,3 mio.

**Digital infrastruktur**: en statslig flytning til cloud, der koster £4 mio. nu, forventes at undgå
£500.000/år i vedligeholdelse af gamle systemer i 15 år. Ved 3,5 % er nutidsværdien af den annuitet omkring
£500.000 × 11,52 (annuitetsfaktoren for 15 år ved 3,5 %) ≈ £5,76 mio. – et godt stykke over omkostningen på
£4 mio., en sag med positiv nettonutidsværdi, der ville se mærkbart svagere ud ved en naivt valgt højere
rate (ved 7 % falder den samme annuitetsfaktor til omkring 9,11, hvilket giver £4,56 mio., stadig positivt,
men med en meget tyndere margin).

## Sammenhængen med softwareudvikling

De fleste business cases for software løber over 3–5 år, et godt stykke inden for båndet med fast 3,5 %, så
den faldende skala bider sjældent direkte – men den underliggende disciplin har betydning for enhver
offentlig teknologiinvestering med lang levetid for aktivet (en national platform, et program for
datainfrastruktur, en kontrakt over flere årtier):

- Brug Green Books offentliggjorte rate i stedet for en intern "afkastgrænse" lånt fra privat finansiering;
  revisorer og finansministeriets bedømmere vil forvente standardskalaen.
- For gevinster, der realiseres mange år ude i fremtiden (en platforms langsigtede besparelser på
  vedligeholdelse, et økosystem af åbne datas voksende værdi – se [værdien af åbne data](../værdien-af-åbne-data/)),
  kan valget af diskontering vende en business case fra positiv til negativ; gør rate og horisont til
  eksplicitte antagelser, ikke begravede standardværdier.
- Det indgår direkte i [vurdering efter Green Book](../vurdering-efter-green-book/), den femdelte model, der formelt
  kræver en tilbagediskonteret pengestrøm, og i [trivselsværdisætning](../trivselsværdisætning/), hvor det
  samme spørgsmål om diskontering opstår for ikke-monetære trivselsgevinster.
- Se også [lighed mellem generationer og bæredygtig diskontering](../lighed-mellem-generationer-og-bæredygtig-diskontering/)
  for debatten mellem Stern og Nordhaus anvendt specifikt på investeringer i miljø- og klimateknologi.

## Faldgruber

- **At bruge en fast rate over meget lange horisonter.** Green Books faldende skala findes, netop fordi en
  konstant rate undervurderer reelt langlivede gevinster; tjek, hvilket bånd der gælder, i stedet for at
  bruge 3,5 % hele vejen.
- **At behandle diskonteringsraten som etisk neutral.** Striden mellem Stern og Nordhaus viser, at raten
  indeholder en værdidom om fremtidige generationer; ændres den, ændres det, hvilke programmer der ser
  berettigede ud, så den bør angives og forsvares, ikke skjules i en standardværdi i et regneark.
- **At forveksle den samfundsmæssige diskonteringsrate med en privat kapitalomkostning.** Statens
  lånerente og den private sektors afkastgrænser er andre begreber end den Ramsey-udledte samfundsmæssige
  rate, og at bytte den ene ud med den anden i en offentlig vurdering vil typisk forvrænge resultatet i
  retning af at favorisere kortsigtede afkast.
- **At diskontere reale og nominelle pengestrømme inkonsekvent.** Green Books rate er en real
  (inflationskorrigeret) rate; at diskontere nominelle pengestrømme med den undervurderer nutidsværdierne
  væsentligt.

## Kilder

- HM Treasury, "The Green Book: Central Government Guidance on Appraisal and Evaluation", Annex 6
  (2022). <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- Stern N. "The Economics of Climate Change: The Stern Review." HM Treasury, 2006.
- Nordhaus WD. "A Review of the Stern Review on the Economics of Climate Change." Journal of
  Economic Literature, 2007;45(3):686–702.
- Ramsey FP. "A Mathematical Theory of Saving." Economic Journal, 1928;38(152):543–559.
