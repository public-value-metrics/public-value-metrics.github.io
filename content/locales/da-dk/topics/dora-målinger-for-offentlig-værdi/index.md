# DORA-målinger for offentlig værdi

DORA (DevOps Research and Assessment)-målingerne — deployment-frekvens, ledetid for ændringer, ændrings-fejlrate, og tid-til-genopretning, plus pålidelighed som en femte — er software-industriens mest validerede leverings-præstations-benchmarks. Oversat til statslige ansvarligheds-termer er hver en direkte proxy for, hvor hurtigt, og hvor sikkert, offentlig værdi når en borger.

## Hvorfor det betyder noget

DORAs decennium af forskning, offentliggjort årligt som *Accelerate State of DevOps Report* (Forsgren, Humble, og Kims metodologi, nu kørt af Google Cloud), klyngesamler teams ind i elite, høj, mellem, og lav-præstanter. Elite-teams deployer på forespørgsel, tager under en dag fra commit til produktion, fejler groft 5 % af ændringer, og genopretter i under en time; lav-præstanter deployer månedligt eller mindre, tager måneder, fejler omkring 40 % af ændringer, og genopretter i uger. I regeringen er disse ikke ingeniør-vanitets-målinger: Government Digital Services Service Standard kræver, teams »itererer og forbedrer frekvent« og kan respondere hurtigt til brugerbehov, og departementer, der ikke kan deploye sikkert og ofte, er strukturelt ui stand til at møde den standard, uanset hvad deres brugerforskning siger. Cabinet Offices eget digital-effektivitets-arbejde fandt, at at skubbe en borger fra en fejlet eller langsom digital transaktion ind i en telefon- eller papir-kanal er dyrt — GDS's 2012 Digital Efficiency Report estimerede nogle digitale transaktioner kostpris-satte så lidt som 20p mod telefon- eller ansigt-til-ansigt-kontakter kostpris-sat op til £8,62 — så en ændrings-fejl i en borgervendt tjeneste kostpris-sætter ikke blot ingeniørtid, den skubber rigtige pund ind på kontaktcenter-budgettet (se [kanalskift-besparelser](../kanalskift-besparelser/)).

## Beregningen

```
Deployment-frekvens  = produktions-deploys / tid
Ledetid for ændringer = t(deploy) − t(commit), median
Ændrings-fejlrate    = fejlede ændringer / samlede ændringer
                       × 100
Tid-til-genopretning (MTTR) = t(genoprettet) − t(fejl), median
Pålidelighed          = SLO-opnåelse (tilgængelighed, latency,
                        korrekthed)
```

Offentlig-værdi-oversættelser:

```
Ledetid        → uger i pipeline × CoD, se kostpris-af-
                 forsinkelse-i-offentlige-programmer
Fejlrate       → borgervendt-incident-rate: CFR × kostpris
                 pr. redirecteret kontaktcenter-opkald (eller
                 pr. fejlet statutorisk transaktion)
Genopretningstid → tjeneste-udfald-skade: MTTR × (krav/
                 ansøgninger blokeret pr. time) × nedstrøms-
                 kostpris eller velvære-tab pr. enhed
Pålidelighed     → fordel-rabat: en tjeneste ved 99%
                 tilgængelighed leverer ≈ 0,99 af sin
                 modellerede fordel — leverings-analogen til
                 optagelse eller compliance-underskud
```

## Gennemregnet eksempel

En lokal myndigheds ydelses-kravs-portal-team, før og efter en leverings-ingeniør-investering:

```
                    Før         Efter
Deploys             månedlig    ugentlig
Ledetid             8 uger      5 dage
CFR                 30%         10%
MTTR                3 dage      4 timer
```

Teamet leverer omkring 25 forbedringer/år, gennemsnitlig værdi £8.000/uge ([kostpris af forsinkelse](../kostpris-af-forsinkelse-i-offentlige-programmer/)). At skære ledetid med groft 7,3 uger trækker hver forbedrings fordelstrøm fremad: 25 × 7,3 × 8.000 ≈ **£1.460.000/år** af værdi leveret tidligere. På fejlrate: 25 × (0,30 − 0,10) = 5 færre fejlede ændringer/år; hver fejlet ændring på en offentlig portal redirecterer typisk et estimeret 2.000 borgere til telefon-kanalen ved £8,62 versus 20p, en netto kostpris af groft £8,42 × 2.000 ≈ £16.840 pr. incident, så at undgå 5 incidenter sparer ≈ **£84.200/år**. Leverings-ingeniør-investeringen værdisættes i samme valuta som enhver anden offentlig-værdi-sag.

## Gennemregnet eksempel fortsat: pålidelighed

Hvis portalen kører ved 97 % tilgængelighed snarere end en mål 99,5 %, og hvert procentpoint af nedetid modelleres som 2 % af krav tabt til forladelse, leverer tjenesten groft 0,975 af sin modellerede £2M/år-fordel — en £50.000/år-fordel-rabat, et rent-uptime-dashboard aldrig eksponerer.

## Forbindelse til softwareudvikling

DORA-målinger er en offentlig tjenestes operationelle målinger i andre klæder: ledetid kortlægger til [tjenestestandarder og transaktionsmålinger](../tjenestestandarder-og-transaktionsmålinger/); ændrings-fejlrate kortlægger til genarbejde- og klage-rater; MTTR kortlægger til, hvor længe en statutorisk tjeneste er utilgængelig for krævere. Forbedringstekniker overføres i begge retninger, fordi begge er kø-systemer under ansvarligheds-begrænsninger — se [flowmålinger i statslig levering](../flowmålinger-i-statslig-levering/) for den underliggende kø-aritmetik. Bemærk også DORAs 2025-fund, at AI-adoption korrelerer med højere gennemstrømning men *værre* stabilitet — en intervention med både virkning og sideeffekter, hvilket er netop den netto-fordel-analyse, dette kapitels [AI-produktivitet](../ai-produktivitet-i-den-offentlige-sektor/)-emne arbejder igennem.

## Faldgruber

- **Målings-manipulation.** At inflatere deployment-tællinger med no-op-udgivelser, eller udelukke hotfixes fra ændrings-fejl-tællingen. Definer begivenheder lige så præcist som en statutorisk tjenestestandard definerer en »succesfuld transaktion.«
- **Tvær-departement-liga-tabeller.** DORA-klynger sammenligner leverings-praksisser, ikke tjenester med forskellige risiko-profiler; et skatte-betalings-system vurderet »høj« kan være den rigtige position, hvor »elite« ville være hensynsløs givet assurance-krav.
- **At optimere en måling alene.** Hastighed uden ændrings-fejlrate er den klassiske gennemstrømning-stabilitet-afvejning — rapporter alle fire sammen, ikke som et enkelt score.

## Kilder

- DORA research and the annual *Accelerate State of DevOps Report*. <https://dora.dev/>
- Forsgren N, Humble J, Kim G, *Accelerate: The Science of Lean Software and DevOps*, IT Revolution Press, 2018.
- Cabinet Office, Digital Efficiency Report, 2012.
- DORA, 2025 State of AI-assisted Software Development report. <https://dora.dev/dora-report-2025/>
