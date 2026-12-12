# Alternativer til BNP

Alternativer til BNP er mål, der er bygget til at indfange det, som bruttonationalproduktet strukturelt
overser: ulønnet omsorgsarbejde, nedslidning af miljøet, indkomstfordeling og om væksten faktisk
forbedrer menneskers liv. De bedst kendte er Genuine Progress Indicator (GPI) og Bhutans indeks for
bruttonationallykke (Gross National Happiness, GNH); argumentet for at tage dem alvorligt blev mest
indflydelsesrigt fremført af Stiglitz-Sen-Fitoussi-kommissionen i 2009. For udviklere, der bygger
offentlige dashboards eller systemer til nøgletal, er "hvilket tal tæller som fremskridt" en
designbeslutning med reelle konsekvenser for, hvad der bliver finansieret.

## Hvorfor det er vigtigt

Simon Kuznets, der byggede de amerikanske nationalregnskaber i 1930'erne, advarede i 1934 Kongressen om,
at "en nations velfærd næppe kan udledes af en måling af nationalindkomsten" – et forbehold, som tallet
voksede fra næsten øjeblikkeligt. BNP tæller oprydningen efter et olieudslip som vækst og en forælders
ulønnede børnepasning som ingenting; det skelner ikke mellem udgifter, der opbygger varig trivsel, og
udgifter, der blot opvejer skade, der allerede er sket. Stiglitz-Sen-Fitoussi-kommissionen, der blev
nedsat af Frankrigs præsident Nicolas Sarkozy og ledet af Joseph Stiglitz, Amartya Sen og Jean-Paul
Fitoussi, konkluderede i 2009, at statistiske systemer burde flytte vægten "fra at måle økonomisk
produktion til at måle menneskers trivsel", og at bæredygtighed burde følges separat fra den aktuelle
trivsel i stedet for at blive foldet ind i ét tal. Alternativer til BNP omsætter den anbefaling til
praksis. GPI, som tænketanken Redefining Progress udviklede i 1990'erne med udgangspunkt i William
Nordhaus og James Tobins Measure of Economic Welfare fra 1972, tager udgangspunkt i det private forbrug
(ligesom BNP) og lægger derefter de ikke-markedsmæssige gevinster til, som BNP udelader
(husholdningsarbejde, frivilligt arbejde), mens det trækker de defensive omkostninger og
nedslidningsomkostninger fra (kriminalitet, forurening, pendling, forbrug af ressourcer), som BNP fejlagtigt
tæller som positive. Bhutans GNH-indeks, der administreres af GNH Centre Bhutan
(<https://www.gnhcentre.bt/>), går endnu længere og erstatter vækst som landets erklærede
forfatningsmæssige mål: det samler 33 indikatorer inden for 9 områder – psykisk trivsel, sundhed,
uddannelse, tidsforbrug, kulturel mangfoldighed, god regeringsførelse, lokalsamfundets vitalitet,
økologisk mangfoldighed og levestandard – i én score baseret på tilstrækkelighed, som bruges direkte til
at screene regeringens politiske forslag.

## Matematikken

```
GPI = privat forbrug
      + ikke-markedsmæssige gevinster (husholdningsarbejde, frivilligt arbejde, videregående uddannelse)
      − defensive og sociale omkostninger (kriminalitet, forurening, pendling, familieopløsning)
      − nedslidning af natur- og socialkapital (forbrug af ressourcer, tab af landbrugsjord)

GNH-tilstrækkelighedsscore pr. område:
  en person er "tilstrækkelig" i et område, når vedkommende er over tærsklen på hver indikator
  Lykkeindeks = (% af befolkningen, der er tilstrækkelig i ≥ 6 af 9 områder)
                + (vægtet gennemsnitligt underskud for det mindretal, der "endnu ikke er lykkeligt")
```

## Regneeksempel

**Region, GPI**: det private forbrug er $50 mia. Læg den anslåede værdi af husholdnings- og frivilligt
arbejde på $12 mia. til (opgjort til lønsatser for erstatningsomkostning – se
[værdien af frivilligt arbejde](../værdien-af-frivilligt-arbejde/)). Træk de anslåede årlige omkostninger ved
trængsel i pendlingen ($3 mia.), kriminalitet ($4 mia.) og langsigtet nedslidning af ressourcer ($6 mia.)
fra:

```
GPI = 50 + 12 − 3 − 4 − 6 = 49 ($ mia.)
```

Hvis BNP voksede fra $50 mia. til $55 mia. det år (+10 %), men de defensive omkostninger og
nedslidningsomkostningerne voksede hurtigere end forbruget, kan GPI falde, selv om BNP stiger – den
"tærskelhypotese", som GPI-forskere henviser til for højindkomstøkonomier siden omkring 1970'erne, hvor
væksten blev ved med at stige, mens GPI flad ud.

**Borger, GNH**: en respondent er over tilstrækkelighedstærsklen i 7 af 9 områder (sundhed, uddannelse,
levestandard, lokalsamfundets vitalitet, kulturel mangfoldighed, økologisk mangfoldighed, tidsforbrug),
men under i psykisk trivsel og god regeringsførelse. Fordi 7 ≥ 6, tælles vedkommende som "lykkelig" i
optællingen; indekset følger separat dybden af de to underskud, så en snæver beståelse ikke kan
forveksles med en komfortabel.

## Sammenhængen med softwareudvikling

- Et dashboard med nøgletal, der kun er modelleret på gennemløb eller udgifter (BNP-mønstret), vil
  systematisk overse den skade, der sker, når gennemløbet skabes – antallet af supporthenvendelser
  behandlet som "engagement" i stedet for "brugernød" er softwareleverancens udgave af at tælle et
  olieudslip som vækst.
- Regnskab i GPI-stil er et nyttigt revisionsmønster for ethvert sæt af
  [nøgletal i den offentlige sektor](../nøgletal-i-den-offentlige-sektor/): spørg for hvert overskriftsmål for output,
  hvilken defensiv omkostning det i stilhed pådrager sig (omarbejde, hændelseshåndtering, udbrændthed),
  og træk den fra, på samme måde som GPI trækker defensive udgifter fra forbruget.
- GNH's metode med tilstrækkelighed pr. område – bestået/ikke bestået pr. dimension og derefter
  sammenlægning – er strukturelt samme teknik som [multikriterieanalyse](../multikriterieanalyse/)
  og er værd at genbruge overalt, hvor én samlet score ville skjule en kritisk svigtende dimension.

## Faldgruber

- **At behandle GPI som et præcist nationalregnskab** – i modsætning til BNP har GPI ingen enkelt,
  standardiseret metode; forskellige undersøgelser vægter pendlingsomkostninger, frivillig tid eller
  nedslidning af ressourcer forskelligt, så sammenligninger af GPI på tværs af undersøgelser er langt
  mindre pålidelige end sammenligninger af BNP på tværs af lande.
- **At overføre GNH uændret til en anden politisk kultur** – indeksets vægte for områderne og dets
  tærskler for tilstrækkelighed blev fastsat gennem høring i Bhutan; at kopiere tallet uden den
  underliggende høringsproces giver et hult mål, som ingen stoler på.
- **At antage, at et alternativ til BNP erstatter cost-benefit-vurdering** – det er diagnostiske
  indikatorer for hele økonomien, ikke beslutningsværktøjer for et enkelt program; brug
  [samfundsøkonomisk cost-benefit-analyse](../samfundsøkonomisk-cost-benefit-analyse/) til det.

## Kilder

- Stiglitz JE, Sen A, Fitoussi J-P. "Report by the Commission on the Measurement of Economic
  Performance and Social Progress." (2009) <https://ec.europa.eu/eurostat/documents/118025/118123/Fitoussi+Commission+report>
- GNH Centre Bhutan. <https://www.gnhcentre.bt/>
- Redefining Progress. "The Genuine Progress Indicator: A Tool for Sustainable Development."
- Nordhaus WD, Tobin J. "Is Growth Obsolete?" (1972), NBER.
