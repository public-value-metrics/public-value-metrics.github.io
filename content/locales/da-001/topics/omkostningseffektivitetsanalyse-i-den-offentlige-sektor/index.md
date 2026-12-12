# Omkostningseffektivitetsanalyse i den offentlige sektor

Omkostningseffektivitetsanalyse (cost-effectiveness analysis, CEA) sammenligner omkostningerne ved
alternative måder at nå det *samme* resultat på, udtrykt i naturlige enheder – omkostning pr. hjemløs,
der får en bolig, pr. elev, der løftes op på det forventede niveau, pr. ton reduceret CO2 – uden at
omregne selve resultatet til penge.

## Hvorfor det er vigtigt

Green Book behandler CEA som reservemetoden, når kravet i [samfundsøkonomisk cost-benefit-analyse](../samfundsøkonomisk-cost-benefit-analyse/)
om at sætte kroner og øre på hver gevinst ikke bare bliver svært, men uærligt – hvor en troværdig pris
på resultatet ville kræve antagelser, som ingen reelt har
(<https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>,
kapitel 5 om vurdering af muligheder, hvor resultaterne ikke umiddelbart kan værdisættes i penge). CEA er
den metode, der er lånt mest direkte fra sundhedsøkonomien – den er strukturelt identisk med den måde,
NICE sammenligner behandlinger på ud fra omkostning pr. kvalitetsjusteret leveår – men anvendt på
offentlige programmer uden for sundhed: uddannelsesindsatser pr. resultatpoint pr. elev,
boligprogrammer pr. husstand, der undgår hjemløshed, beskæftigelsesprogrammer pr. varigt job.

Grunden til, at CEA har sin plads ved siden af samfundsøkonomisk cost-benefit-analyse i stedet for at
blive opslugt af den, er, at hvis man tvinger en pengeværdi ned over visse resultater, får man et tal,
der er præcist nok til at virke autoritativt og omstridt nok til at være værdiløst i en offentlig
debat. At sætte en pris på "et barn, der læser på det forventede niveau", indbyder præcis til den slags
indvendinger, der får en business case til at køre af sporet i et parlamentsudvalg. CEA undgår
diskussionen ved at nægte at tage den: den rangordner mulighederne efter omkostning pr. enhed af *selve
resultatet* og overlader den separate politiske vurdering af, om resultatet overhovedet er værd at gå
efter, til den strategiske del af business casen.

## Matematikken

```
Omkostningseffektivitetsforhold (gennemsnit) = Samlet omkostning / Samlet antal opnåede resultatenheder

Inkrementelt omkostningseffektivitetsforhold (ICER), mulighed A sammenlignet med mulighed B:
ICER = (Omkostning_A − Omkostning_B) / (Resultat_A − Resultat_B)

Fremgangsmåde:
1. Fastlæg resultatenheden og målemetoden for alle de muligheder, der sammenlignes.
2. Opgør omkostningerne for alle muligheder på samme grundlag (se vurdering efter
   Green Book, den finansielle del) over samme tidshorisont.
3. Frasortér dominerede muligheder: enhver mulighed, der koster mere pr. enhed end et
   billigere alternativ med samme eller bedre resultat, udgår.
4. Rangordn de resterende muligheder efter det inkrementelle, ikke det gennemsnitlige,
   omkostningseffektivitetsforhold.
```

CEA kan ikke i sig selv sige, om et program overhovedet er værd at finansiere – kun hvilken af flere
tilgange til samme mål der er billigst pr. enhed. At afgøre, om selve målet er udgiften værd, kræver
enten, at man vender tilbage til samfundsøkonomisk cost-benefit-analyse (hvis der findes en troværdig
værdisætning), eller en politisk/strategisk vurdering uden for matematikken. Hvor resultaterne reelt
ikke kan koges ned til én enhed – fordi et program skaber flere resultater, der betyder noget på hver
sin måde – så brug i stedet [multikriterieanalyse](../multikriterieanalyse/).

## Regneeksempel

**Kommune**: en kommune sammenligner tre tilgange til at mindske gadehjemløshed, hver opgjort over ét år
mod resultatet "personer, der er flyttet i stabil bolig i mindst 6 måneder":

```
Mulighed                          Omkostning  Opnåede resultater  Gns. forhold
Housing First (intensiv)          £900.000    60                  £15.000/resultat
Herberg + støtte til udflytning   £600.000    50                  £12.000/resultat
Opsøgende arbejde + privat udlejning £350.000 20                  £17.500/resultat

ICER, Herberg mod Opsøgende:       (600k−350k)/(50−20) = £8.333 pr. ekstra resultat
ICER, Housing First mod Herberg:   (900k−600k)/(60−50) = £30.000 pr. ekstra resultat
```

