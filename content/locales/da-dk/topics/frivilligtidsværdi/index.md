# Frivilligtidsværdi

Frivilligtidsværdi er den monetære estimering tildelt ubetalt arbejde, oftest brugt til at angive en velgørenhedsorganisations sande økonomiske fodaftryk — dens regnskaber plus arbejdet, den ikke behøvede at betale for — eller til at gøre casen, at en given intervention er mere kostpris-effektiv end dens kontant-budget alene antyder. To nationale metodologier dominerer: USA's Independent Sector-estimering og Storbritanniens Office for National Statistics/NCVO-tilgang, og de prissætter samme time arbejde ganske forskelligt.

## Hvorfor det betyder noget

Hvert år offentliggør Independent Sector, i samarbejde med University of Marylands Do Good Institute, en national timeværdi af frivilligtid, bygget fra Bureau of Labor Statistics løn-data — specifikt gennemsnitlig timeindtjening for produktion- og ikke-tilsyns-arbejdere på private ikke-landbrugs-lønningslister, plus en frynse-ydelse-justering — og opdelt efter amerikansk stat. Dens seneste udgivelse satte værdien til **$36,14 pr. time for 2025**, op 3,9 % på det foregående år, med stat-niveau-værdier spændende fra over $50 i Washington, DC, til under $20 i Puerto Rico. I Storbritannien har Office for National Statistics separat estimeret genanskaffelseskostprisen af formel frivillighed til **£14,43 pr. time** (2017-estimat), og NCVOs UK Civil Society Almanac 2024 bruger frivillighed-deltagelsesdata — omkring 14,2 millioner mennesker formelt frivilligende i 2021-22 — for at estimere sektorens samlede frivilligheds-bidrag til groft **£18 milliarder**, omkring 0,8 % af britisk BNP.

Grunden til, dette betyder noget ud over regnskabskosmetik: et program, der stærkt afhænger af frivilligt arbejde, kan se dramatisk billigere ud på en ren kontant-[kostpris-pr.-resultat](../kostpris-pr-resultat/)-basis end en, der afhænger af betalt personale, selv hvor den sande ressourcekostpris — hvad det ville kostpris at genanskaffe det arbejde — er lignende eller højere. Finansiere og evaluatorer, der ignorerer frivilligtidsværdi, undertæller systematisk den sande kostpris af frivillig-tunge leveringsmodeller, hvilket fordrejer effektivitetssammenligninger mod betalt-personale-modeller, der leverer samme resultat.

## Beregningen

```
Værdi af frivilligtid = frivilligtimer bidraget × timerate

Rate-valg betyder noget og ændrer svaret:
  - Genanskaffelseskostpris-tilgang: lønnen for en betalt
    arbejder, der ville gøre samme opgave (f.eks. en
    genanskaffelseskostprisrate for en kvalificeret ungdoms-
    arbejder, ikke en generisk gennemsnitsløn) — mest
    forsvarlig for opgave-specifik værdisætning
  - Alternativ-kostpris-tilgang: frivilligens egen opgivede
    løn — mest forsvarlig for at værdisætte, hvad frivilligen
    gav op
  - National-gennemsnit-tilgang: Independent Sectors eller
    ONS's enkelte blandede rate — mest forsvarlig for
    overskrift, tvær-sektor-sammenlignelighed
```

De tre tilgange kan differere med en stor multiplikator for samme time (en advokat, der frivilliger som en bestyrelses-tilsynsperson, har en meget anderledes alternativ-kostpris-rate end en national-gennemsnit-rate), så noget rapporteret tal behøver at angive, hvilken metode producerede det.

## Gennemregnet eksempel

**Britisk velgørenhedsorganisation, national-gennemsnit-tilgang**: 5.000 frivilligtimer i et år, værdisat ved £14,43/time (ONS-genanskaffelseskostpris-estimat):

```
Værdi = 5.000 × £14,43 = £72.150
```

Hvis velgørenhedsorganisationens kontant-udgift det år var £300.000, er dens sande ressourcekostpris — kontant plus frivilligt arbejde — £372.150, groft 24 % højere end kontant-tallet alene antyder. En kostpris-pr.-resultat-beregning, der kun bruger £300.000-kontant-tallet, undervurderer sand kostpris med samme margin.

**Amerikansk velgørenhedsorganisation, national-gennemsnit-tilgang**: 2.000 frivilligtimer værdisat ved $36,14/time (Independent Sector, 2025-udgivelse):

```
Værdi = 2.000 × $36,14 = $72.280
```

**Samme amerikanske velgørenhedsorganisation, alternativ-kostpris-tilgang**: hvis frivilligeerne er disproportionalt pensionerede professionelle, hvis tidligere indtjening i gennemsnit var $60/time, ville alternativ-kostpris-værdisætningen være $120.000 — to-tredjedele højere end national-gennemsnit-tallet, hvilket illustrerer, hvorfor metoden skal angives.

## Forbindelse til softwareudvikling

Systemer, der logger frivilligtimer (skift-planlægnings-redskaber, frivilligstyrings-platforme), bør fange timer på opgave- eller rolle-niveau, ikke blot en total, sådan at en genanskaffelseskostprisrate kan anvendes pr. rolle snarere end en enkelt national-gennemsnit-rate over en blandet frivillig-arbejdsstyrke (en tilsynspersons time og en vagt-time er ikke økonomisk ækvivalente). At lagre raten og metodologien brugt sammen med den beregnede værdi — ikke blot det endelige valuta-tal — lader nedstrøms-rapportering (årsregnskaber, [socialt afkast på investering](../socialt-afkast-på-investering/)-beregninger, finansier-rapporter) reproducere eller udfordre tallet senere snarere end at behandle det som en opak konstant. Se [kostpris pr. resultat](../kostpris-pr-resultat/) for, hvorfor at udelade frivilligtidsværdi systematisk undervurderer sand leveringskostpris.

## Faldgruber

- **At bruge en enkelt blanket-rate for strukturelt forskellige roller.** En national-gennemsnit-lønrate anvendt på en professionel pro-bono-time (juridisk, finansiel, klinisk) drastisk undervurderer den; match raten til den erstattede rolle, hvorend opgaven er faglært.
- **Dobbelttælling mod betalt-personale-kostpris.** Hvis frivillige substituerer for arbejde, der ellers ville være betalt, sikr, værdisætningen er additiv til kontant-udgift, ikke lagret på toppen af en allerede-inflateret personale-estimering.
- **At citere en forfalden rate uden en dato.** Independent Sectors og ONS's rater ændrer sig årligt (eller er kun periodisk genestimeret, i ONS's tilfælde); et udateret frivilligtids-tal i en rapport er tæt på meningsløst for sammenligning.
- **At behandle frivilligtidsværdi som et fundraising-aktiv.** Det er en regnskabsjustering for at forstå sand ressourcekostpris, ikke nye penge en velgørenhedsorganisation kan bruge; at sammenblande de to misleder en bestyrelse, der læser regnskaberne.

## Kilder

- Independent Sector and the Do Good Institute (University of Maryland), »Value of Volunteer Time.« <https://www.independentsector.org/value-of-volunteer-time/>
- Independent Sector, Value of Volunteer Time methodology. <https://independentsector.org/research/value-of-volunteer-time-methodology/>
- NCVO, UK Civil Society Almanac 2024. <https://www.ncvo.org.uk/news-and-insights/news-index/uk-civil-society-almanac-2024/>
- Office for National Statistics, volunteering valuation estimate, as cited in NCVO analysis. <https://www.ncvo.org.uk/>
