# Omkostning pr. transaktion

Omkostning pr. transaktion er det vigtigste enhedsøkonomiske mål for en offentlig digital tjeneste: den samlede omkostning ved at levere en kanal divideret med antallet af transaktioner, der gennemføres i den. Det var flagskibstallet på den gamle GOV.UK Performance Platform, og det er det tal, der finansierede et årti med investeringer i "digitalt som udgangspunkt" – hvilket netop er grunden til, at det også er det mål, der lettest manipuleres.

## Hvorfor det er vigtigt

Cabinet Offices Digital Efficiency Report fra 2012 formulerede sammenligningen af kanalomkostninger på en måde, der blev hængende: digitale transaktioner viste sig at koste omkring 20 gange mindre end telefoniske og omkring 50 gange mindre end personligt fremmøde, med illustrative kommunale tal på cirka £0,15 pr. webtransaktion mod £2,83 pr. telefon og £8,62 ved fremmøde. Den ene sammenligning blev begrundelsen for at redesigne de 25 eksemplariske tjenester, der blev udpeget i Government Digital Strategy, og for alle de ministerielle business cases, der siden har henvist til besparelser ved kanalskift. Tallet er reelt nyttigt som et signal om størrelsesorden, men forholdet afhænger helt af, hvad der tælles med på hver side: en retfærdig omkostning for telefonkanalen omfatter callcentrets personale, telefonikontrakt, uddannelse og lokaler; en retfærdig digital omkostning omfatter hosting, løbende lønninger til produktteamet, supporttid til mislykkede forløb og den assisterede digitale kanal, som punkt 5 i [standarden for digitale tjenester](../standarden-for-digitale-tjenester/) kræver. Fjern nok af det fra den digitale side, og enhver tjeneste ser billig ud.

## Matematikken

```
Omkostning pr. transaktion = samlet fordelt kanalomkostning / gennemførte transaktioner

Den samlede fordelte kanalomkostning bør omfatte:
  + hosting og infrastruktur
  + omkostning til produkt-/udviklings-/supportteam (afskrevet)
  + omkostning til indhold og tjenestedesign (afskrevet)
  + omkostning til assisteret digital støtte og tilgængelighed
  + omkostning ved fejlefterspørgsel (brugere, der fejler digitalt og falder tilbage til telefon)
  − engangsudgiften til udvikling afskrives over tjenestens forventede levetid
    og udgiftsføres ikke fuldt ud i år ét

Det udbredte regnskabskneb:
  "Marginal omkostning pr. transaktion" (kun hosting, når tjenesten er bygget) angives,
  som om den var "gennemsnitlig omkostning pr. transaktion" (samlet omkostning inklusive
  det team, der bliver ved med at udvikle og drive den). De to kan afvige med en
  faktor 10 eller mere for en tjeneste med et stort, aktivt leveranceteam.
```

## Regneeksempel

**Tjeneste til fornyelse af bilafgift**: 4 millioner transaktioner om året.

```
Kun marginalt tal (kneben):
  Kun hosting + betalingshåndtering = £180.000/år
  Omkostning pr. transaktion = 180.000 / 4.000.000 = £0,045
  → overskriftstal angivet i en business case

Fuldt belastet tal (det ærlige):
  Hosting + betaling                       £180.000
  Produkt-/udviklingsteam (8 årsværk)      £720.000
  Support (mislykkede/forespurgte transaktioner) £310.000
  Assisteret digital telefonlinje          £140.000
  I alt                                    £1.350.000
  Omkostning pr. transaktion = 1.350.000 / 4.000.000 = £0,3375

Det fuldt belastede tal er stadig omkring 8 gange billigere end
sammenligningstallet for telefonkanalen på £2,83 fra Digital Efficiency
Report – en reel og forsvarlig besparelse – men 7,5 gange højere end det
rent marginale tal, der angives i genvejsudgaven. Begge tal er "sande";
kun det ene kan sammenlignes med den omkostning for telefonkanalen, det
holdes op imod.
```

## Sammenhængen med softwareudvikling

Omkostning pr. transaktion er stedet, hvor arkitekturbeslutninger bliver til et økonomital: en tjeneste, der skalerer automatisk og kræver lidt manuel indgriben, presser tallet ned over tid; en tjeneste, der genererer mange supporthenvendelser på grund af forvirrende fejltilstande, presser det op uanset hostingens effektivitet. Det er det naturlige følgemål til punkt 10 i [standarden for digitale tjenester](../standarden-for-digitale-tjenester/) ("definér, hvordan succes ser ud, og offentliggør præstationsdata") og til [servicestandarder og transaktionsmålinger](../servicestandarder-og-transaktionsmålinger/), som beskriver det fulde sæt nøgletal, dette tal indgår i. Det indgår også direkte i beregninger af [besparelser ved kanalskift](../besparelser-ved-kanalskift/) og bør afstemmes med [samlede ejeromkostninger for offentlig it](../samlede-ejeromkostninger-for-offentlig-it/), så fællesomkostninger til platforme og fælles tjenester ikke i stilhed udelades.

## Faldgruber

- **Marginal omkostning forklædt som gennemsnitlig omkostning**: at angive omkostningen til hosting alene, når en tjeneste er bygget, og udelade det løbende team, der vedligeholder, videreudvikler og supporterer den – se regneeksemplet ovenfor.
- **At udelade omkostningen til assisteret digital støtte**: en kanal lever ikke op til "digitalt som udgangspunkt", og dens reelle omkostning er ikke opgjort, hvis den telefon- eller papirbaserede reserveløsning, som [digital inklusion](../digital-inklusion/) kræver, opgøres separat eller ignoreres.
- **At overse fejlefterspørgsel**: transaktioner, der begynder digitalt og mislykkes og alligevel fører til et opkald eller en papirformular, er en omkostning for den digitale kanal, ikke for den kanal, der griber fejlen.
- **At sammenligne transaktioner af forskellig kompleksitet på tværs af kanaler**: telefonopkald håndterer uforholdsmæssigt mange af de svære sager (flere forsørgede, rettelse af fejl, sårbare ansøgere); at sammenligne en gennemsnitlig telefonomkostning med en gennemsnitlig digital omkostning overdriver forholdet, medmindre sammensætningen af transaktioner er ens.

## Kilder

- Cabinet Office, Digital Efficiency Report (2012). <https://www.gov.uk/government/publications/digital-efficiency-report/digital-efficiency-report>
- GOV.UK Service Manual, service standard, point 10: define what success looks like. <https://www.gov.uk/service-manual/service-standard/point-10-define-success-publish-performance-data>
- Cabinet Office, Government Digital Strategy (2012). <https://www.gov.uk/government/publications/government-digital-strategy>
