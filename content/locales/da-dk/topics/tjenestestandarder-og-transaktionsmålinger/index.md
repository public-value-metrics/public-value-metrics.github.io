# Tjenestestandarder og transaktionsmålinger

GOV.UK Service Standard er den britiske regerings 14-punkts-checkliste for at bygge og køre en offentlig digital tjeneste, og den kommer koblet med et lille, obligatorisk sæt kvantitative transaktionsmålinger — kostpris pr. transaktion, fuldførelsesrate, digital optagelse, og brugertilfredshed — teams skal offentliggøre for hver livecentralregeringstjeneste. Sammen er standarden og målingerne den operationelle, dagtil-dag-specialisering af de bredere offentlig-værdi- og KPI-rammer i dette repositorium, siktet direkte på softwareleveringsteams.

## Hvorfor det betyder noget

Service Standard, vedligeholdt i GOV.UK's tjenestemanual, kræver, hver punkt-i-tid-vurdering (alfa, beta, live) af en statslig digital tjeneste demonstrerer — blandt dens 14 punkter — at teamet forstår brugerbehov, arbejder i et multidisciplinært team, itererer og forbedrer frekvent, og *evaluerer redskaber, systemer, og arbejdsmåder*. Historisk sad dette sammen med en offentlig Performance Platform, hvor hver live-tjeneste offentliggjorde sine transaktionsdata åbent; denne platform er siden pensioneret, men den underliggende pligt til at måle og offentliggøre disse fire kernemålinger fortsætter gennem tjenestemanualens »måling-af-succes«-vejledning. Grunden til, dette differer fra et generisk software-KPI-dashboard, er, at disse målinger eksplicit blev designet som en koblet økonomisk model, ikke fire uafhængige scores: hele besparelsescasen for digital regering — Government Digital Services Digital Efficiency Report fandt digitale transaktioner groft 20 gange billigere end via telefon og omkring 50 gange billigere end ansigt-til-ansigt for sammenlignelige lokal-regerings-tjenester — materialiserer sig kun, hvis fuldførelsesrate forbliver høj og digital optagelse genuint stiger, snarere end blot at tilføje en billig kanal sammen med en uændret dyr en.

## Beregningen

```
Kostpris pr. transaktion = samlet tjenestedriftskostpris /
                           antal fuldførte transaktioner
Fuldførelsesrate          = fuldførte transaktioner / startede
                           transaktioner × 100
Digital optagelse         = digital-kanal-transaktioner / alle-
                           kanal-transaktioner × 100
Brugertilfredshed          = % tilfreds + meget tilfreds, i-
                           tjeneste 5-punkts-undersøgelse

Kanalskift-besparelse = transaktionsvolumen × optagelsesskift
                        × (kostpris pr. transaktion på den
                        gamle kanal − kostpris pr. transaktion
                        digitalt)

Fejlefterspørgsel-kostpris = (1 − fuldførelsesrate) ×
                        transaktioner forsøgt digitalt ×
                        kostpris for fallback-kanalen de
                        brugere derefter bruger i stedet
```

## Gennemregnet eksempel

**Illustrativ centralregerings-licensfornyelsestjeneste**, 2 millioner transaktioner/år, aktuelt 65 % telefon (£3,00/transaktion) og 35 % digital (£0,30/transaktion), fuldførelsesrate 80 %. Et redesign mod den 14-punkts Service Standard hæver digital optagelse til 60 % og fuldførelse til 92 %:

```
Optagelsesskift-besparelse = 2.000.000 × 0,25 × (3,00 − 0,30)
                            = £1.350.000/år

Fejlefterspørgsel-kostpris, før:
  2.000.000 × 0,35 × (1 − 0,80) × £3,00 = £420.000/år
  (forladere falder tilbage til telefon)

Fejlefterspørgsel-kostpris, efter:
  2.000.000 × 0,60 × (1 − 0,92) × £3,00 = £288.000/år

Netto fejlefterspørgsel-besparelse = £420.000 − £288.000
                                    = £132.000/år

Samlet årlig besparelse ≈ £1.350.000 + £132.000 = £1.482.000/år
```

Aritmetikken gør eksplicit, hvorfor fuldførelsesrate ikke er en sekundær måling: uden forbedringen fra 80 % til 92 % ville optagelsesskift-besparelsen delvist blive tilbagetaget af fejlefterspørgsel, der router frustrerede digitale brugere lige tilbage til den dyre telefonkanal.

## Forbindelse til softwareudvikling

Disse fire målinger er et arbejdseksempel på et kostpris-konsekvens-dashboard: en kostprismåling holdt separat fra tre resultat-/kvalitetsmålinger, med vilje aldrig kollapset til et enkelt score — samme disciplin argumenteret for i [KPI'er i den offentlige sektor](../kpier-i-den-offentlige-sektor/). For ingeniører bryder dette ned til konkret, ejbart arbejde: fuldførelsesrate er et tragt-instrumenterings-problem, og hvert forladelsespunkt i rejsen er, i princippet, lokaliserbart og fikserbart; kostpris pr. transaktion kræver genuin enhedskostprisregnskab inklusive personale-assisterede og papirkanal-kostpriser, ikke blot cloud-hosting-udgift (se [kostpris pr. transaktion](../kostpris-pr-transaktion/) og [samlet ejerskabskostpris i statslig IT](../samlet-ejerskabskostpris-i-statslig-it/)); og digital optagelse er en lighedsmåling i et effektivitets-kostume — borgere, der ikke kan eller vil skifte kanal, er disproportionalt ældre, handicappede, eller digitalt udelukkede, så aggressiv kanallukning omdanner en »besparelse« til en adgangsskade (se [digital inklusion](../digital-inklusion/) og [kanalskift-besparelser](../kanalskift-besparelser/)). Den 14-punkts-standard selv er processpecifikationen bag disse tal — se [digital tjenestestandard](../digital-tjenestestandard/) for standarden i fuld, og [borgertilfredshedsmålinger](../borgertilfredshedsmålinger/) for, hvordan tilfredshedstallet her relaterer til bredere tillidsmåling.

## Faldgruber

- **Optagelse opnået ved at lukke den alternative kanal.** At lukke en telefonlinje hæver digital-optagelses-procentdelen aritmetisk, mens den dumper fejlefterspørgsel på hvilken kanal, der er tilbage (ofte en dyrere assisteret-digital eller ansigt-til-ansigt-rute); mål altid helsystem-kostpris, ikke forholdet alene.
- **At måle fuldførelsesrate fra skridt to af tragten.** At starte »startede«-tællingen efter det første genuine frafaldspunkt smigrer fuldførelsesraten og skjuler det største fikserbare tab.
- **Kostpris pr. transaktion udelukkende assisteret-digital-støtte.** En kun-digital enhedskostpris, der ignorerer personaletiden brugt på at hjælpe brugere, der ikke kan selvbetjene, underestimerer den sande kostpris af kanalen.
- **At offentliggøre målinger uden en delt definition over tjenester.** »Transaktion« og »fuldført« betyder forskellige ting over forskellige tjenesteteams, med undtagelse af hvor definitionerne er standardiserede og versionerede, hvilket gør tvær-tjeneste-sammenligning upålideligt.

## Kilder

- GOV.UK Service Manual, »The Service Standard.« <https://www.gov.uk/service-manual/service-standard>
- GOV.UK Service Manual, »Measuring Success — Data You Must Publish.«
  <https://www.gov.uk/service-manual/measuring-success/data-you-must-publish>
- GOV.UK, »Digital Efficiency Report.«
  <https://www.gov.uk/government/publications/digital-efficiency-report/digital-efficiency-report>
