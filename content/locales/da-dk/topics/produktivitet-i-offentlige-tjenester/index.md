# Produktivitet i offentlige tjenester

Produktivitet i offentlige tjenester måler, hvor effektivt offentlige udgifter omsætter input (personale,
kapital, varer og tjenester) til kvalitetsjusterede output for tjenester – sundhed, uddannelse, politi,
socialforsorg – der ikke har nogen markedspris og derfor ingen indtægt at dividere omkostningerne med. Det
britiske Office for National Statistics har offentliggjort denne serie siden midten af 2000'erne, og den er
fortsat det metodisk mest udviklede nationale forsøg på at besvare spørgsmålet "bliver staten bedre eller
dårligere til at omsætte penge til offentlige tjenester?".

## Hvorfor det er vigtigt

På et marked er produktivitet (outputværdi) / (inputomkostning), og outputværdien kan observeres, fordi
nogen betaler for den. En ny hofte, en skoleplads og en politipatrulje har ingen salgspris, så naivt kan
man kun måle *input* (det, der blev brugt) – hvilket frister kommentatorer til at behandle stigende
offentlige udgifter som automatisk dårligt, fordi mere input med uændret overskriftsaktivitet ligner faldende
produktivitet. ONS' metode, der er beskrevet i publikationerne "Sources and Methods" for produktivitet i
offentlige tjenester, løser dette ved at konstruere et *outputindeks* ud fra aktivitetsmængder (udførte
operationer, underviste elever, efterforskede forbrydelser) og derefter *kvalitetsjustere* outputindekset –
for sundhed ved at indregne overlevelsesrater og ventetider; for uddannelse ved at indregne faglige
resultater; for politiet ved at indregne resultater som opklaring af sager – så en tjeneste, der udfører det
samme antal operationer, men opnår bedre overlevelse, registreres som mere produktiv og ikke blot som dyrere.
Det overskriftsresultat, der går igen i ONS' udgivelser, er nedslående for sektoren: den britiske
produktivitet i offentlige tjenester faldt kraftigt under covid-19-pandemien og var ifølge ONS' egne
udgivelser fra midten af 2020'erne stadig ikke vendt tilbage til niveauet fra 2019 i flere delsektorer,
herunder sundhed, selv om udgifterne steg – en kløft, der gør "flere penge" og "mere produktivitet" til to
helt separate spørgsmål.

## Matematikken

```
Outputindeks (mængde)  = Σ (aktivitet_i × relativ enhedsomkostningsvægt_i), vægtet efter basisår
                          på tværs af alle tjenestens aktiviteter (fx hofteoperationer,
                          grå stær-operationer, konsultationer hos egen læge), svarende til et
                          mængdeindeks efter Laspeyres/Paasche

Kvalitetsjustering     = outputindeks × kvalitetsjusteringsfaktor
                          (fx en ændring i overlevelsesrater, ventetider, faglige resultater
                          eller tilbagefald indregnet som en multiplikator på den rå mængde)

Inputindeks            = Σ (arbejdstimer × lønomkostningsvægt) + (omkostninger til varer/tjenester,
                          deflateret) + (kapitalforbrug)

Vækst i totalfaktorproduktivitet = % ændring i kvalitetsjusteret outputindeks
                                    − % ændring i inputindeks
```

## Regneeksempel

**Illustrativ beregning af produktivitet i NHS' akutsektor** (strukturen følger ONS' metode):

```
År 1: outputindeks (mængde) = 100,0 (basisår), inputindeks = 100,0
      → produktivitetsindeks = 100,0

År 2: aktivitetsmængden stiger 3,0 % (flere operationer, flere aftaler),
      men den gennemsnitlige ventetid bliver længere, hvilket giver en
      kvalitetsjustering på −1,0 %
      Kvalitetsjusteret outputindeks = 100 × 1,030 × 0,990 = 101,97

      Input stiger: antal ansatte +4,0 %, andre omkostninger (deflateret) +1,5 %,
      vægtet inputindeks = 100 × 1,032 = 103,2

Produktivitetsvækst = (101,97 / 100 − 1) − (103,2 / 100 − 1)
                    = 1,97 % − 3,2 % = −1,23 procentpoint

Tolkning: aktiviteten steg, men input steg hurtigere, og kvaliteten faldt
en smule, så produktiviteten – output pr. enhed input – faldt, selv om
"der blev leveret mere behandling".
```

