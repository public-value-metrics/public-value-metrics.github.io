# Borgertilfredshedsmålinger

Borgertilfredshedsmålinger måler, hvordan mennesker vurderer deres direkte oplevelse af en offentlig tjeneste — distinkt fra tillid til institutioner generelt, og distinkt fra, om tjenesten faktisk opnåede et godt resultat. En tjeneste kan være vellidt og ineffektiv, eller effektiv og ulidt; gabet mellem de to er selv diagnostisk information, et leveringsteam bør holde øje med.

## Hvorfor det betyder noget

Tilfredshed måles ved to forskellige højder, der routinemæssigt sammenblandes. Ved tjenesteniveau kræver Storbritanniens nu-pensionerede Performance Platform og nutidens GOV.UK-tjenestemanual en pr.-tjeneste-tilfredshedsundersøgelse (typisk en fem-punkts »meget tilfreds« til »meget utilfreds«-skala, administreret ved transaktionspunktet) som en af fire obligatoriske tjeneste-KPI'er — se [tjenestestandarder og transaktionsmålinger](../tjenestestandarder-og-transaktionsmålinger/). Ved institutionelt niveau måler UK Civil Service People Survey medarbejderengagement og -oplevelse over hvert centralregeringsdepartement årligt, og separat undersøger OECD's »Trust in Government«-program offentlig tillid til national regering over medlemsstater, og sporer et langsigtet fald- og genoprettelsesmønster stærkt formet af kriser (2008-finanskrisen og COVID-19-pandemien producerede begge skarpe, synlige bevægelser i OECD-tillidstal). Grunden til, ingeniører, der bygger borgervendte tjenester, behøver at holde tilfredshed og resultat separate, er en kendt fejltilstand i tjenestedesign: en smukt designet, nem-at-bruge digital formular for en ydelseskrav kan score meget høj tilfredshed, mens den underliggende politik — berettigelsesregler, behandlingsbunker, tildelingsbeløb — efterlader krævereden ikke bedre stillet. Tilfredshed måler interfacet; den måler ikke værdien leveret bag det.

## Beregningen

```
Nettotilfredshed = % tilfreds (eller meget tilfreds) − %
                   utilfreds (eller meget utilfreds) (neutral-
                   /ingen-mening-svar udelukket fra begge
                   termer, men talt i svarbasen for at
                   beregne hver procentdel)

Tilfredshed-til-resultat-gab = tilfredshedsscore − resultat-
                   opnåelsesscore (begge normaliseret 0-100;
                   et stort positivt gab signalerer en
                   tjeneste, der "føles godt" men under-
                   leverer på substans)

Tillidsindeks (OECD-stil) = % af undersøgelsesresponder-
                   enterne, der svarer "ja" på "har du
                   tillid til [national regering]?" sporet
                   som en tidsserie, typisk opdelt efter
                   alder, indkomst, og uddannelse
```

## Gennemregnet eksempel

**Lokal myndigheds ejendomsskat-e-faktureringstjeneste**: en tilfredshedsundersøgelse ved punktet for succesfuld transaktion viser 2.400 respondenter: 1.650 tilfredse/meget tilfredse, 250 utilfredse/meget utilfredse, 500 neutrale.

```
Nettotilfredshed = (1.650/2.400 × 100) − (250/2.400 × 100)
                  = 68,75% − 10,42%
                  = +58,3 nettotilfredshed
```

Dette ser stærkt ud isoleret. Men undersøgelsen vises kun til brugere, der *succesfuldt* fuldfører transaktionen — en kendt målingsbias (se faldgruber nedenfor). At koble den med fuldførelsesrate-målingen fra [tjenestestandarder og transaktionsmålinger](../tjenestestandarder-og-transaktionsmålinger/) viser, fuldførelse er kun 71 %, hvilket betyder:

```
Sand befolkningstilfredshed er umålt for de 29%, der
forlod rejsen — plausibelt den mest utilfredse kohorte,
da forladelse selv er et stærkt negativt signal,
undersøgelsen aldrig fanger.
```

**National-niveau-illustration (struktur af en OECD-stil-tillidsserie)**: national regeringstillid rapporteret til 42 % i år 1, faldende til 34 % i år 2 (et kriseår) og genoprettende til 39 % i år 3 — en trajektorie typisk for chok-og-partiel-genoprettelse-mønstret OECD dokumenterer over medlemsstater efter store kriser.

## Forbindelse til softwareudvikling

Instrumentér tilfredshedsundersøgelser ved hvert meningsfuldt udgangspunkt af en brugerrejse, ikke kun ved succesfuld fuldførelse — den enkelte mest almindelige ingeniørfejl i dette rum, og en, der stille omdanner en tilfredshedsmåling til en overleveren-bias-vanitetsmåling. Hvor muligt, kobl tilfredshedsscoren med en fuldførelses- eller resultatmåling på samme dashboard, så et team ikke kan fejre stigende tilfredshed, mens fuldførelse stille falder (se [kostpris pr. transaktion](../kostpris-pr-transaktion/) og [digital inklusion](../digital-inklusion/) for, hvem der udelukkes fra digital tilfredshedssampling i første omgang — ikke-digitale og assisteret-digitale brugere er systematisk underrepræsenterede i i-tjeneste-undersøgelser). Tilfredsheds- og tillidsdata fødrer også direkte ind i legitimitets-benet af [Moores strategiske trekant](../offentlig-værdi/), og tilhører »kunde«- og »legitimitets«-perspektiverne af en [offentlig værdi scorecard](../offentlig-værdi-scorecard/) — se [tillids-og-legitimitets-målinger](../tillids-og-legitimitetsmålinger/) for den institutionelle-niveau-modpart til denne tjeneste-niveau-måling.

## Faldgruber

- **Overleveren-bias i punkt-for-fuldførelse-undersøgelser.** Brugere, der forlader en rejse, ser aldrig undersøgelsen, så en høj i-tjeneste-tilfredshedsscore kan eksistere sammen med en lav fuldførelsesrate og en stor usynlig befolkning af utilfredse ikke-fuldførere.
- **At behandle tilfredshed som en proxy for resultat.** Et veldesignet interface for en dårligt designet politik scorer godt på tilfredshed og dårligt på resultat — rapporter altid begge, aldrig en som en stedfortræder for den anden.
- **Små, urepræsentative samples rapporteret med falsk præcision.** En tilfredshedsscore fra et par hundrede selvvalgte respondenter rapporteret til en decimal antyder en tillid, sample-størrelsen ikke kan understøtte.
- **At ignorere demografisk opdeling.** Nationale tillids- og tilfredshedstal, der ikke er opdelt efter alder, indkomst, handicap, eller digital adgang, kan maskere skarpt divergerende oplevelser over grupper — et mønster OECD's egne Trust in Government-udgivelser eksplicit opdeler for.

## Kilder

- OECD, »Trust in Government.« <https://www.oecd.org/en/topics/trust-in-government.html>
- UK Cabinet Office, »Civil Service People Survey« results.
  <https://www.gov.uk/government/collections/civil-service-people-survey-results>
- GOV.UK Service Manual, »Measuring Success.« <https://www.gov.uk/service-manual/measuring-success>
