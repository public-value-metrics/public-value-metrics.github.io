# Trivselsværdisætning (WELLBY)

Trivselsværdisætning prissætter en politiks virkning direkte i livstilfredshed med WELLBY'en
(wellbeing-adjusted life year, trivselsjusteret leveår) som enhed – én WELLBY svarer til en ændring på ét
point på en skala for livstilfredshed fra 0 til 10, der varer i ét år. Det er HM Treasurys officielt
godkendte alternativ til at værdisætte hver gevinst gennem betalingsvilje.

## Hvorfor det er vigtigt

HM Treasurys "Wellbeing guidance for appraisal: supplementary Green Book guidance" (2021,
<https://www.gov.uk/government/publications/green-book-supplementary-guidance-wellbeing>) bragte formelt
data om subjektiv trivsel ind i statslige vurderinger og gav analytikere en vej til at værdisætte resultater –
sociale forbindelser, mental sundhed, sikkerhed, borgerdeltagelse – som metoder med
[udtrykte præferencer](../værdisætning-ud-fra-udtrykte-præferencer/) og [afslørede præferencer](../værdisætning-ud-fra-afslørede-præferencer/)
har svært ved at prissætte overbevisende, fordi folk ofte er dårlige til at forudsige, hvor meget et gode
faktisk vil påvirke deres tilfredshed med livet. Vejledningen, der er udviklet sammen med What Works Centre for
Wellbeing, fastsætter en anbefalet pengeværdi pr. WELLBY – £13.000 (2021-priser, revideres med mellemrum) –
udledt af den sammenhæng mellem indkomst og livstilfredshed, der observeres i store trivselsundersøgelser
(primært ONS' Annual Population Survey, som har stillet de fire ONS4-spørgsmål om trivsel siden 2011), hvilket
giver analytikere en omregningskurs tilbage til pund, når der er brug for en sammenligning i penge med andre
vurderinger efter Green Book.

Metoden har betydning, fordi den vender den sædvanlige værdisætningslogik om: i stedet for at spørge, hvad
folk ville betale for et resultat (udtrykte præferencer), eller udlede værdien af en beslægtet
markedstransaktion (afslørede præferencer), måler den resultatets virkning på den rapporterede
livstilfredshed direkte og går dermed uden om kløften mellem det, folk siger, de vil have, og det, der faktisk
gør dem bedre stillet. Det er også dens centrale begrænsning – selvrapporteret livstilfredshed påvirkes af
tilpasning og indramningseffekter, som en omhyggelig praktiker skal kontrollere for.

## Matematikken

```
WELLBY = 1 point i livstilfredshed (skala 0-10) opretholdt for 1 person i 1 år

Samlede WELLBY'er fra en politik =
  Σ (ændring i scoren for livstilfredshed) × (antal berørte personer)
    × (varighed i år, tilbagediskonteret med den samfundsmæssige diskonteringsrate)

Værdi i penge = Samlede WELLBY'er × værdi pr. WELLBY
  (HM Treasurys anbefalede værdi: £13.000 pr. WELLBY, 2021-priser,
   revideres med mellemrum – tjek den aktuelle vejledning før brug)
```

Det adskiller sig fra sundhedsøkonomiens [trivselsjusterede leveår](../trivselsjusterede-leveår/), som
typisk er forankret i skalaer for helbredsrelateret livskvalitet (EQ-5D og lignende) frem for generel
livstilfredshed; de to er beslægtede, men kan ikke bytte plads, og vurderinger efter Green Book bør
udtrykkeligt angive, hvilken skala og indhentningsmetode der ligger bag et rapporteret WELLBY-tal.

## Regneeksempel

**Kommune**: en kommune driver en lokal besøgsvenneordning for isolerede ældre borgere, der betjener 400
personer. En før/efter-undersøgelse af trivsel med ONS4-spørgsmålet om livstilfredshed viser, at deltagernes
gennemsnitlige score stiger fra 5,8 til 6,5 – en gevinst på 0,7 point – opretholdt i programmets finansierede
varighed på 2 år.

```
Frembragte WELLBY'er = 400 personer × 0,7 point × 2 år = 560 WELLBY'er
Værdi i penge = 560 × £13.000 = £7,28 mio.
Programomkostning = £450.000 over 2 år

Forhold mellem gevinst og omkostning ≈ £7,28 mio. / £0,45 mio. ≈ 16:1
```

Et så højt forholdstal bør give anledning til granskning snarere end fejring – Green Books vejledning om
trivsel advarer udtrykkeligt mod at tage selvrapporterede gevinster fra små stikprøver for pålydende uden at
tjekke for selektionseffekter (var det kun de mest selskabelige borgere, der havde størst sandsynlighed for
fremgang, der kom med i ordningen?) og uden en sammenligningsgruppe; en veldesignet evaluering ville
modregne en kontrafaktisk ændring observeret hos ikke-deltagere, se
[kontrafaktisk analyse](../kontrafaktisk-analyse/).

**Staten**: at sammenligne to beskæftigelsesprogrammer med WELLBY'er frem for indtjening alene fanger, at
ledighed har en trivselsomkostning ud over den tabte indkomst – britisk trivselsforskning finder konsekvent,
at ledighed mindsker livstilfredsheden mere, end indkomsttabet alene ville forudsige, på grund af de
ikke-økonomiske virkninger af at miste struktur, formål og social kontakt. Et program, der kun evalueres på
indtjeningsgevinst, ville blive undervurderet i forhold til et, der også evalueres på WELLBY'er.

## Sammenhængen med softwareudvikling

Trivselsværdisætning når sjældent direkte frem til udviklingsteams, men den former, hvad "succes" defineres
som for produkter i den sociale sektor og offentlige tjenester – en digital besøgsvenneplatform, et værktøj
til visitation inden for mental sundhed eller en platform for isolerede borgere bør forvente, at deres effekt
på et tidspunkt vil blive målt på denne måde, hvilket betyder, at produktanalysen skal registrere, *hvem* der
nås, og i *hvor lang tid*, ikke kun optællinger af brug. Byg instrumentering til trivselsundersøgelser (ONS4
eller validerede ækvivalenter) ind i evalueringen af tjenesten fra starten i stedet for at skrue den på
bagefter; at eftermontere en baseline for trivsel, når en tjeneste er lanceret, mister før/efter-
sammenligningen helt. Se [resultater versus output](../resultater-versus-output/) og
[effektevalueringsmetoder](../effektevalueringsmetoder/).

## Faldgruber

- **Ingen kontrafaktisk situation eller sammenligningsgruppe.** En gevinst i trivsel før/efter uden kontrol
  for, hvad der ville være sket alligevel, overdriver programmets virkning; se
  [kontrafaktisk analyse](../kontrafaktisk-analyse/) og
  [additionalitet og dødvægt](../additionalitet-og-dødvægt/).
- **Små, selvudvalgte stikprøver.** Trivselsundersøgelser blandt programdeltagere, der selv har meldt sig,
  er udsatte for selektionsbias – de, der kom med og blev, var sandsynligvis allerede i fremgang.
- **At behandle omregningen i £ pr. WELLBY som præcis.** Værdien i penge er en politisk konvention udledt af
  regressioner mellem indkomst og trivsel, ikke en markedspris; brug den til sammenlignelighed på tværs af
  vurderinger efter Green Book, ikke som en påstand om, hvad trivsel "er værd".
- **At forveksle WELLBY'er med helbredsrelaterede QALY'er.** De to måler forskellige begreber på forskellige
  skalaer; se [trivselsjusterede leveår](../trivselsjusterede-leveår/) for den sundhedsøkonomiske
  variant, og tag ikke gennemsnittet af de to.

## Kilder

- HM Treasury. "Wellbeing guidance for appraisal: supplementary Green Book guidance." 2021.
  <https://www.gov.uk/government/publications/green-book-supplementary-guidance-wellbeing>
- What Works Centre for Wellbeing. <https://whatworkswellbeing.org/>
- Office for National Statistics. "Personal well-being in the UK" (ONS4 measures).
  <https://www.ons.gov.uk/peoplepopulationandcommunity/wellbeing>
- Fujiwara D, et al. "Wellbeing Valuation: A Nascent Field?" LSE / Simetrica research summaries.