Det er præcis det mønster, ONS' udgivelser gentagne gange har rapporteret for dele af NHS efter pandemien:
stigende udgifter og stigende rå aktivitet side om side med faldende målt produktivitet, når både
kvalitetsjustering og vækst i input er medregnet.

## Sammenhængen med softwareudvikling

Produktivitet i offentlige tjenester er befolkningsniveauets pendant til debatterne om
udviklerproduktivitet (leverede story points mod [DORA-målinger](../dora-målinger-for-offentlig-værdi/) mod
[flowmålinger](../flowmålinger-i-offentlig-levering/)): rå gennemløb uden kvalitetsjustering er præcis
lige så vildledende på et hospital som "leverede kodelinjer" er i et softwareteam. Teams, der bygger
pipelines for præstationsdata til ministerier, bør behandle kvalitetsjusteringen som et førsteklasses,
versioneret transformationstrin, ikke en fodnote – fordi ONS' egen troværdighed hviler på, at den justering
er gennemsigtig, reproducerbar og revideres, når bedre kvalitetsdata kommer (ONS reviderer tidligere års
produktivitetsskøn, når de underliggende kvalitetsdata – fx overlevelsesrater – bliver endelige, så ethvert
system længere nede i kæden, der bruger disse statistikker, skal kunne håndtere tilbagedaterede
revisioner og ikke blot tilføje nye perioder). Det hænger også direkte sammen med
[samlede ejeromkostninger](../samlede-ejeromkostninger-for-offentlig-it/) og
[AI-produktivitet i den offentlige sektor](../ai-produktivitet-i-den-offentlige-sektor/): et system, der øger
den rå aktivitetsmængde uden at forbedre eller fastholde kvaliteten, er efter ONS' egen definition ikke en
produktivitetsforbedring.

## Faldgruber

- **At behandle vækst i input som vækst i produktivitet**: flere udgifter, der finansierer flere ansatte,
  giver mere *aktivitet*, ikke mere *produktivitet*, medmindre output pr. enhed input også stiger – de to
  blandes rutinemæssigt sammen i den politiske debat.
- **At se helt bort fra kvalitetsjustering**: et outputindeks bygget alene på rå aktivitetsoptællinger vil
  vise "produktivitetsgevinster" ved at gøre mere af noget med lavere værdi eller kvalitet; ONS'
  kvalitetsjustering findes netop for at fange det.
- **At sammenligne produktivitetsindeks på tværs af delsektorer uden samme metodeårgang**: produktiviteten
  i sundhed, uddannelse og politi bygges hver især af forskellige kilder til aktivitets- og kvalitetsdata med
  forskellige revisionscyklusser – en naiv sammenligning på tværs af sektorer sammenligner uforenelige
  instrumenter.
- **At læse ét års fald i produktivitet som en permanent tendens**: tallene for produktivitet under og efter
  pandemien har vist betydelige udsving fra år til år, efterhånden som kvalitetsdataene (fx ventelister,
  genopretning af planlagt behandling) selv flyttede sig; ONS advarer konsekvent mod at overfortolke
  bevægelser i et enkelt år.

## Kilder

- Office for National Statistics, "Public Service Productivity" series.
  <https://www.ons.gov.uk/economy/economicoutputandproductivity/publicservicesproductivity>
- Office for National Statistics, "Public Service Productivity: Total, UK – Sources and Methods."
  <https://www.ons.gov.uk/economy/economicoutputandproductivity/publicservicesproductivity>
