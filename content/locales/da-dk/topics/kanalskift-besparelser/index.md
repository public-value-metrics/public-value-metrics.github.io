# Kanalskift-besparelser

Kanalskift-besparelser er den projekterede kostprisreduktion fra at flytte transaktionsvolumen ud af dyre kanaler — telefon, ansigt-til-ansigt-skranker, papirpost — ind i billig digital selvbetjening. Det er den finansielle motor bag »digital-som-standard,« og også linjeposten i business-casen mest sandsynligt at være forkert, fordi antagelsen, den hviler på — at offline-kanaler skrumper, mens digital optagelse stiger — kun nogle gange er sand.

## Hvorfor det betyder noget

Aritmetikken ser umodsigelig ud ved brug af [kostpris-pr.-transaktion](../kostpris-pr-transaktion/)-figurerne fra Digital Efficiency Report: skift en million transaktioner fra et £8,62-ansigt-til-ansigt-besøg til en £0,15-digital-en, og besparelsen er over £8 millioner. Men en besparelse bliver kun kontant frigjort til gendeployering, hvis den skrumpende kanals *faste kapacitet* faktisk afvikles — callcentrets sæder, skranke-personalet, telefon-kontrakten-minutter — og lokal-regerings-digitale-transformations-programmer har gentagne gange fundet, total kontakt-volumen falder ikke i takt med digital optagelse. Forskning fra lokal-myndigheds-digitale-transformations-programmer og organer som Socitm og Local Government Association har dokumenteret et tilbagevendende mønster: digitale kanaler attraherer genuint ny kontakt (borgere, der ikke ville have ringet eller besøgt, gør det nu, fordi det er lettere), og en meningsfuld andel af »digitale« transaktioner fejler midtvejs og genererer et telefonopkald alligevel — så telefonvolumen falder med langt mindre end digital-optagelses-procentdelen ville antyde, nogle gange ikke faldende overhovedet i absolutte termer, selv da dens *andel* af samlet kontakt falder.

## Beregningen

```
Brutto kanalskift-besparelse = flyttet volumen × (kostpris_gam
                              mel_kanal − kostpris_digital)

Netto (realiseret) besparelse = brutto besparelse
                       − ny/skygge-efterspørgsel skabt af den
                         lettere kanal
                       − fejlefterspørgsel-kostpris (digitale
                         fejl, der stadig genererer et
                         telefonopkald eller skranke-besøg)
                       − kostpris af uafviklet fast kapacitet
                         (et callcenter kan kun afskedige
                         personale i diskrete enheder; et 15%-
                         volumen-fald lader dig sjældent skære
                         15% af hovedtælling)

Realiseringstærskel: besparelser er kun bankable, når volumen
falder under niveauet, den gamle kanal kan bemande ved sit
næst-mindre diskrete kapacitets-skridt (f.eks. at tabe et helt
skift, et helt skrivebord, en kontraheret hovedtællings-bånd)
```

## Gennemregnet eksempel

**Amtskommunes blå-mærke-fornyelsestjeneste**: 60.000 fornyelser/år, tidligere 100 % telefon/papir ved £6,40 pr. transaktion. En ny digital tjeneste lancerer og når 65 % digital optagelse inden for et år, ved £0,30 pr. digital transaktion.

```
Naiv (brutto) besparelses-beregning:
  39.000 flyttet × (£6,40 − £0,30) = £237.900/år

Hvad faktisk skete, per kommunens kontaktcenter-data:
  Telefonvolumen faldt fra 60.000/år til 46.000/år (−23%, ikke
  −65%) fordi: 9.000 digitale rejser fejlede og genererede en
  opfølgnings-opkald (fejlefterspørgsel-lækage), og 4.000
  mennesker, der tidligere ikke fornyede overhovedet, gør det
  nu, da de fandt det nemt online (skygge-efterspørgsel — en
  genuin adgangsforbedring, men ikke en besparelse)

  Telefon-kontaktcenter er bemandet i bånd af 8.000 opkald/FTE;
  et 14.000-opkald-fald (60.000 → 46.000) frigiver 1,75 FTE,
  rundet ned i praksis til 1 FTE faktisk gendeployeret
  = £34.000/år

Realiseret besparelse = £34.000/år plus den digital-kanal-
  bygge-/drifts-kostpris undgået på 39.000 transaktioner
  ≈ £34.000 + (39.000 × £0,30 digital kostpris allerede talt)
  — en fraktion af £237.900-overskriften, selv om tjenesten
  stadig utvetydigt er bedre for brugere.
```

## Forbindelse til softwareudvikling

Ingeniørlektionen er, at kanalskift-besparelser realiseres af *operationelle* beslutninger (vagtplanlægning, afvikling, kontrakt-genforhandling), ikke af softwaren, der leveres — et team kan ramme hvert [digital tjenestestandard](../digital-tjenestestandard/)-punkt og stadig levere nul netto besparelse, hvis ingen afvikler den gamle kanals faste kapacitet. At instrumentere fejlefterspørgsel (hvor i den digitale rejse brugere forlader, og hvad de gør derefter) er et løsbart tragt-analytik-problem og den enkelte højeste-indflydelse-ting et ingeniørteam kan gøre for at beskytte besparelses-casen; det er også det direkte link til [kostpris-pr.-transaktion](../kostpris-pr-transaktion/), som fejlefterspørgsel stille inflaterer. Se [fordelsrealisering](../fordelsrealisering/) for den bredere disciplin at kontrollere, en business-cases besparelser faktisk lander, og [digital inklusion](../digital-inklusion/) for, hvorfor den offline-kanal normalt ikke kan, og ikke bør, blive fuldt afviklet.

## Faldgruber

- **At antage 1:1-kanal-substitution.** At modellere digital optagelse som en direkte subtraktion fra telefon-/skranke-volumen, ignorerende skygge-efterspørgsel og fejlefterspørgsel-lækage dokumenteret i lokal-regerings-kanalskift-forskning.
- **At bogføre brutto besparelser før afvikling.** At tælle besparelsen i business-casen det år, optagelse stiger, ikke det år (om noget), den gamle kanals kapacitet faktisk skæres.
- **At ignorere trin-funktions-naturen af bemandings-kostpriser.** Et 20 %-volumen-fald konverterer sjældent til et 20 %-kostpris-fald, fordi kontaktcentre og skranker er bemandet i diskrete bånd, ikke kontinuerligt.
- **At behandle skygge-efterspørgsel som spild.** Ny kontakt fra tidligere-udelukkede eller tidligere-afskrækkede brugere er en rigtig stigning i [offentlig værdi](../offentlig-værdi/), ikke en modelleringsfejl — det bør rapporteres som et adgangsresultat, ikke nettet ned som noise.

## Kilder

- Cabinet Office, Digital Efficiency Report (2012). <https://www.gov.uk/government/publications/digital-efficiency-report/digital-efficiency-report>
- Local Government Association, digital transformation and channel shift resources. <https://www.local.gov.uk/our-support/efficiency-and-income-generation/digital-transformation>
- Socitm, local public services digital insight research. <https://www.socitm.net/>