Opsøgende arbejde er domineret af Herberg på gennemsnitsomkostning, men det *inkrementelle* skridt fra
Opsøgende til Herberg koster kun £8.333 pr. ekstra person, der får bolig – billigt sammenlignet med
skridtet til Housing First, som koster £30.000 for hver ekstra person ud over det, Herberg opnår. En
kommune med et stramt budget, der vil skalere op, bør udvide Herberg før Housing First, selv om Housing
First ser bedre ud på sit eget gennemsnitsforhold.

**Staten**: et program for indhentning i læsning sammenlignes på tværs af tre leveringsmodeller ud fra
"omkostning pr. elev, der når det forventede læseniveau for alderen": eneundervisning (£1.800 pr. elev),
undervisning i små grupper (£700 pr. elev) og en ren digital indsats (£150 pr. elev, men kun 40 % af
resultatraten for undervisning i små grupper pr. tilmeldt elev, når der er korrigeret for faldende
engagement). Korrigeret for faktisk gennemførelse koster den rene digitale indsats £375 pr. elev, der
når niveauet – stadig den billigste. Men CEA kan ikke sige, om det mindre absolutte antal elever, der
får hjælp af den digitale indsats, hvis den leveres med samme budget som små grupper, er en acceptabel
afvejning mod at nå færre elever i større dybde; det er en fordelingsmæssig vurdering, som CEA giver
tilbage til beslutningstagerne.

## Sammenhængen med softwareudvikling

CEA er den rette ramme, når udviklingsteams vurderer leveringsmåder for det *samme* resultat i en
tjeneste – omkostning pr. korrekt verificeret identitet på tværs af tre leverandører af
identitetsverifikation, omkostning pr. korrekt visiteret sag på tværs af to design for automatisering af
sagsbehandling, omkostning pr. udbedret tilgængelighedsfejl med interne kræfter mod indkøbt udbedring.
Den disciplin, den bringer direkte med sig: definér resultatenheden, før omkostningerne sammenlignes
(ikke "lukkede sager" – et output – men "brugerbehov, der faktisk blev løst"), og beregn altid det
inkrementelle forhold mellem det kørende system og en foreslået afløser, ikke hvert systems
gennemsnitsomkostning isoleret. Se [resultater versus output](../resultater-versus-output/) og
[omkostning pr. resultat](../omkostning-pr-resultat/).

## Faldgruber

- **At sammenligne gennemsnitlige i stedet for inkrementelle forhold ved beslutning om udvidelse.** Som
  eksemplet med gadehjemløshed viser, er den mulighed, der har det bedste gennemsnitsforhold, ikke altid
  den billigste næste resultatenhed at købe.
- **At vælge en resultatenhed, der i virkeligheden er et output.** "Foretagne henvisninger" eller
  "leverede sessioner" måler aktivitet, ikke det resultat, programmet findes for at skabe; CEA på output
  giver et tal, der ser sikkert ud, men besvarer det forkerte spørgsmål.
- **At sammenligne på tværs af reelt forskellige resultater.** CEA er kun gyldig, når alle muligheder
  sigter mod det samme resultat målt på samme måde; at sammenligne "omkostning pr. hjemløs, der får
  bolig" med "omkostning pr. ung, der forlader anbringelse og har et stabilt lejemål" kræver et
  generisk resultatmål eller [multikriterieanalyse](../multikriterieanalyse/), ikke CEA.
- **At overse resultaternes holdbarhed.** En billigere mulighed, hvis resultater ikke holder (en elev,
  der falder tilbage, når indsatsen slutter), er ikke reelt mere omkostningseffektiv, når den måles over
  en sammenlignelig horisont; brug samme opfølgningsperiode for de muligheder, der sammenlignes.

## Kilder

- HM Treasury. "The Green Book: appraisal and evaluation in central government." 2022, Chapter 5.
  <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- National Institute for Health and Care Excellence. "Developing NICE guidelines: the manual" –
  den metode til omkostningseffektivitet, som denne offentlige tilpasning låner fra.
  <https://www.nice.org.uk/process/pmg20>
- What Works Centre for Homelessness Impact. Cost-effectiveness evidence on homelessness
  interventions. <https://whatworks-homelessness.org.uk/>
