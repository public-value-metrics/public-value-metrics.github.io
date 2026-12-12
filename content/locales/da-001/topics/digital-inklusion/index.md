# Digital inklusion

Digital inklusion er disciplinen at sikre, at "digitalt som udgangspunkt" ikke bliver til "kun digitalt" – at offentlige tjenester, der er designet omkring den billigste kanal, stadig fungerer for de borgere, der ikke kan eller vil bruge den uden hjælp. GDS opfandt den konkrete leveringsmekanisme, "assisteret digital" (assisted digital), som et obligatorisk krav til enhver offentlig digital tjeneste, ikke et valgfrit tilvalg.

## Hvorfor det er vigtigt

Government Digital Strategy fra 2012 formulerede ambitionen ligeud: digitale tjenester skulle bygges digitalt som udgangspunkt, men strategien erkendte selv, at omkring 10 % af de voksne briter ikke ville kunne bruge dem uden hjælp, og forpligtede ministerierne til at stille assisteret digital støtte til rådighed – en menneskeligt formidlet vej via telefon, personligt fremmøde eller en mellemmand – som en del af tjenesten, ikke som en separat reserveløsning, der skrues på senere. Den forpligtelse er i dag punkt 5 i [standarden for digitale tjenester](../standarden-for-digitale-tjenester/), "sørg for, at alle kan bruge tjenesten". Omfanget af den fortsatte udelukkelse følges af Lloyds Banking Groups årlige UK Consumer Digital Index: udgaven fra 2024 fandt, at omkring 1,6 millioner mennesker i Storbritannien stadig er offline, og at gruppen er stærkt overrepræsenteret blandt 70–79-årige, personer med en indkomst under £35.000 og pensionister eller ledige – netop den befolkningsgruppe, der oftest er afhængig af de offentlige tjenester, der bliver redesignet. Samme rapport fandt, at kun 48 % af den britiske arbejdsstyrke kunne løse alle 20 opgaver i rammeværket Essential Digital Skills. Udelukkelse er altså ikke et spørgsmål om forbindelse eller ej, men et spektrum af færdigheder, selvtillid og tillid, som et simpelt mål for "har bredbånd" helt overser.

## Matematikken

Digital inklusion er en ramme og et lighedstjek snarere end én formel, men den kan kombineres med kvantitativ værdivurdering gennem [fordelingsvægtning](../fordelingsvægtning/):

```
Naiv værdi af kanalskift:
  værdi = flyttet mængde × (omkostning_gammel − omkostning_digital)     [se besparelser ved kanalskift]

Værdi justeret for inklusion:
  værdi = (flyttet mængde × uvægtet besparelse)
        − (udelukkede brugere × omkostning til assisteret digital støtte)
        − (justering med fordelingsvægte for skade på udelukkede grupper,
           der mister adgang eller får en ringere tjeneste)

Assisteret digital er ikke restomkostningen ved fejl – det er en
designet kanal med sin egen [omkostning pr. transaktion](../omkostning-pr-transaktion/),
typisk langt højere pr. transaktion end digital selvbetjening, men
som regel stadig billigere end den gamle kanal, den delvis erstatter.
```

## Regneeksempel

**National ydelsestjeneste i stil med Universal Credit**: 2,5 millioner ansøgninger om året, hvor det vurderes, at anslået 10 % af ansøgerne har brug for assisteret digital støtte i overensstemmelse med planlægningsantagelsen i Government Digital Strategy.

```
Udelukket gruppe/gruppe med assisteret digital = 2.500.000 × 10 % = 250.000 ansøgninger/år

Omkostning for den assisterede digitale kanal (telefon + personlig støtte,
bemandet til at håndtere sårbarhed og kompleksitet) ≈ £9,50/ansøgning
  = 250.000 × £9,50 = £2.375.000/år

Omkostning ved digital selvbetjening for de øvrige 90 % ≈ £0,40/ansøgning
  = 2.250.000 × £0,40 = £900.000/år

Samlet omkostning pr. transaktion = (2.375.000 + 900.000) / 2.500.000
  = £1,31/ansøgning

Et design, der springer assisteret digital over for at ramme en lavere
overskrift for omkostning pr. transaktion (fx £0,40 samlet, uden de 250.000
udelukkede ansøgere), fjerner ikke omkostningen på £2,375 mio. – det
forvandler den til ydelser, der ikke søges, klagesager og efterfølgende
efterspørgsel efter kriseydelser, som lander på et helt andet budget.
```

## Sammenhængen med softwareudvikling

Assisteret digital er en designet kanal, hvilket betyder, at den har grænseflader, serviceniveauer og instrumentering som enhver anden: et telefonbaseret værktøj til sagsbehandlere, en portal for mellemmænd som Citizens Advice eller en kommune eller et forløb ved en kiosk med personlig betjening. At behandle den som en eftertanke – et telefonnummer med småt i stedet for en kanal, der overvejes allerede i opdagelsesfasen – er den mest udbredte måde, hvorpå tjenester dumper punkt 5 i [standarden for digitale tjenester](../standarden-for-digitale-tjenester/) ved vurderingen. Digital inklusion er lighedsperspektivet på alle andre emner i denne gruppe: den sætter et loft over, hvor aggressivt [besparelser ved kanalskift](../besparelser-ved-kanalskift/) kan realiseres, den er en post, der skal medtages ærligt i [omkostning pr. transaktion](../omkostning-pr-transaktion/), og den er den direkte anvendelse af [fordelingsvægtning](../fordelingsvægtning/) på digitale tjenester – en besparelse, der uforholdsmæssigt rammer mennesker, der allerede er digitalt og økonomisk udelukkede, bør vægtes ned og ikke behandles som en besparelse, der fordeles jævnt over befolkningen.

## Faldgruber

- **"Digitalt som udgangspunkt" læst som "kun digitalt"**: at lukke telefonlinjen eller skranken, når den digitale anvendelse passerer en tærskel, uden at kontrollere, at den resterende gruppe har et reelt brugbart alternativ.
- **At måle inklusion som forbindelse eller ej**: "har bredbånd" eller "ejer en smartphone" er en dårlig indikator for evnen til at gennemføre en bestemt transaktion – kløften i Essential Digital Skills (kun 48 % af den britiske arbejdsstyrke løser alle 20 opgaver ifølge Lloyds 2024) viser, at færdigheder og selvtillid betyder lige så meget som adgang.
- **At budgettere assisteret digital som en afrundingsfejl**: at sætte den af som en lille reservepost i stedet for en ordentlig kanal med sin egen [omkostning pr. transaktion](../omkostning-pr-transaktion/) og så blive overrasket, når den er underfinansieret og underbemandet ved lanceringen.
- **Kun at spørge dem, der gennemførte digitalt**: tilfredsheds- og brugbarhedsundersøgelser, der udelukkende gennemføres inde i tjenesten, går glip af de mennesker, der aldrig nåede så langt – netop den gruppe, arbejdet med digital inklusion skal beskytte.

## Kilder

- Cabinet Office, Government Digital Strategy (2012). <https://www.gov.uk/government/publications/government-digital-strategy>
- GOV.UK Service Manual, service standard, point 5: make sure everyone can use the service. <https://www.gov.uk/service-manual/service-standard/point-5-make-sure-everyone-can-use-the-service>
- Lloyds Banking Group, Consumer Digital Index. <https://www.lloydsbank.com/banking-with-us/whats-happening/consumer-digital-index.html>
- Ofcom, digital exclusion review. <https://www.ofcom.org.uk/>
