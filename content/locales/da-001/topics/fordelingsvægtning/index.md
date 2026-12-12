# Fordelingsvægtning

Fordelingsvægtning justerer pengeværdien af en omkostning eller gevinst efter, hvem der modtager den, ud
fra princippet om, at et ekstra pund er mere værd for en fattig husstand end for en rig. HM Treasurys
Green Book stiller en eksplicit metode til rådighed for at anvende denne vægtning, bygget på den
aftagende marginalnytte af indkomst, så vurderinger ikke i stilhed behandler et pund, som den rigeste
decil får, som lige så meget værd som et pund, den fattigste får.

## Hvorfor det er vigtigt

Almindelig cost-benefit-analyse lægger pund sammen uden at spørge, hvis pund det er, og antager dermed
implicit, at et pund er lige meget værd for alle – en antagelse, som økonomer længe har vidst er forkert.
En husstand med en indkomst på £15.000 om året oplever en gevinst på £1.000 helt anderledes end en
husstand med £150.000 om året, fordi marginalnytten af indkomst falder, når indkomsten stiger. Uden
vægtning favoriserer almindelige vurderinger systematisk indsatser, der gavner velhavende grupper, der
allerede har det godt, fordi deres større købekraft puster pengeværdien af de gevinster, der når dem, op
(en opgradering af en park nær dyre boliger "viser" en større gevinst i ejendomsværdi end den samme
opgradering nær billige boliger, alene fordi priserne er højere, ikke fordi velfærdsgevinsten er større).

Green Books supplerende vejledning om fordelingsanalyse, som blev skærpet, efter at finansministeriets
gennemgang i 2020 havde svaret på kritikken af, at vurderingsmetoden systematisk favoriserede London og
Sydøstengland, opstiller en formel vægtningsmetode baseret på en antaget elasticitet for
marginalnytten af indkomst på omkring 1,3 – det betyder, at en fordobling af indkomsten omtrent halverer
(præcis 2^-1,3 ≈ 0,41 gange) marginalværdien af et ekstra pund. Det er ikke en afrundingsjustering: den
kan ændre, hvilket af to konkurrerende programmer der viser den højeste nettonutidsværdi, især når en
indsats, der er koncentreret i et ressourcesvagt område, sammenlignes med en, der er spredt over hele
befolkningen.

## Matematikken

Green Books fordelingsvægt for et pund gevinst, der tilfalder en husstand med indkomstniveauet y, i
forhold til et pund ved den nationale gennemsnitsindkomst ȳ:

```
Vægt(y) = (ȳ / y)^e

hvor:
  y  = husstandsindkomst (eller indkomsten i den berørte gruppe)
  ȳ  = gennemsnitlig (reference-)husstandsindkomst
  e  = elasticiteten for marginalnytten af indkomst (Green Book: cirka 1,3)
```

Anvendelse af vægte på nettogevinster:

```
Vægtet gevinst = Σ [uvægtet gevinst til gruppe i × Vægt(y_i)]
```

En gruppe, der tjener det halve af det nationale gennemsnit (y = 0,5ȳ), får vægten (1/0,5)^1,3 = 2^1,3 ≈
2,46 – hvert pund gevinst til den gruppe tæller som omkring 2,46 gange et pund til en husstand med
gennemsnitsindkomst.

## Regneeksempel

**To konkurrerende lokale programmer**, hver med en uvægtet nettogevinst på £2 mio. om året, konkurrerer
om den samme regionale vækstpulje:

- *Program A*: en ordning for erhvervsstøtte i en velstående by med en gennemsnitlig husstandsindkomst på
  £45.000 (omkring 1,3 gange det antagne nationale gennemsnit på £35.000).
- *Program B*: et kompetenceprogram i et ressourcesvagt kvarter med en gennemsnitlig husstandsindkomst
  på £18.000 (omkring 0,51 gange det nationale gennemsnit).

