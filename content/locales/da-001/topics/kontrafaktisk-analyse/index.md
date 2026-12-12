# Kontrafaktisk analyse

Et kontrafaktisk scenarie er et skøn over, hvad der ville være sket uden en indsats. Uden et sådant kan en
observeret ændring efter et programs start ikke skelnes fra en ændring, der ville være sket alligevel –
intet kontrafaktisk scenarie, ingen evidens for effekt, uanset hvor overbevisende før- og eftertallene
ser ud. HM Treasurys Magenta Book behandler opbygningen af et troværdigt kontrafaktisk scenarie som den
centrale metodiske opgave i effektevaluering, vigtigere end noget andet enkelt designvalg.

## Hvorfor det er vigtigt

"Kriminaliteten faldt 15 % året efter, at vi indførte programmet" er ikke evidens for, at programmet
virkede, medmindre man ved, hvad der ville være sket med kriminaliteten uden det – kriminaliteten kunne
være faldet 20 % alligevel på grund af uafhængige økonomiske eller demografiske tendenser, hvilket ville
betyde, at programmet faktisk gjorde tingene værre i forhold til det kontrafaktiske scenarie, selv om
det rå tal blev bedre. Det er den mest udbredte analytiske fejl i påstande om effekt i den offentlige og
sociale sektor: at forveksle en før/efter-sammenligning med evidens for årsagssammenhæng. Magenta Book
siger udtrykkeligt, at effektevaluering findes for at besvare et kontrafaktisk spørgsmål – "hvilken
forskel gjorde denne indsats?" – og at besvarelsen kræver, at man estimerer, ikke blot beskriver, den
verden, der ikke fandt sted.

