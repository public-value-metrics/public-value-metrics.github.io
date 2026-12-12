# Multikriterieanalyse (MCDA)

Multikriterieanalyse (multi-criteria decision analysis, MCDA) scorer og vejer muligheder op mod flere
forskellige, vægtede kriterier på én gang og giver en rangordnet sammenligning uden at tvinge hvert
kriterium ind på én skala i penge eller naturlige enheder. Det er vurderingsmetoden for beslutninger,
hvor de resultater, der betyder noget, reelt ikke kan koges ned til ét tal.

## Hvorfor det er vigtigt

Green Book godkender udtrykkeligt MCDA (både bogens casestudier i boks 2 og bilag A behandler den
direkte) til vurderinger, hvor gevinsterne er "reelt usammenlignelige" – hvor det at omregne alt til
penge via [samfundsøkonomisk cost-benefit-analyse](../samfundsøkonomisk-cost-benefit-analyse/) eller til ét
resultat via [omkostningseffektivitetsanalyse](../omkostningseffektivitetsanalyse-i-den-offentlige-sektor/) ville give
et forkert billede af beslutningen i stedet for at belyse den
(<https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>).
Valget af placering af et nyt fængsel afvejer fx anlægsomkostning mod virkning på lokalsamfundet,
trafikforbindelser, miljøpåvirkning og mulighederne for at rekruttere personale – kriterier, der ikke har
en fælles enhed, og hvor det at tvinge en fælles enhed (typisk penge) igennem ville snige en
værdidom ind om den relative betydning af fx miljøpåvirkning over for omkostning, forklædt som objektiv
aritmetik.

MCDA's ærlighed er også dens største sårbarhed: fordi vægtene fastsættes af den, der gennemfører
vurderingen (eller af et panel), er metoden kun så legitim som vægtningsprocessen. Green Books
vejledning siger udtrykkeligt, at kriterier og vægte skal aftales og offentliggøres, *før* mulighederne
scores, netop for at forhindre, at en bedømmer arbejder baglæns fra en foretrukken mulighed til de vægte,
der retfærdiggør den.

## Matematikken

```
For hver mulighed i og hvert kriterium j:
  Score_ij   = mulighedens præstation på kriteriet (ofte 0-100
               eller 1-10, fra evidens, ekspertvurdering eller scoring ved interessenter)
  Vægt_j     = kriterium j's relative betydning; vægtene summerer til 1 (eller 100)

Vægtet score for mulighed i = Σ_j (Score_ij × Vægt_j)

Fremgangsmåde:
1. Aftal kriterier og vægte, FØR nogen mulighed scores (swing-vægtning eller
   parvise sammenligninger, fx AHP, er almindelige metoder til at fastlægge dem).
2. Scor hver mulighed på hvert kriterium på en fælles skala, så vidt muligt
   ud fra evidens.
3. Beregn vægtede totaler; rangordn mulighederne.
4. Følsomhedstest vægtene: holder rangordenen, når der er plausibel uenighed
   om, hvor meget hvert kriterium bør betyde?
```

MCDA giver ikke en forsvarlig absolut værdi på samme måde som nettonutidsværdien i samfundsøkonomisk
cost-benefit-analyse – den giver kun en rangorden, der er betinget af de aftalte vægte. Det er en fordel,
når beslutningen reelt handler om at afveje usammenlignelige goder, og en ulempe, hvis den bruges til at
undgå det sværere arbejde med at sætte kroner og øre på, hvor det faktisk var muligt.

## Regneeksempel

**Kommune**: en kommune, der skal vælge placering af en ny genbrugsplads, scorer tre grunde på fire
kriterier, vægtet af et tværgående panel før noget besøg på grundene:

```
Kriterier (vægt):         Anlægsomkostning (30 %)  Trafikadgang (25 %)
                          Virkning på lokalsamfundet (25 %)  Miljøpåvirkning (20 %)

Scorer for grundene (0-100, højere = bedre):
Grund A: omkostning 80, adgang 60, lokalsamfund 40, miljø 70
Grund B: omkostning 60, adgang 90, lokalsamfund 70, miljø 50
Grund C: omkostning 90, adgang 50, lokalsamfund 80, miljø 60

Vægtede totaler:
Grund A = 80(0,30) + 60(0,25) + 40(0,25) + 70(0,20) = 24+15+10+14 = 63
Grund B = 60(0,30) + 90(0,25) + 70(0,25) + 50(0,20) = 18+22,5+17,5+10 = 68
Grund C = 90(0,30) + 50(0,25) + 80(0,25) + 60(0,20) = 27+12,5+20+12 = 71,5
```

