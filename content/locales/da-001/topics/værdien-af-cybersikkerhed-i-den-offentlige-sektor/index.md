# Værdien af cybersikkerhed i den offentlige sektor

Værdien af cybersikkerhed i den offentlige sektor er disciplinen at prissætte risikoreduktion: hvad er det værd at gøre et brud på borgernes data mindre sandsynligt, når sikkerhedsudgifter ikke giver noget synligt output, når de virker, og et meget synligt, når de svigter? For en tjeneste, der rummer ydelsessager, sundhedsdata eller skatteoplysninger, er egenskaben "usynlig, når den virker" netop grunden til, at den har brug for et eksplicit argument om værdi, ikke bare en afkrydsning for compliance.

## Hvorfor det er vigtigt

Det britiske National Cyber Security Centres Cyber Assessment Framework (CAF) giver offentlige organisationer en struktureret måde at gøre sikkerhed til en disciplin, der kan vurderes og er baseret på resultater, frem for en tjekliste: den definerer fire overordnede mål (styring af sikkerhedsrisici, beskyttelse mod cyberangreb, opdagelse af cybersikkerhedshændelser og begrænsning af hændelsers virkning), opdelt i bidragende resultater, som en systemejer kan vurderes op imod, i samme ånd som punkt 9 i [standarden for digitale tjenester](../standarden-for-digitale-tjenester/) ("skab en sikker tjeneste, der beskytter brugernes privatliv"). Det, som CAF-vurderingen beskytter imod, har en dokumenteret pris: IBM's Cost of a Data Breach Report følger den gennemsnitlige omkostning ved brud fordelt på sektorer og har gang på gang fundet den offentlige sektor i den lave ende sammenlignet med finans eller sundhed – nyere udgaver sætter gennemsnittet for den offentlige sektor til omkring $2,6–2,9 mio. pr. brud – men "lavere end finans" er ikke "lavt", og brud i den offentlige sektor har omkostninger, som rapportens tal ikke fuldt indfanger: tab af borgernes tillid til de digitale kanaler, som trykker den [digitale anvendelse](../besparelser-ved-kanalskift/), som business cases for kanalskift afhænger af, og den politiske og juridiske omkostning ved at eksponere data, som staten i første omgang tvang borgerne til at aflevere.

## Matematikken

Investeringer i sikkerhed værdisættes på samme måde som enhver udgift til risikoreduktion: som en reduktion af det forventede tab ved hjælp af den klassiske identitet fra risikostyring.

```
Årligt forventet tab (ALE) = Forventet tab ved én hændelse (SLE)
                            × Årlig hyppighed (ARO)

Værdien af en sikkerhedskontrol =
  ALE_før_kontrol − ALE_efter_kontrol − årlig omkostning ved kontrollen

En kontrol er værd at finansiere, når:
  (ALE_før − ALE_efter) > årlig omkostning ved kontrollen

CAF-vurderingen giver ikke direkte en sandsynlighed, men en tjenestes
CAF-resultatprofil (hvilke bidragende resultater der er "opnået",
"delvis opnået" eller "ikke opnået") er et rimeligt input til at
skønne over ARO – et system med ustyret privilegeret adgang eller uden en
afprøvet plan for hændelseshåndtering har en væsentligt højere realistisk
ARO end et system, der har begge dele på plads.
```

## Regneeksempel

**En amtskommunes sagsbehandlingssystem med sager på socialområdet for 40.000 borgere**:

```
Forventet tab ved én hændelse (omkostning ved brud) ud fra et gennemsnit
for den offentlige sektor fra en nyere udgave af IBM's Cost of a Data Breach
Report ≈ £2,1 mio. (omregnet tal for størrelsesorden – udled det altid på ny
fra den aktuelle udgave af rapporten i stedet for at genbruge et fast tal)

Nuværende ARO (ustyret privilegeret adgang, ingen afprøvet hændelses-
håndtering ifølge en intern CAF-selvevaluering med flere resultater
"ikke opnået") ≈ anslået 8 % om året
  ALE_før = £2,1 mio. × 0,08 = £168.000/år

Foreslået kontrol: styring af privilegeret adgang + afprøvet plan for
hændelseshåndtering, der flytter de relevante CAF-resultater til "opnået",
anslået at sænke ARO til 3 %/år
  ALE_efter = £2,1 mio. × 0,03 = £63.000/år

Årlig omkostning ved kontrollen (værktøjer + proces + afprøvning) = £45.000

Kontrollens værdi = (168.000 − 63.000) − 45.000 = £60.000/år
  netto positiv – finansiér den. Regnestykket viser også, at kontrollen
  stadig ville være værd at finansiere ved næsten tre gange omkostningen,
  hvilket er den slags følsomhedstjek, der bør følge ethvert ALE-tal, der
  er bygget på skønnede sandsynligheder.
```

## Sammenhængen med softwareudvikling

Udviklerne ejer de fleste af håndtagene i ALE-ligningen: design af adgangskontrol, hygiejne i afhængigheder og opdateringer, dækning af logning og detektion samt værktøjer til hændelseshåndtering flytter alle direkte ARO-leddet, og derfor læses en CAF-vurdering lige så meget som en teknisk arkitekturgennemgang som en politikrevision. Det er [teknisk gæld som udhuling af offentlig værdi](../teknisk-gæld-som-udhuling-af-offentlig-værdi/) i sin mest akutte form – systemer uden opdateringer, uden overvågning og med dårlig adgangskontrol er gæld, hvis rentebetaling er halerisiko, ikke en jævn bremse – og det bør afstemmes med [samlede ejeromkostninger for offentlig it](../samlede-ejeromkostninger-for-offentlig-it/), så sikkerhedsudgifter ikke behandles som adskilt fra systemets reelle driftsomkostning. Det er også et direkte input til vurderinger af [valuta for pengene](../valuta-for-pengene/) efter Green Book: den risikojusterede omkostning er en del af "omkostningssiden" i enhver vurdering af muligheder, ikke en eftertanke, der skrues på til sidst.

## Faldgruber

- **At behandle CAF-selvevalueringen som selve sikkerheden**: en gennemført vurdering beskriver en sikkerhedstilstand; den skaber ikke en – værdien ligger i de opnåede resultater, ikke i dokumentet.
- **At bruge globale gennemsnitlige omkostninger ved brud som lokalt skøn uden justering**: IBM's tal er gennemsnit på tværs af store, varierede stikprøver; en lille kommunes realistiske forventede tab ved én hændelse er sjældent det samme som et ministeriums.
- **At overse psykologien omkring halerisiko i investeringsbeslutninger**: en lav årlig sandsynlighed gør det let at udskyde sikkerhedsudgifter i det uendelige, lige indtil det år, hvor det går galt – at følsomhedsteste ALE-beregningen mod et spænd af ARO'er, som i regneeksemplet, modvirker det.
- **Kun at tælle omkostningen ved brud i IBM-stil, ikke omkostningen i tillid**: et brud, der mindsker borgernes villighed til at bruge digitale kanaler, udhuler argumentet for [besparelser ved kanalskift](../besparelser-ved-kanalskift/) i årevis bagefter – en omkostning, der sjældent indgår i skøn over omkostninger ved brud.

## Kilder

- National Cyber Security Centre, Cyber Assessment Framework. <https://www.ncsc.gov.uk/collection/caf>
- IBM, Cost of a Data Breach Report. <https://www.ibm.com/reports/data-breach>
- GOV.UK Service Manual, service standard, point 9: create a secure service which protects users' privacy. <https://www.gov.uk/service-manual/service-standard/point-9-create-a-secure-service>
