# Loven om social værdi (Social Value Act)

Public Services (Social Value) Act 2012 er en britisk lovpligt, der kræver, at offentlige myndigheder i
England og Wales, før de indleder en udbudsproces for kontrakter om offentlige tjenester, overvejer, hvordan
det, der købes ind, kan forbedre den økonomiske, sociale og miljømæssige trivsel i det pågældende område, og
overvejer at høre om det. Loven trådte i kraft i januar 2013 som en forholdsvis let pligt til at "tage
hensyn til" og blev væsentligt skærpet af Procurement Policy Note (PPN) 06/20 i januar 2021, som kræver, at
statslige kontrakter udtrykkeligt evaluerer – ikke blot overvejer – social værdi med en minimumsvægt i
tildelingskriterierne.

## Hvorfor det er vigtigt

Før PPN 06/20 kunne pligten til at "overveje" social værdi opfyldes ved, at en bestiller noterede, at man
havde tænkt over det, uden krav om, at det påvirkede tildelingsbeslutningen – en pligt, der var let at
opfylde på papiret og ignorere i praksis. PPN 06/20 lukkede det hul for statslige indkøb: den kræver, at
social værdi scores som en del af evalueringen af tilbud, organiseret omkring fem nationale prioriterede
temaer – genopretning efter covid-19, bekæmpelse af økonomisk ulighed, bekæmpelse af klimaforandringer, lige
muligheder og trivsel – og måles ofte med rammen National TOMs (Themes, Outcomes, Measures), som
vedligeholdes af Social Value Portal. For en softwareudvikler, der bygger værktøjer til indkøb,
kontraktstyring eller tilbudsstøtte til den offentlige sektor, er det det juridiske grundlag, kunden er
forpligtet til at bygge efter, ikke en valgfri ekstra.

## Matematikken

Social værdi er et emne formet som en ramme; dens "matematik" er den pointstruktur, de fleste myndigheder
bruger:

```
Samlet tilbudsscore = Vægt for pris/omkostning + Vægt for kvalitet + Vægt for social værdi

PPN 06/20 (staten): vægten for social værdi ≥ 10 % af den samlede score

Temaer for social værdi (PPN 06/20):
 1. Genopretning efter covid-19
 2. Bekæmpelse af økonomisk ulighed
 3. Bekæmpelse af klimaforandringer
 4. Lige muligheder
 5. Trivsel
```

Tilbudsgivere værdisætter typisk deres tilsagn over for disse temaer ved hjælp af
[databaser over enhedsomkostninger](../databaser-over-enhedsomkostninger/), og den samme værdisætningslogik som i
[socialt afkast af investeringer](../socialt-afkast-af-investeringer/) gælder: et tilsagn bør være
dokumenteret, kunne tilskrives kontrakten og ikke tælles dobbelt mod anden finansiering.

## Regneeksempel

**Kommunal it-kontrakt**: en kontrakt på £2 mio. over 3 år scores med 60 % kvalitet, 30 % pris og 10 % social
værdi. Tilbudsgiver A giver tilsagn om 2 lærepladser, £150.000 i lokale underleverandørkøb og 200 timers
gratis undervisning i digitale færdigheder til en lokal skole, værdisat med stedfortrædere fra en database
over enhedsomkostninger til i alt £90.000 i yderligere social værdi. Tilbudsgiver B giver tilsagn om en
mindre pakke værdisat til £40.000. Hvis myndigheden scorer social værdi forholdsmæssigt i forhold til det
stærkeste tilbud, får tilbudsgiver A alle 10 point; tilbudsgiver B får 10 × (£40.000 ÷ £90.000) = 4,4 point –
en forskel på 5,6 point, der kan afgøre kontrakten, selv hvor kvalitet og pris ligger tæt.

**Tilbudsgiver fra den frivillige sektor**: en lille VCSE (frivillig, lokal og socialøkonomisk virksomhed),
der byder på en kontrakt om vedligeholdelse af grønne arealer mod en kommerciel konkurrent, kan ikke
konkurrere på enhedspris alene, men bruger stedfortrædere fra Global Value Exchange til at værdisætte sine
eksisterende tilsagn om lokal beskæftigelse og frivilligt arbejde og fremlægger dermed en dokumenteret sag
for social værdi, der er værd at score ved siden af pris og kvalitet.

## Sammenhængen med softwareudvikling

At vinde et udbud med værdisatte tilsagn om social værdi skaber en forpligtelse til at dokumentere
leverancen af dem gennem kontraktstyring – værktøjer, der logger påbegyndte lærepladser, lokale køb og
undervisningstimer mod de konkrete tilsagn, der blev scoret i udbuddet, og som indgår i
kontraktopfølgningsmøder i stedet for at blive glemt, når kontrakten er underskrevet. Optagelser på G-Cloud
og Digital Marketplace kræver i stigende grad erklæringer om social værdi allerede ved optagelsen. Se
[socialt afkast af investeringer](../socialt-afkast-af-investeringer/) for værdisætningsmetoden bag tilsagnene,
[databaser over enhedsomkostninger](../databaser-over-enhedsomkostninger/) for de stedfortrædere, tilbudsgivere trækker på,
og [resultater versus output](../resultater-versus-output/) for at sikre, at leverede tilsagn er resultater og ikke
blot optællinger af aktivitet.

## Faldgruber

- **Social hvidvaskning af tilbud.** Vage tilsagn ("vi støtter lokalsamfundet"), der ikke kan måles eller
  holdes op under kontraktstyringen, scorer godt, men leverer intet, der kan verificeres.
- **At behandle social værdi som en tiebreaker.** PPN 06/20 kræver, at social værdi evalueres udtrykkeligt
  inden for tildelingskriterierne og ikke bruges uformelt til at skille ellers lige gode tilbud ad.
- **Ingen opfølgning i kontraktstyringen.** Tilsagn, der scores i udbuddet, følges ofte aldrig op under
  leverancen – se [gevinstrealisering](../gevinstrealisering/).
- **Inkonsekvente målerammer på tværs af kontrakter.** At bruge forskellige kilder til stedfortrædere for
  lignende tilsagn i forskellige kontrakter gør sammenligning på porteføljeniveau meningsløs, og derfor
  findes fælles rammer som National TOMs og delte databaser over enhedsomkostninger.

## Kilder

- Public Services (Social Value) Act 2012. <https://www.legislation.gov.uk/ukpga/2012/3/contents>
- Cabinet Office, Procurement Policy Note 06/20, "Taking Account of Social Value in the Award of
  Central Government Contracts." <https://www.gov.uk/government/publications/procurement-policy-note-0620-taking-account-of-social-value-in-the-award-of-central-government-contracts>
- Social Value Portal, National TOMs Framework. <https://socialvalueportal.com/national-toms/>