```
Vægt(A) = (35.000 / 45.000)^1,3 = (0,778)^1,3 ≈ 0,72
Vægt(B) = (35.000 / 18.000)^1,3 = (1,944)^1,3 ≈ 2,53

Vægtet gevinst A = £2.000.000 × 0,72 = £1,44 mio.
Vægtet gevinst B = £2.000.000 × 2,53 = £5,06 mio.
```

Uvægtet står de to programmer lige. Vægtet for fordelingsvirkning er program B's gevinst mere end tre
gange større – et resultat, der vender anbefalingen om finansiering og afspejler Green Books udtrykkelige
formål med at kræve vægtningen vist og ikke kun det uvægtede forhold mellem gevinst og omkostning.

**Fordeling af tilskud fra en velgørende fond**: en bevillingsgiver, der sammenligner et tilskud på
£500.000, der når 1.000 lavindkomsthusstande (vægt ≈ 2,0, vægtet værdi svarende til £1 mio.), med de
samme £500.000, der når 1.000 husstande med mellemindkomst (vægt ≈ 1,0, vægtet værdi svarende til
£500.000), bør vise fordelingsargumentet eksplicit i sit bestyrelsesoplæg og ikke lade det være op til
læseren at udlede det.

## Sammenhængen med softwareudvikling

Fordelingsvægtning optræder sjældent direkte i mål for softwareleverancer, men den bør forme, hvordan
udviklings- og datateams designer måling og målretning:

- Når du bygger et effektdashboard eller en gevinstberegner, så vis indkomst- eller afsavnsprofilen for
  dem, der berøres, ikke kun en samlet gevinst – samlede tal uden fordelingsopdeling skjuler præcis den
  omvending, der er vist ovenfor.
- Knyt målretningslogikken i tjenestedesign til de samme data om afsavn, som Green Book bruger – se
  [indeks for multipel afsavn](../indeks-for-multipel-afsavn/) – så en digital tjenestes rækkevidde
  kan vurderes for lighed og ikke kun for effektivitet (det omstridte fjerde E i
  [valuta for pengene](../valuta-for-pengene/)).
- Når en algoritme fordeler en knap ressource (aftaletider, sagsbehandlertid, et tilskud), vil en
  uvægtet målfunktion om at "maksimere den samlede gevinst" pr. konstruktion genskabe præcis den skævhed,
  som Green Books vægtning findes for at rette op på – gør politikejerne udtrykkeligt opmærksomme på det,
  før der optimeres.

## Faldgruber

- **At anvende fordelingsvægte inkonsekvent i en portefølje.** At vægte gevinsterne i ét program, men
  ikke i det, det sammenlignes med, giver en skæv, ikke en mere retfærdig, sammenligning; Green Book
  kræver ens behandling.
- **At bruge ejendoms- eller markedsværdier som indikator for velfærd uden justering.** Markedspriser er
  selv forvrænget af den eksisterende indkomstulighed, hvilket netop er det, fordelingsvægtning skal
  rette op på – at bruge ujusterede markedsværdier kan tælle skævheden dobbelt.
- **At overse variation inden for grupper.** Vægtning efter områdets gennemsnitsindkomst (fx en decil i
  Index of Multiple Deprivation) kan give et forkert billede af personer, der ikke svarer til områdets
  gennemsnit; brug de mest finmaskede indkomstdata, der med rimelighed er tilgængelige.
- **At behandle elasticiteten på 1,3 som en universel konstant.** Green Book påpeger selv, at det er et
  skøn med et plausibelt interval; følsomhedstest store beslutninger mod alternative elasticiteter i
  stedet for at behandle 1,3 som eksakt.

## Kilder

- HM Treasury, "The Green Book: Central Government Guidance on Appraisal and Evaluation", and
  supplementary guidance on distributional impacts (2022 edition).
  <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- HM Treasury, "Green Book Review 2020: Findings and Response" (om kritikken af regional skævhed).
  <https://www.gov.uk/government/publications/green-book-review-2020-findings-and-response>
- Fujiwara D, Campbell R. "Valuation Techniques for Social Cost-Benefit Analysis." HM Treasury/DWP,
  2011 (baggrund for skøn over elasticiteten for marginalnytten af indkomst).
