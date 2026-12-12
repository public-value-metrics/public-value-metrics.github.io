# Effektevalueringsmetoder

Effektevalueringsmetoder er de statistiske og eksperimentelle design, der bruges til at estimere, hvad
en politik eller et program faktisk forårsagede, adskilt fra det, der ville være sket alligevel –
randomiserede kontrollerede forsøg (RCT'er), forskel-i-forskelle, propensity score matching og
regressionsdiskontinuitet er de fire, der bruges mest i britisk politik. De findes, fordi de fleste
offentlige indsatser ikke kan afprøves i et laboratorium: man kan ikke trække lod om, hvilken by der får en
ny busrute, på samme måde som man kan trække lod om, hvilken patient der får et lægemiddel, så disse
metoder låner den samme årsagslogik uden altid at kræve tilfældig fordeling.

## Hvorfor det er vigtigt

HM Treasurys Magenta Book, bilag A om kvasieksperimentelle metoder, er den britiske stats kanoniske
vejledning i at vælge mellem disse design, og organer som Education Endowment Foundation og What Works
Centre for Local Economic Growth institutionaliserer et evidenshierarki bygget op omkring dem – RCT'er,
hvor lodtrækning er mulig og etisk forsvarlig, kvasieksperimentelle design, hvor den ikke er. Valget af
metode er ikke en teknisk eftertanke: det afgør, om en evaluering kan besvare "forårsagede programmet
dette?" eller kun "skete dette, efter at programmet startede?", hvilket er det samme spørgsmål, som
[kontrafaktisk analyse](../kontrafaktisk-analyse/) er bygget til at tvinge praktikere til at stille,
før nogen evaluering bestilles.

## Matematikken

```
RCT:
  Effekt = gennemsnit(resultat | indsatsgruppe) − gennemsnit(resultat | kontrolgruppe)
  (gyldigt, fordi fordelingen til indsatsen er tilfældig)

Forskel-i-forskelle (DiD):
  Effekt = [resultat_efter(indsats) − resultat_før(indsats)]
         − [resultat_efter(kontrol) − resultat_før(kontrol)]
  (kræver en antagelse om "parallelle tendenser": indsats- og kontrolgruppe ville have
   bevæget sig ens uden indsatsen)

Propensity score matching (PSM):
  1. Estimér P(indsats = 1 | kovariater X) for hver enhed → propensity score
  2. Match enheder med indsats med enheder uden indsats, der har lignende propensity scores
  3. Effekt = gennemsnit(resultat | indsats) − gennemsnit(resultat | matchet kontrol)

Regressionsdiskontinuitet (RDD):
  Effekt = spring i resultatet observeret ved tærsklen for berettigelse,
           hvor enheder lige over og lige under grænsen sammenlignes
```

## Regneeksempel

**Kommune (forskel-i-forskelle for et program for familier med komplekse problemer)**: resultatet er
fremmøde i skolen. Indsatsområdet går fra 84 % til 89 % fremmøde (+5 procentpoint) i programperioden;
et sammenligneligt område uden indsats går fra 85 % til 87 % (+2 procentpoint) i samme periode.
DiD-estimat for effekten: 5 − 2 = +3 procentpoint, der kan tilskrives programmet. Anvendt på en årgang
af 2.000 elever i indsatsområdet svarer det til omkring 60 flere elever (3 % × 2.000), der når den højere
fremmødekategori – en ekstrapolation, der bør rapporteres med forbeholdet om parallelle tendenser, ikke
som et præcist antal.

**Velgørende organisation (propensity score matching for en organisation, der styrker
beskæftigelsesegnethed)**: 300 programdeltagere matches med 300 personer fra et større administrativt
datasæt ved hjælp af propensity scores bygget på alder, tidligere beskæftigelse og
uddannelsesniveau. Beskæftigelsesfrekvens efter tolv måneder: matchet indsatsgruppe 46 %, matchet
sammenligningsgruppe 33 %. PSM-estimat for effekten: 46 % − 33 % = +13 procentpoint, der kan tilskrives
programmet, under forudsætning af at ingen uobserveret confounder (som motivation) driver både deltagelse
og resultat.

## Sammenhængen med softwareudvikling

Om nogen af disse design senere er mulige, afhænger i høj grad af beslutninger om datahåndtering, der
træffes tidligt. RDD kræver en præcist registreret tildelingsvariabel og en reelt skarp grænse for
berettigelse; DiD kræver sammenlignelige paneldata over tid for både indsats- og
sammenligningsområder, hvilket betyder konsistente sammenkædninger på tværs af systemer og år; PSM
kræver rige baselinedata om kovariater, registreret før indsatsen, ikke rekonstrueret bagefter. En
datamodel, der fra starten er designet sammen med en [forandringsteori](../forandringsteori/) og en
[logikmodel](../logikmodel/) – og som registrerer baselinekovariater, datoer og poster, der kan indgå i
en sammenligningsgruppe – er det, der gør en stringent effektevaluering mulig senere i stedet for et dyrt
kapløb bagefter. Se [effektevaluering versus procesevaluering](../effektevaluering-versus-procesevaluering/)
for det supplerende spørgsmål, som disse metoder ikke besvarer alene.

## Faldgruber

- **At presse et RCT igennem, hvor det er umuligt eller uetisk**, eller omvendt aldrig at overveje et
  kvasieksperimentelt design, når en reel mulighed for et – en politisk fastsat grænse, en trinvis
  udrulning – var til stede og ikke blev brugt.
- **At overse antagelsen om parallelle tendenser i DiD.** Hvis sammenligningsområdet allerede bevægede
  sig væk fra indsatsområdet før indsatsen, er sammenligningen af to tidspunkter forurenet; tjek
  tendenserne før, ikke kun før/efter.
- **Kun at matche på observerede kovariater i PSM.** Uobserveret selektion, som deltagernes motivation,
  kan skævvride estimatet, selv når de observerede kovariater er godt afbalancerede.
- **Manipulation af tildelingsvariablen i RDD.** Hvis folk kan påvirke deres score, så de lige netop
  falder inden for en tærskel for berettigelse, isolerer diskontinuiteten ikke længere en årsagseffekt.

## Kilder

- HM Treasury, Magenta Book (2020), Annex A: Quasi-Experimental Methods. <https://www.gov.uk/government/publications/the-magenta-book>
- What Works Centre for Local Economic Growth, evidence review methodology. <https://whatworksgrowth.org/>
- Education Endowment Foundation, evaluation guidance. <https://educationendowmentfoundation.org.uk/>