Forskellige metoder opbygger det kontrafaktiske scenarie med forskellig grad af sikkerhed, og
offentlig evalueringsvejledning rangordner dem derefter. Randomiserede kontrollerede forsøg (RCT'er),
hvor personer eller områder tilfældigt fordeles til at modtage en indsats eller ej, giver det stærkeste
kontrafaktiske scenarie, fordi lodtrækningen sikrer, at indsats- og kontrolgruppen i gennemsnit kun
adskiller sig ved at modtage indsatsen. Cabinet Office og What Works Network har fremmet RCT'er i hele
den britiske politik siden rapporten "Test, Learn, Adapt" fra Behavioural Insights Team i 2012, netop
fordi svagere design er sårbare over for confounding – den observerede forskel kan afspejle, hvem der
valgte at deltage, ikke programmets effekt. Hvor lodtrækning er upraktisk eller uetisk (som det ofte er
for programmer med et lovbestemt retskrav eller for politikændringer for hele befolkningen), opstiller
Magenta Book et eksplicit hierarki af svagere, men stadig nyttige alternativer: matchede
sammenligningsgrupper, forskel-i-forskelle-design, regressionsdiskontinuitet omkring tærskler for
berettigelse og som sidste udvej en simpel før/efter-sammenligning – tydeligt markeret som den svageste
form for evidens, der let forveksler programmets effekt med effekten af alt det andet, der ændrede sig
samtidig.

## Matematikken

Den kontrafaktiske tilgang, der gælder for alle metoder:

```
Estimeret effekt = Resultat(med indsats) − Resultat(kontrafaktisk: uden indsats)

IKKE:
Estimeret effekt ≠ Resultat(efter) − Resultat(før)   [blander tid sammen med indsats]
```

Forskel-i-forskelle (difference-in-differences, DiD), et af de mest anvendte kvasieksperimentelle
design i offentlig evaluering, isolerer indsatsens effekt ved at trække sammenligningsgruppens egen
før/efter-ændring fra:

```
DiD-estimat = [Resultat(indsats, efter) − Resultat(indsats, før)]
            − [Resultat(sammenligning, efter) − Resultat(sammenligning, før)]
```

Det fjerner enhver tendens, der er fælles for begge grupper (fx et nationalt økonomisk skift, der
påvirker alle), og efterlader kun den forskel i ændring, der kan tilskrives indsatsen.

## Regneeksempel

**Beskæftigelsesprogram, før/efter (svagt design)**: en ordning for jobstøtte oplyser, at
beskæftigelsen blandt deltagerne steg fra 40 % til 55 % i løbet af et år – en naiv konklusion om "+15
procentpoint på grund af programmet".

**Samme program, forskel-i-forskelle (stærkere design)**: en matchet sammenligningsgruppe af lignende
ikke-deltagere fra samme lokale arbejdsmarked viser, at beskæftigelsen steg fra 38 % til 47 % i samme år
(et nationalt økonomisk opsving var i gang).

```
Ændring i indsatsgruppen:       55 % − 40 % = +15 procentpoint
Ændring i sammenligningsgruppen: 47 % − 38 % = +9 procentpoint

DiD-estimat (programmets reelle effekt) = 15 − 9 = +6 procentpoint
```

Den ærlige effekt, der kan tilskrives programmet, er 6 procentpoint, ikke 15 – mere end halvdelen af den
tilsyneladende forbedring fra før til efter ville være sket uanset programmet, drevet af det samme
økonomiske opsving, som løftede sammenligningsgruppen.

**Regressionsdiskontinuitet, tærskel for berettigelse**: en tilskudsordning er kun åben for
virksomheder med færre end 50 ansatte. At sammenligne resultaterne for virksomheder lige under tærsklen
(45–49 ansatte, berettigede) med virksomheder lige over den (50–54 ansatte, ikke berettigede) giver et
troværdigt kontrafaktisk scenarie, fordi virksomheder på hver side af en vilkårlig administrativ grænse
ellers ligner hinanden – det er tærsklen, ikke nogen underliggende egenskab ved virksomheden, der afgør
berettigelsen. En gennemsnitlig forskel i resultat på £2.000 mellem de to grupper, observeret netop ved
tærsklen, kan tilskrives tilskuddet med langt større sikkerhed end en simpel sammenligning af alle
berettigede med alle ikke-berettigede virksomheder (som systematisk adskiller sig i størrelse).

## Sammenhængen med softwareudvikling

Kontrafaktisk tænkning bør forme, hvordan systemer til effektopfølgning og evalueringspipelines i
software til den offentlige og sociale sektor designes:

- Byg registrering af en sammenligningsgruppe ind i systemet fra starten – registrér, hvem der var
  berettiget, men ikke tilmeldt, eller en matchet gruppe af ikke-deltagere – i stedet for at
  eftermontere det, når et program allerede har kørt, og der kun findes før/efter-data.
- Hvor lodtrækning er mulig (en trinvis udrulning, en digital tjeneste, der åbnes for nogle brugere før
  andre), så instrumentér systemet, så den tilfældige fordeling bevares som et felt, der kan søges i;
  en trinvis udrulning ødelægger utilsigtet sin egen evalueringsværdi, hvis rækkefølgen for
  fordelingen ikke logges.
- Det er den grundlæggende metode bag [effektevalueringsmetoder](../effektevalueringsmetoder/) og det,
  der adskiller den fra [effektevaluering versus procesevaluering](../effektevaluering-versus-procesevaluering/),
  hvor sidstnævnte spørger, om et program blev leveret som tiltænkt, snarere end om det forårsagede en
  effekt.
- [Additionalitet og dødvægt](../additionalitet-og-dødvægt/) og
  [fortrængning og tilskrivning](../fortrængning-og-tilskrivning/) er begge i bund og grund
  kontrafaktiske spørgsmål – dødvægt er "hvad ville netop dette resultat have været uden indsatsen",
  anvendt som en korrektion snarere end som et fuldt evalueringsdesign.

## Faldgruber

- **At behandle før/efter som evidens for årsagssammenhæng.** Det er den mest udbredte og mest
  konsekvensrige fejl i effektrapportering i den offentlige og sociale sektor; en før/efter-ændring
  blander programmets effekt sammen med alt andet, der ændrede sig i samme periode.
- **At bruge en sammenligningsgruppe, der systematisk adskiller sig fra indsatsgruppen.** En matchet
  sammenligningsgruppe skal reelt ligne indsatsgruppen på de relevante egenskaber (se
  metodehierarkiet for [kontrafaktisk analyse](../kontrafaktisk-analyse/) i Magenta Book); at
  sammenligne programdeltagere (som selv har tilmeldt sig og ofte er mere motiverede) med
  ikke-deltagere (som ikke har) risikerer, at selektionsbias forklæder sig som programeffekt.
- **At ødelægge muligheden for lodtrækning gennem dårligt leverancedesign.** En trinvis eller
  randomiseret udrulning bevarer kun sin evalueringsværdi, hvis fordelingen er reelt tilfældig og
  registreret – lader man lokale ledere vælge, hvem der kommer først, forsvinder formålet.
- **At påstå for stor præcision ud fra et svagt design.** Et før/efter-estimat bør præsenteres som
  vejledende, ikke som en målt effektstørrelse; Magenta Books evidenshierarki findes, for at styrken af
  en påstand matcher styrken af det design, der frembragte den.

## Kilder

- HM Treasury, "The Magenta Book: Central Government Guidance on Evaluation" (2020), and its
  supplementary guide on quasi-experimental methods.
  <https://www.gov.uk/government/publications/the-magenta-book>
- Cabinet Office / Behavioural Insights Team, "Test, Learn, Adapt: Developing Public Policy with
  Randomized Controlled Trials" (2012).
- What Works Network, standards of evidence guidance. <https://www.gov.uk/guidance/what-works-network>
- Angrist JD, Pischke J-S. *Mostly Harmless Econometrics: An Empiricist's Companion*. Princeton
  University Press, 2009 (standardreference for metoderne forskel-i-forskelle og
  regressionsdiskontinuitet).