Grund C ligger øverst. En følsomhedskørsel, der flytter vægten for virkning på lokalsamfundet fra 25 %
til 35 % (og tager de 10 point fra anlægsomkostning), ændrer grund C's total til 71,5 − 3 + 8 = 76,5 og
grund B's til 68 − 6 + 7 = 69 – grund C fører stadig, så rangordenen holder over for denne plausible
uenighed om vægtningen, hvilket netop er det tjek, Green Book forventer at se rapporteret.

**Velgørende fond**: en tilskudsgivende fond, der skal vælge mellem at finansiere en
gældsrådgivningstjeneste, et netværk af fødevarebanker og et program for økonomisk forståelse, bruger
MCDA i stedet for SROI (se [socialt afkast af investeringer](../socialt-afkast-af-investeringer/)) netop
fordi bestyrelsesmedlemmerne i god tro er uenige om, hvorvidt krisehjælp eller forebyggelse bør veje
tungest – MCDA lader dem blive enige om uenighedens *form* (et vægtinterval) i stedet for at lade, som om
ét SROI-forholdstal løser den.

## Sammenhængen med softwareudvikling

MCDA er det naturlige værktøj til valg af leverandør og arkitektur, når kriterierne reelt er i
konflikt – valget mellem et cloudbaseret og et lokalt hostet sagsbehandlingssystem afvejer omkostning,
risiko for datasuverænitet, tilgængelighed og leveringshastighed på måder, der ikke kan koges ned til
ét tal. Udviklingsledere bør insistere på, at vægtningen sker, før mulighederne scores, præcis som Green
Book kræver, fordi en vægtningsøvelse, der gennemføres efter at have set den korte liste, pålideligt
glider hen mod den mulighed, rummet allerede foretrak. Se
[udvikle eller købe i den offentlige sektor](../udvikle-eller-købe-i-den-offentlige-sektor/) for en almindelig anvendelse af
MCDA og [scorecard for offentlig værdi](../scorecard-for-offentlig-værdi/) for et beslægtet værktøj til
struktureret scoring, der bruges efter beslutningen i stedet for før.

## Faldgruber

- **At fastsætte vægte efter at have set mulighederne.** Det er den mest udbredte måde, MCDA bliver
  manipuleret på, bevidst eller ej; offentliggør vægtene før scoringen, og registrér, hvem der satte dem.
- **At behandle den vægtede total som et hårdt tal.** En score på 71,5 mod 68 er ikke en statistisk
  meningsfuld forskel, medmindre følsomhedsanalysen bekræfter, at rangordenen er stabil; rapportér
  intervaller, ikke falsk præcision.
- **At bruge MCDA til at undgå værdisætning i penge, der faktisk var mulig.** Hvis de fleste kriterier
  troværdigt kunne prissættes, kasserer det at falde tilbage på MCDA i stedet for
  [samfundsøkonomisk cost-benefit-analyse](../samfundsøkonomisk-cost-benefit-analyse/) information, som vurderingen
  kunne have brugt.
- **At lade én dominerende interessent fastsætte alle vægtene alene.** God praksis efter Green Book
  forventer, at vægtene fastlægges af et repræsentativt panel, ikke af den sponsorerende direktør, så
  vurderingen ikke blot udleder det, den person allerede ønskede.

## Kilder

- HM Treasury. "The Green Book: appraisal and evaluation in central government." 2022, Annex A
  (multi-criteria decision analysis) and Box 2 case studies.
  <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- Department for Communities and Local Government. "Multi-criteria analysis: a manual." 2009.
  <https://www.gov.uk/government/publications/multi-criteria-analysis-a-manual>
- Belton V, Stewart TJ. "Multiple Criteria Decision Analysis: An Integrated Approach." Kluwer,
  2002.
