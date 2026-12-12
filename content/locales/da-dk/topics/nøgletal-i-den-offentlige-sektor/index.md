# Nøgletal i den offentlige sektor

Et nøgletal (key performance indicator, KPI) er et valgt mål, der følges, og som står i stedet for
spørgsmålet om, hvorvidt en offentlig tjeneste gør sit arbejde godt. I den offentlige sektor er valget af
nøgletal aldrig neutralt: fordi nøgletal knyttes til budgetter, ranglister og karrierer, former selve
valget af ét adfærden hos alle længere nede i kæden, ofte mere end den politik, der skabte tjenesten.

## Hvorfor det er vigtigt

Charles Goodharts iagttagelse fra 1975 om pengepolitik – senere populariseret af Marilyn Strathern som
"når et mål bliver et mål i sig selv, holder det op med at være et godt mål" – er den vigtigste
advarselsetiket i præstationsstyring i den offentlige sektor. Et nøgletal, der vælges for at *beskrive* et
system, begynder at *forvrænge* systemet i det øjeblik, ressourcer, løn eller politisk overlevelse
knyttes til det. Det kanoniske eksempel er responstiderne for NHS' ambulancer: da målet om respons inden
for otte minutter i kategori A blev bindende, viste det sig, at nogle trusts "parkerede" ambulancer lige
uden for responstidsuret eller omklassificerede opkald for at ramme tallet uden at ændre noget for
patienterne. Det britiske National Audit Offices vejledning i at vælge og bruge præstationsindikatorer –
beskrevet på tværs af dets rapporter om valuta for pengene og i dets rammer "Performance Measurement by
Regulators" og "Choosing the Right FABRIC" (Fit for purpose, Appropriate, Balanced, Robust, Integrated,
Cost-effective) – findes, netop fordi ministerierne blev ved med at vælge indikatorer, der var lette at
rapportere, frem for indikatorer, der var svære at manipulere. En softwareudvikler, der leverer det
dashboard, som en minister eller direktør skal vurderes ud fra, designer – bevidst eller ej –
incitamentsstrukturen i en offentlig institution.

## Matematikken

Design af nøgletal er et emne formet som en ramme, men *vurderingen* af et kandidatnøgletal er en tjekliste,
der kan gentages, ikke en formel:

```
For hvert kandidatnøgletal, scor efter:
  Formålstjenligt – måler det resultatet eller en indikator flere led væk?
  Passende        – tilhører det de mennesker, der faktisk kan påvirke det?
  Afbalanceret    – er det parret med et modmål, der fanger manipulation?
  Robust          – kan det klare en revision, eller er det selvrapporteret og uverificerbart?
  Integreret      – passer det ind i det samlede sæt, eller trækker det mod et andet nøgletal?
  Omkostningseffektivt – koster det mere at indsamle end den beslutning, det understøtter?

Opdeling i førende og bagudrettede indikatorer:
  Førende indikator      → forudsiger et fremtidigt resultat, men kan ofte manipuleres (fx opkald besvaret <60 s)
  Bagudrettet indikator  → bekræfter, at resultatet indtraf, men kommer for sent til at styre efter (fx årlig
                           tilfredshedsundersøgelse)
  Et forsvarligt sæt nøgletal parrer mindst én af hver pr. mål.
```

## Regneeksempel

**Ambulancetrust**: en trust rapporterer et nøgletal for responstid i kategori A (livstruende) på "75 % af
opkaldene besvaret inden for 8 minutter". I ét kvartal kommer der 6.000 opkald i kategori A; 4.500 nås
inden for 8 minutter, hvilket giver 75,0 % – tilsyneladende på målet.

```
Overskriftsnøgletal = 4.500 / 6.000 × 100 = 75,0 %  (opfylder tærsklen på 75 %)
```

Men en Goodhart-revision tilføjer et modmål: gennemsnitlig responstid for de langsomste 10 % af opkaldene.

```
Gennemsnitlig respons for den langsomste decil = 34 minutter (op fra 19 minutter to år tidligere)
```

Trusten rammer målet, mens halen – de opkald, der mest sandsynligt er reelt livstruende, når visitationen
er ufuldkommen – er blevet meget værre, fordi mandskabet prioriteres hen mod opkald tæt på
otteminuttersgrænsen frem for efter klinisk hastegrad. Det enkelte nøgletal fortalte en falsk historie; det
parrede nøgletal fortalte den sande.

## Sammenhængen med softwareudvikling

Udviklere, der bygger præstationsdashboards til den offentlige sektor, designer i praksis organisationens
incitaments-API. Praktiske konsekvenser: instrumentér *nævneren* lige så omhyggeligt som tælleren (et
nøgletal, der rapporteres som en nøgen procentdel, indbyder til manipulation af nævneren – se
[omkostning pr. transaktion](../omkostning-pr-transaktion/) for den samme fælde i digitale tjenester); byg
modmål ind i det samme dashboard i stedet for i en separat rapport, som ingen læser, så manipulation er
synlig på beslutningstidspunktet; og versionér definitionen af nøgletallet, fordi en stille omdefinering
(at ændre, hvad der tæller som et "opkald", en "sag" eller en "gennemførelse") i praksis svarer til at
ændre målet uden at sige det. Et [scorecard for offentlig værdi](../scorecard-for-offentlig-værdi/) er én
struktureret måde at forhindre, at et enkelt nøgletal læses isoleret, og
[resultatbaseret ansvarlighed](../resultatbaseret-ansvarlighed/) er disciplinen at vælge nøgletal på
befolkningsniveau, som et enkelt team ikke ensidigt kan forvrænge.

## Faldgruber

- **At vælge det mål, der er let at indsamle, frem for det meningsfulde**: tiden til at besvare et opkald
  er triviel at logge; om opkaldet løste borgerens problem er det ikke – men kun det sidste er resultatet.
  Modstå trangen til at falde tilbage på det, systemet allerede udsender.
- **Intet modmål**: ethvert nøgletal, der knyttes til penge eller omdømme, vil blive manipuleret i
  marginen; lever det med et parret mål, der fanger den sandsynlige manipulationsvej, før det
  offentliggøres.
- **At omdefinere målet uden en ændringslog**: at bytte "modtagne opkald" ud med "besvarede opkald" for
  at forskønne en tendens ødelægger tidsseriens troværdighed i det øjeblik, det opdages – offentliggør
  altid en ændringslog over definitionerne sammen med tallene.
- **At forveksle aktivitet med resultat**: at tælle gennemførte inspektioner er et output; at tælle
  virksomheder, der er bragt i overensstemmelse med reglerne, er tættere på resultatet (se
  [resultater versus output](../resultater-versus-output/)).

## Kilder

- National Audit Office, "Choosing the Right FABRIC: A Framework for Performance Information."
  <https://www.nao.org.uk/>
- Marilyn Strathern, "'Improving Ratings': Audit in the British University System," *Social
  Anthropology*, 1997 (den formulering af Goodharts lov, der oftest citeres).
- National Audit Office, investigations into NHS ambulance service performance reporting.
  <https://www.nao.org.uk/>
