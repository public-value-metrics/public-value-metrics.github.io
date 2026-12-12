# DORA-målinger for offentlig værdi

DORA-målingerne (DevOps Research and Assessment) – udrulningsfrekvens, gennemløbstid for ændringer, fejlrate for ændringer og tid til genopretning af tjenesten samt pålidelighed som en femte – er softwarebranchens bedst validerede benchmarks for leveranceevne. Oversat til den offentlige sektors ansvarlighed er hver af dem en direkte indikator for, hvor hurtigt og hvor sikkert offentlig værdi når frem til en borger.

## Hvorfor det er vigtigt

DORA's årti med forskning, der udgives årligt som *Accelerate State of DevOps Report* (Forsgren, Humble og Kims metode, i dag drevet af Google Cloud), inddeler teams i elite-, høj-, mellem- og lavpræsterende. Eliteteams udruller efter behov, bruger under en dag fra commit til produktion, har fejl i omkring 5 % af ændringerne og genopretter på under en time; lavpræsterende udruller månedligt eller sjældnere, bruger måneder, har fejl i omkring 40 % af ændringerne og genopretter på uger. I den offentlige sektor er det ikke forfængelighedsmål for udviklere: Government Digital Service's Service Standard kræver, at teams "itererer og forbedrer ofte" og kan reagere hurtigt på brugernes behov, og ministerier, der ikke kan udrulle sikkert og ofte, er strukturelt ude af stand til at leve op til standarden, uanset hvad deres brugerundersøgelser siger. Cabinet Offices eget arbejde med digital effektivitet viste, at det er dyrt at skubbe en borger fra en mislykket eller langsom digital transaktion over i en telefon- eller papirkanal – GDS's Digital Efficiency Report fra 2012 anslog, at nogle digitale transaktioner kostede helt ned til 20 pence mod op til £8,62 for kontakter via telefon eller personligt fremmøde – så en fejlslagen ændring i en borgerrettet tjeneste koster ikke kun udviklertid, den skubber rigtige pund over på kontaktcentrets budget (se [besparelser ved kanalskift](../besparelser-ved-kanalskift/)).

## Matematikken

```
Udrulningsfrekvens            = udrulninger i produktion / tid
Gennemløbstid for ændringer   = t(udrulning) − t(commit), median
Fejlrate for ændringer        = fejlslagne ændringer / samlede ændringer × 100
Tid til genopretning (MTTR)   = t(genoprettet) − t(fejl), median
Pålidelighed                  = opfyldelse af SLO'er (tilgængelighed, svartid, korrekthed)
```

Oversættelser til offentlig værdi:

```
Gennemløbstid   → uger i pipelinen × CoD, se omkostningen ved forsinkelse i offentlige programmer
Fejlrate        → hændelsesrate for borgerne: fejlrate × omkostning pr. opkald, der omdirigeres
                  til kontaktcentret (eller pr. mislykket lovpligtig transaktion)
Genopretningstid → skade ved nedbrud: MTTR × (blokerede ansøgninger/sager
                  pr. time) × afledt omkostning eller trivselstab pr. enhed
Pålidelighed    → nedskrivning af gevinsten: en tjeneste med 99 % tilgængelighed leverer
                  ≈ 0,99 af sin modellerede gevinst – leverancens pendant
                  til manglende anvendelse eller efterlevelse
```

## Regneeksempel

Et kommunalt team bag en portal til ansøgning om ydelser, før og efter en investering i leverance-engineering:

```
                    Før         Efter
Udrulninger         månedligt   ugentligt
Gennemløbstid       8 uger      5 dage
Fejlrate            30 %        10 %
MTTR                3 dage      4 timer
```

Teamet leverer omkring 25 forbedringer om året med en gennemsnitlig værdi på £8.000/uge ([omkostningen ved forsinkelse](../omkostningen-ved-forsinkelse-i-offentlige-programmer/)). At skære gennemløbstiden ned med omkring 7,3 uger trækker hver forbedrings gevinststrøm frem: 25 × 7,3 × 8.000 ≈ **£1.460.000/år** i værdi, der leveres tidligere. Om fejlraten: 25 × (0,30 − 0,10) = 5 færre fejlslagne ændringer om året; hver fejlslagen ændring på en offentlig portal sender typisk anslået 2.000 borgere over i telefonkanalen til £8,62 i stedet for 20 pence, en nettoomkostning på omkring £8,42 × 2.000 ≈ £16.840 pr. hændelse, så at undgå 5 hændelser sparer ≈ **£84.200/år**. Investeringen i leverance-engineering værdisættes i samme valuta som enhver anden sag om offentlig værdi.

## Regneeksemplet fortsat: pålidelighed

Hvis portalen kører med 97 % tilgængelighed i stedet for målet på 99,5 %, og hvert procentpoint nedetid modelleres som tab af 2 % af ansøgningerne, fordi borgerne giver op, leverer tjenesten omkring 0,975 af sin modellerede gevinst på £2 mio. om året – en nedskrivning af gevinsten på £50.000 om året, som et rent oppetidsdashboard aldrig viser.

## Sammenhængen med softwareudvikling

DORA-målinger er en offentlig tjenestes driftsmål i andet tøj: gennemløbstid svarer til [servicestandarder og transaktionsmålinger](../servicestandarder-og-transaktionsmålinger/); fejlrate for ændringer svarer til omarbejde og klagerater; MTTR svarer til, hvor længe en lovpligtig tjeneste er utilgængelig for ansøgerne. Forbedringsteknikker kan overføres begge veje, fordi begge er køsystemer under krav om ansvarlighed – se [flowmålinger i offentlig levering](../flowmålinger-i-offentlig-levering/) for den underliggende kømatematik. Bemærk også DORA's resultat fra 2025 om, at brug af AI hænger sammen med højere gennemløb, men *ringere* stabilitet – en indsats med både virkning og bivirkninger, hvilket netop er den nettogevinstanalyse, som emnet [AI-produktivitet](../ai-produktivitet-i-den-offentlige-sektor/) i denne gruppe gennemgår.

## Faldgruber

- **Manipulation af målene**: at puste antallet af udrulninger op med tomme releases eller udelade hotfixes fra tællingen af fejlslagne ændringer. Definér hændelserne lige så præcist, som en lovpligtig servicestandard definerer en "gennemført transaktion".
- **Ranglister på tværs af ministerier**: DORA's klynger sammenligner leverancepraksis, ikke tjenester med forskellige risikoprofiler; et system til skattebetaling, der er vurderet som "højt", kan være den rette holdning, hvor "elite" ville være uforsvarligt i lyset af kravene til sikkerhed.
- **At optimere ét mål alene**: hastighed uden fejlrate for ændringer er den klassiske afvejning mellem gennemløb og ustabilitet – rapportér alle fire samlet, ikke som én score.

## Kilder

- DORA research and the annual *Accelerate State of DevOps Report*. <https://dora.dev/>
- Forsgren N, Humble J, Kim G, *Accelerate: The Science of Lean Software and DevOps*, IT Revolution Press, 2018.
- Cabinet Office, Digital Efficiency Report, 2012.
- DORA, 2025 State of AI-assisted Software Development report. <https://dora.dev/dora-report-2025/>
