# Servicestandarder og transaktionsmålinger

GOV.UK Service Standard er den britiske stats tjekliste med 14 punkter for at bygge og drive en offentlig
digital tjeneste, og den kommer sammen med et lille, obligatorisk sæt kvantitative transaktionsmål –
omkostning pr. transaktion, gennemførelsesrate, digital anvendelse og brugertilfredshed – som teams skal
offentliggøre for hver tjeneste i drift i centraladministrationen. Tilsammen er standarden og målene den
driftsmæssige, daglige specialisering af de bredere rammer for offentlig værdi og nøgletal i dette
repository, rettet direkte mod softwareleveranceteams.

## Hvorfor det er vigtigt

Service Standard, som vedligeholdes i GOV.UK's Service Manual, kræver, at hver vurdering på et givet
tidspunkt (alfa, beta, drift) af en offentlig digital tjeneste påviser – blandt de 14 punkter – at teamet
forstår brugernes behov, arbejder i et tværfagligt team, itererer og forbedrer ofte og *vurderer
værktøjer, systemer og arbejdsformer*. Historisk set lå det ved siden af en offentlig Performance Platform,
hvor hver tjeneste i drift offentliggjorde sine transaktionsdata åbent; platformen er siden lukket, men den
underliggende forpligtelse til at måle og offentliggøre disse fire kernemål består gennem Service Manuals
vejledning "measuring success". Grunden til, at det adskiller sig fra et generisk dashboard med nøgletal
for software, er, at målene udtrykkeligt blev designet som én sammenhængende økonomisk model, ikke fire
uafhængige scorer: hele besparelsescasen for digital forvaltning – Government Digital Service's Digital
Efficiency Report fandt digitale transaktioner omkring 20 gange billigere end via telefon og omkring 50
gange billigere end ved personligt fremmøde for sammenlignelige kommunale tjenester – bliver kun til
virkelighed, hvis gennemførelsesraten forbliver høj, og den digitale anvendelse reelt stiger, i stedet for
at man blot tilføjer en billig kanal ved siden af en uændret dyr.

## Matematikken

```
Omkostning pr. transaktion = tjenestens samlede driftsomkostning / antal gennemførte transaktioner
Gennemførelsesrate         = gennemførte transaktioner / påbegyndte transaktioner × 100
Digital anvendelse         = transaktioner i den digitale kanal / transaktioner i alle kanaler × 100
Brugertilfredshed          = % tilfredse + meget tilfredse i en femtrinsundersøgelse i tjenesten

Besparelse ved kanalskift = transaktionsmængde × skift i anvendelse × (omkostning pr. transaktion i
                            den gamle kanal − omkostning pr. transaktion digitalt)

Omkostning ved fejlefterspørgsel = (1 − gennemførelsesrate) × digitalt forsøgte transaktioner ×
                                   omkostningen ved den reservekanal, brugerne så bruger i stedet
```

## Regneeksempel

**Illustrativ statslig tjeneste til fornyelse af tilladelser**, 2 millioner transaktioner om året, i dag
65 % via telefon (£3,00/transaktion) og 35 % digitalt (£0,30/transaktion), gennemførelsesrate 80 %. Et
redesign efter Service Standards 14 punkter løfter den digitale anvendelse til 60 % og gennemførelsen til
92 %:

```
Besparelse ved skift i anvendelse = 2.000.000 × 0,25 × (3,00 − 0,30) = £1.350.000/år

Omkostning ved fejlefterspørgsel, før:
  2.000.000 × 0,35 × (1 − 0,80) × £3,00 = £420.000/år (dem, der opgiver, falder tilbage til telefon)

Omkostning ved fejlefterspørgsel, efter:
  2.000.000 × 0,60 × (1 − 0,92) × £3,00 = £288.000/år

Nettobesparelse på fejlefterspørgsel = £420.000 − £288.000 = £132.000/år

Samlet årlig besparelse ≈ £1.350.000 + £132.000 = £1.482.000/år
```

Regnestykket gør det eksplicit, hvorfor gennemførelsesraten ikke er et sekundært mål: uden forbedringen fra
80 % til 92 % ville besparelsen ved skiftet i anvendelse delvis blive ædt op af fejlefterspørgsel, der sender
frustrerede digitale brugere direkte tilbage til den dyre telefonkanal.

## Sammenhængen med softwareudvikling

Disse fire mål er et fungerende eksempel på et dashboard for omkostninger og konsekvenser: ét
omkostningsmål holdt adskilt fra tre mål for resultat og kvalitet, bevidst aldrig sammenfattet til én
score – den samme disciplin, der argumenteres for i [nøgletal i den offentlige sektor](../nøgletal-i-den-offentlige-sektor/).
For udviklere bliver det til konkret arbejde, der kan ejes: gennemførelsesraten er et problem med
instrumentering af tragten, og hvert sted i forløbet, hvor brugerne opgiver, kan i princippet lokaliseres og
rettes; omkostning pr. transaktion kræver reelt regnskab for enhedsomkostninger, der omfatter omkostningerne
til personaleassistance og papirkanal, ikke kun udgifter til cloudhosting (se
[omkostning pr. transaktion](../omkostning-pr-transaktion/) og
[samlede ejeromkostninger for offentlig it](../samlede-ejeromkostninger-for-offentlig-it/)); og digital
anvendelse er et lighedsmål i effektivitetens dragt – de borgere, der ikke kan eller vil skifte kanal, er
uforholdsmæssigt ofte ældre, har handicap eller er digitalt udelukkede, så en aggressiv lukning af kanaler
forvandler en "besparelse" til en skade på adgangen (se [digital inklusion](../digital-inklusion/) og
[besparelser ved kanalskift](../besparelser-ved-kanalskift/)). Selve standarden med 14 punkter er
processpecifikationen bag tallene – se [standarden for digitale tjenester](../standarden-for-digitale-tjenester/)
for standarden i sin helhed og [målinger af borgertilfredshed](../målinger-af-borgertilfredshed/) for,
hvordan tilfredshedstallet her hænger sammen med bredere måling af tillid.

## Faldgruber

- **Anvendelse vundet ved at lukke den alternative kanal**: at lukke en telefonlinje løfter aritmetisk
  andelen af digital anvendelse, mens fejlefterspørgslen dumpes over på den kanal, der er tilbage (ofte en
  dyrere vej med assisteret digital eller personligt fremmøde); mål altid hele systemets omkostning, ikke
  kun forholdstallet.
- **At måle gennemførelsesraten fra tragtens andet trin**: at begynde optællingen af "påbegyndte" efter det
  første reelle frafaldspunkt forskønner gennemførelsesraten og skjuler det største tab, der kan rettes.
- **Omkostning pr. transaktion uden assisteret digital støtte**: en rent digital enhedsomkostning, der ser
  bort fra den personaletid, der bruges på at hjælpe brugere, som ikke kan betjene sig selv, undervurderer
  kanalens reelle omkostning.
- **At offentliggøre mål uden en fælles definition på tværs af tjenester**: "transaktion" og "gennemført"
  betyder forskellige ting i forskellige tjenesteteams, medmindre definitionerne er standardiserede og
  versionerede, hvilket gør sammenligninger på tværs af tjenester upålidelige.

## Kilder

- GOV.UK Service Manual, "The Service Standard." <https://www.gov.uk/service-manual/service-standard>
- GOV.UK Service Manual, "Measuring Success – Data You Must Publish."
  <https://www.gov.uk/service-manual/measuring-success/data-you-must-publish>
- GOV.UK, "Digital Efficiency Report."
  <https://www.gov.uk/government/publications/digital-efficiency-report/digital-efficiency-report>
