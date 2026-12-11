# Velgørenhedsorganisations overheadrate

Velgørenhedsorganisations overheadrate er administrativ og fundraising-udgift udtrykt som en procentdel af samlet udgift. Det er det enkelte mest efterspurgte tal i velgørende givning — brugt af givere, vagthunde, og endda nogle finansiere som en proxy for effektivitet — og det er også en af de mest grundigt afkrediterede effektivitetsmålinger i sektoren, med organisationerne, der populariserede den, offentligt afvisende den i 2013.

## Hvorfor det betyder noget

Den 17. juni 2013 offentliggjorde GuideStar, BBB Wise Giving Alliance, og Charity Navigator — de tre største amerikanske nonprofit-vurderings- og informationsorganer, hvis egne historiske vurderinger havde hjulpet med at befæste overheadrate som en genvej for velgørenhedskvalitet — et fælles åbent brev til amerikanske givere, »The Overhead Myth,« der eksplicit angav, overheadrate er en dårlig måling for en velgørenhedsorganisations præstation, og opfordrede givere til i stedet at kigge på transparens, styring, og resultater. Dette var en direkte vending af netop de institutioner, der havde bygget giverkultur omkring raten for et decennium.

Det underliggende problem er strukturelt, ikke kun om optik: en lav overheadrate kan opnås ved at underinvestere i netop de ting, der gør en velgørenhedsorganisation effektiv — et dekamt sagsstyringssystem, trænet personale, overvågning og evaluering — fordi disse ofte bogføres som »admin« snarere end »program«-kostpris. En velgørenhedsorganisation, der sulter sin backoffice for at rapportere 5 % overhead, kan være mindre i stand til at levere resultater end en, der bruger 20 % på en ordentligt ressourceret operation. I England og Wales styrer Charity Commissions vejledning til bestyrelsesmedlemmer væk fra en enkelt overheadprocentdel som en effektivitetstest, og spørger i stedet bestyrelsesmedlemmer om at rapportere, hvad velgørenhedsorganisationen opnåede mod sine mål — se SORP-rapporteringskravene diskuteret i [kostpris pr. modtager](../kostpris-pr-modtager/).

## Beregningen

```
Overheadrate = (administrativ kostpris + fundraising-kostpris)
              / samlet udgift

Almindelige varianter:
  Programrate               = program (direkte velgørende)
                             udgift / samlet udgift
                             = 1 − overheadrate
  Fundraising-effektivitet   = fundraising-kostpris / rejste
                             midler
```

Ingen af disse formler indeholder nogen information om opnåede resultater. En velgørenhedsorganisation kan minimere hver af dem og stadig svigte hver modtager; se [kostpris pr. resultat](../kostpris-pr-resultat/) for målingen, der faktisk engagerer sig med, om pengene virkede.

## Gennemregnet eksempel

To velgørenhedsorganisationer, samme samlet udgift:

- **Velgørenhedsorganisation A**: £1.000.000 samlet udgift, £80.000 admin + fundraising → overheadrate 8 %. Den har ingen overvågnings- og evaluerings-funktion, en overarbejdet finansmedarbejder, og intet sagsstyringssystem; personaleomsætning er høj og resultatdata indsamles ikke.
- **Velgørenhedsorganisation B**: £1.000.000 samlet udgift, £220.000 admin + fundraising → overheadrate 22 %. Den finansierer et lille evalueringsteam, et sagsstyringssystem, der fanger resultatopfølgning, og ordentlig beskyttelsestræning.

En giver, der screenerer rent på overheadrate, vælger A og afviser B — det modsatte af, hvad [kostpris pr. resultat](../kostpris-pr-resultat/)-evidens sandsynligvis ville vise, fordi B er den enkelte af de to, positioneret til at demonstrere, eller forbedre, sine faktiske resultater.

## Forbindelse til softwareudvikling

Finansog tilskuds-rapporterings-software for sektoren hardkoder ofte overhead-/program-opdelingen som et kategorisk felt på hver kostprislinje, fordi det er, hvad regulatorer og nogle finansiere stadig kræver i statutoriske indberetninger. Ingeniører, der bygger disse systemer, bør behandle det krav som en compliance-forpligtelse, ikke et designsignal om, at overheadrate er målingen, værd at fremhæve prominently på et dashboard; kobl den, hvorend den vises, med en resultat-baseret måling, så en seer ikke kan læse overheadrate isoleret. Se [giver-afkast-på-investering](../giver-afkast-på-investering/) for målingen, der bør sidde næste til den, og [value for money](../værdi-for-pengene/) for det offentlige-sektor-ækvivalente argument mod enkelt-rate-effektivitets-proxyer.

## Faldgruber

- **At bruge overheadrate som en screenings-afskæring.** At afvise enhver velgørenhedsorganisation over en arbitrær tærskel (f.eks. »ikke mere end 15 % overhead«) straffer systematisk ordentligt ressourcerede, velevaluerede organisationer og belønner underinvestering.
- **Fejlkategorisering af direkte-leverings-kostpris som overhead**, eller omvendt — regnskabskonventioner for, hvad tæller som »program« versus »admin,« varierer nok mellem velgørenhedsorganisationer, at rater ofte ikke engang er sammenlignelige ved overfladisk betragtning.
- **At antage lav overhead antyder høj impact.** De to er, i bedste fald, ukorrelerede; se kernepåstanden i 2013-Overhead-Myth-brevet.
- **At ignorere, at nogle legitime strategier kræver højere kortsigtet overhead.** En kapacitetsopbygnings- eller organisatorisk-udviklings-fase hæver med vilje adminudgift for at forbedre senere levering.

## Kilder

- GuideStar, BBB Wise Giving Alliance, and Charity Navigator, »The Overhead Myth« open letter, 17 June 2013. <https://learn.guidestar.org/news/news-releases/2013/2013-06-17-overhead-myth>
- Charity Navigator, »Overhead Myth« campaign resources. <https://www.charitynavigator.org/>
- Charity Commission for England and Wales, guidance on charity reporting (SORP). <https://www.gov.uk/government/organizations/charity-commission>
