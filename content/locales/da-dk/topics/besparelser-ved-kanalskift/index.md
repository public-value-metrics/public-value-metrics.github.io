# Besparelser ved kanalskift

Besparelser ved kanalskift er den forventede omkostningsreduktion ved at flytte transaktioner fra dyre kanaler – telefon, personlig betjening ved skranken, papirpost – til billig digital selvbetjening. Det er den økonomiske motor bag "digitalt som udgangspunkt", og samtidig den post i business casen, der oftest er forkert, fordi den antagelse, den hviler på – at de analoge kanaler skrumper, efterhånden som den digitale anvendelse stiger – kun nogle gange holder.

## Hvorfor det er vigtigt

Regnestykket ser uangribeligt ud med tallene for [omkostning pr. transaktion](../omkostning-pr-transaktion/) fra Digital Efficiency Report: flyt en million transaktioner fra et personligt fremmøde til £8,62 til en digital transaktion til £0,15, og besparelsen er over £8 mio. Men en besparelse bliver først til frigjorte midler, der kan bruges andre steder, hvis den skrumpende kanals *faste kapacitet* faktisk afvikles – pladserne i callcentret, personalet ved skranken, minutterne i telefonkontrakten – og kommunernes digitaliseringsprogrammer har gang på gang konstateret, at den samlede kontaktmængde ikke falder i takt med den digitale anvendelse. Undersøgelser fra kommunale digitaliseringsprogrammer og organisationer som Socitm og Local Government Association har dokumenteret et tilbagevendende mønster: digitale kanaler tiltrækker reelt ny kontakt (borgere, der ikke ville have ringet eller mødt op, gør det nu, fordi det er lettere), og en betydelig andel af de "digitale" transaktioner går i stå undervejs og fører alligevel til et telefonopkald. Telefonmængden falder derfor langt mindre, end den digitale andel skulle tilsige, og falder nogle gange slet ikke i absolutte tal, selv om dens *andel* af den samlede kontakt går ned.

## Matematikken

```
Bruttobesparelse ved kanalskift = flyttet mængde × (omkostning_gammel_kanal − omkostning_digital)

Nettobesparelse (realiseret) = bruttobesparelse
                             − ny/skjult efterspørgsel skabt af den lettere kanal
                             − omkostning ved fejlefterspørgsel (digitale fejl, der
                               alligevel fører til et opkald eller fremmøde)
                             − omkostning ved fast kapacitet, der ikke er afviklet (et
                               callcenter kan kun skære personale i hele enheder;
                               et fald i mængden på 15 % giver sjældent mulighed
                               for at skære 15 % af medarbejderne)

Realiseringstærskel: besparelser kan først bogføres, når mængden falder
under det niveau, den gamle kanal kan bemande ved sit næste, mindre
kapacitetstrin (fx en hel vagt, en hel skranke eller et helt
kontraktfastsat bemandingsinterval mindre)
```

## Regneeksempel

**En amtskommunes tjeneste for fornyelse af parkeringskort for handicappede (blue badge)**: 60.000 fornyelser om året, tidligere 100 % via telefon/papir til £6,40 pr. transaktion. En ny digital tjeneste lanceres og når 65 % digital anvendelse inden for et år, til £0,30 pr. digital transaktion.

```
Naiv beregning (brutto):
  39.000 flyttet × (£6,40 − £0,30) = £237.900/år

Hvad der faktisk skete ifølge kommunens data fra kontaktcentret:
  Telefonmængden faldt fra 60.000/år til 46.000/år (−23 %, ikke −65 %)
  fordi: 9.000 digitale forløb mislykkedes og førte til et opfølgende opkald
         (lækage fra fejlefterspørgsel), og 4.000 personer, der tidligere
         slet ikke fornyede, nu gør det, fordi det var let online
         (skjult efterspørgsel – en reel forbedring af adgangen, men ikke
         en besparelse)

  Kontaktcentret bemandes i trin på 8.000 opkald pr. årsværk;
  et fald på 14.000 opkald (60.000 → 46.000) frigør 1,75 årsværk, i praksis
  rundet ned til 1 årsværk, der faktisk flyttes = £34.000/år

Realiseret besparelse = £34.000/år plus den undgåede udviklings-/driftsomkostning
  for den digitale kanal på 39.000 transaktioner ≈ £34.000 + (39.000 × £0,30
  digital omkostning, der allerede er talt med) – en brøkdel af overskriftens £237.900,
  selv om tjenesten utvetydigt er bedre for brugerne.
```

## Sammenhængen med softwareudvikling

Lektien for udviklere er, at besparelser ved kanalskift realiseres gennem *driftsmæssige* beslutninger (vagtplaner, afvikling, genforhandling af kontrakter), ikke ved at softwaren bliver leveret – et team kan opfylde hvert eneste punkt i [standarden for digitale tjenester](../standarden-for-digitale-tjenester/) og alligevel levere en nettobesparelse på nul, hvis ingen afvikler den gamle kanals faste kapacitet. At instrumentere fejlefterspørgsel (hvor i det digitale forløb brugerne giver op, og hvad de gør bagefter) er et løseligt problem inden for tragtanalyse og det enkeltstående tiltag med størst løftestang, et udviklingsteam kan gøre for at beskytte besparelsescasen. Det er også den direkte forbindelse til [omkostning pr. transaktion](../omkostning-pr-transaktion/), som fejlefterspørgsel i det stille puster op. Se [gevinstrealisering](../gevinstrealisering/) for den bredere disciplin at tjekke, at en business cases besparelser faktisk lander, og [digital inklusion](../digital-inklusion/) for, hvorfor den analoge kanal normalt ikke kan og ikke bør afvikles helt.

## Faldgruber

- **At antage en-til-en-substitution mellem kanaler**: at modellere den digitale anvendelse som en direkte fratrækning i mængden af opkald og fremmøder og se bort fra den skjulte efterspørgsel og den lækage fra fejlefterspørgsel, som kommunal forskning i kanalskift har dokumenteret.
- **At bogføre bruttobesparelser før afvikling**: at medregne besparelsen i business casen det år, anvendelsen stiger, og ikke det år (om nogensinde), den gamle kanals kapacitet faktisk skæres ned.
- **At overse, at personaleomkostninger falder i trin**: et fald i mængden på 20 % bliver sjældent til et fald i omkostningerne på 20 %, fordi kontaktcentre og skranker bemandes i hele trin, ikke glidende.
- **At behandle skjult efterspørgsel som spild**: ny kontakt fra brugere, der tidligere var udelukket eller afskrækket, er en reel stigning i [offentlig værdi](../offentlig-værdi/), ikke en modelfejl – den bør rapporteres som et adgangsresultat, ikke modregnes som støj.

## Kilder

- Cabinet Office, Digital Efficiency Report (2012). <https://www.gov.uk/government/publications/digital-efficiency-report/digital-efficiency-report>
- Local Government Association, digital transformation and channel shift resources. <https://www.local.gov.uk/our-support/efficiency-and-income-generation/digital-transformation>
- Socitm, local public services digital insight research. <https://www.socitm.net/>
