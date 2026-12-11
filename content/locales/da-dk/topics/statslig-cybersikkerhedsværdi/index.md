# Statslig cybersikkerhedsværdi

Statslig cybersikkerhedsværdi er disciplinen at prissætte risikoreduktion: hvad er det værd at gøre et brud på borgerdata mindre sandsynligt, givet at sikkerhedsudgift producerer intet synligt output, når den virker, og en meget synlig en, når den fejler? For en tjeneste, der holder ydelsesregistre, sundhedsdata, eller skatteregistre, er den »usynlig-når-virkende«-egenskab netop, hvorfor den behøver et eksplicit værdi-argument, ikke blot en compliance-afkrydsning.

## Hvorfor det betyder noget

UK National Cyber Security Centres Cyber Assessment Framework (CAF) giver statslige organisationer en struktureret måde at gøre sikkerhed til en vurderbar, resultat-baseret disciplin snarere end en checkliste: det definerer fire højt-niveau-mål (styring af sikkerhedsrisiko, beskyttelse mod cyberangreb, detektion af cybersikkerhedshændelser, og minimering af incidenters impact) brudt ind i bidragende resultater, en systemejer kan vurderes mod, i samme ånd som [digital tjenestestandard](../digital-tjenestestandard/)s punkt 9 (»skab en sikker tjeneste, der beskytter brugeres privathed«). Hvad CAF-vurdering beskytter mod har en dokumenteret prisetiket: IBMs Cost of a Data Breach Report sporer gennemsnitlig brud-kostpris efter sektor, og har konsekvent fundet den offentlige sektor mod den lavere ende af intervallet sammenlignet med finans eller sundhedsvæsen — seneste udgaver sætter den offentlige-sektor-gennemsnit omkring $2,6-2,9 millioner pr. brud — men »lavere end finans« er ikke »lav,« og statslige brud bærer kostpriser, rapportens tal ikke fuldt fanger: tab af borgertillid til digitale kanaler, hvilket undertrykker den [digitale optagelse](../kanalskift-besparelser/), kanalskift-business-cases afhænger af, og den politiske og juridiske kostpris af at eksponere data, staten tvang borgere til at overlevere i første omgang.

## Beregningen

Sikkerhedsinvestering værdisættes, som al risikoreduktions-udgift værdisættes: som en forventet-tab-reduktion, ved brug af den klassiske risiko-styrings-identitet.

```
Annualiserettabforventning (ALE) = Enkelttabforventning (SLE)
                                  × Annualiseretforekomstrate
                                  (ARO)

Værdi af en sikkerhedskontrol =
  ALE_før_kontrol − ALE_efter_kontrol − årlig kostpris af
  kontrollen

En kontrol er værd at finansiere, når:
  (ALE_før − ALE_efter) > årlig kostpris af kontrollen

CAF-vurdering udsender ikke direkte en sandsynlighed, men en
tjenestes CAF-resultat-profil (hvilke bidragende resultater er
"opnået," "delvist opnået," eller "ikke opnået") er et
rimeligt proxy-input til at estimere ARO — et system med
ustyret privilegeret adgang eller ingen testet incident-
respons-plan har en materielt højere realistisk ARO end en
med begge på plads.
```

## Gennemregnet eksempel

**Amtskommunes sagsstyringssystem, der holder socialomsorgsregistre for 40.000 indbyggere**:

```
Enkelttabforventning (brud-kostpris), ved brug af en offentlig-
sektor-gennemsnit fra en seneste IBM Cost of a Data Breach
Report ≈ £2,1m (konverteret, størrelsesorden-figur — altid
genudled fra den aktuelle rapport-udgave snarere end at
genbruge et fast tal)

Aktuel ARO (ustyret privilegeret adgang, ingen testet
incident-respons, per en intern CAF-selvvurdering, der viser
multiple "ikke opnået"-resultater) ≈ estimeret 8% pr. år
  ALE_før = £2,1m × 0,08 = £168.000/år

Foreslået kontrol: privilegeret-adgangs-styring + testet
incident-respons-plan, der flytter de relevante CAF-resultater
til "opnået", estimeret at skære ARO til 3%/år
  ALE_efter = £2,1m × 0,03 = £63.000/år

Årlig kostpris af kontrollen (redskaber + proces + testning)
= £45.000

Værdi af kontrollen = (168.000 − 63.000) − 45.000 = £60.000/år
  netto positiv — finansiér den. Aritmetikken viser også,
  kontrollen stadig ville være værd at finansiere ved næsten
  tre gange kostprisen, hvilket er den type sensitivitets-
  kontrol, der bør følge enhver ALE-figur bygget på
  estimerede sandsynligheder.
```

## Forbindelse til softwareudvikling

Ingeniører ejer de fleste af grehåndtagene i ALE-ligningen: adgangskontrol-design, afhængighedsog patch-hygiejne, logning- og detektions-dækning, og incident-respons-redskaber flytter alle ARO-termen direkte, hvilket er hvorfor CAF-vurdering læser som en teknisk arkitektur-gennemgang lige så meget som et politik-revisions. Dette er [teknisk gæld som offentlig-værdi-erosion](../teknisk-gæld-som-offentlig-værdi-erosion/) i sin mest akutte form — upatchede, umonitorerede, dårligt-adgangs-kontrollerede systemer er gæld, hvis rentebetaling er tail-risk, ikke en stabil træk — og det bør forenes mod [samlet ejerskabskostpris i statslig IT](../samlet-ejerskabskostpris-i-statslig-it/), så sikkerhedsudgift ikke behandles som separat fra systemets rigtige driftskostpris. Det er også et direkte input til [value-for-money](../værdi-for-pengene/)-vurderinger under Green Book: risiko-justeret kostpris er del af »kostpris«-siden af enhver mulighedsvurdering, ikke en eftertanke boltet på til sidst.

## Faldgruber

- **At behandle CAF-selvvurdering som sikkerhed selv.** En fuldført vurdering beskriver en sikkerhedsposition; den skaber ikke en — værdien er i de opnåede resultater, ikke dokumentet.
- **At bruge globale gennemsnit-brud-kostpriser som et lokalt estimat uden justering.** IBMs figurer er gennemsnit over store, varierede samples; en lille lokal myndigheds realistiske enkelttabforventning er sjældent samme som et national-regerings-departements.
- **At ignorere tail-risk-psykologi i investerings-beslutninger.** En lav årlig sandsynlighed gør sikkerhedsudgift let at udskyde uendeligt, lige op til det år, den ikke er — sensitivitets-testning af ALE-beregningen mod et interval af AROer, som i det gennemregnede eksempel, modvirker dette.
- **Kun at tælle den IBM-stil-brud-kostpris, ikke tillids-kostprisen.** Et brud, der undertrykker borgervillighed til at bruge digitale kanaler, eroderer [kanalskift-besparelser](../kanalskift-besparelser/)-casen for år efterfølgende, en kostpris sjældent inkluderet i brud-kostpris-estimater.

## Kilder

- National Cyber Security Centre, Cyber Assessment Framework. <https://www.ncsc.gov.uk/collection/caf>
- IBM, Cost of a Data Breach Report. <https://www.ibm.com/reports/data-breach>
- GOV.UK Service Manual, service standard, point 9: create a secure service which protects users' privacy. <https://www.gov.uk/service-manual/service-standard/point-9-create-a-secure-service>
