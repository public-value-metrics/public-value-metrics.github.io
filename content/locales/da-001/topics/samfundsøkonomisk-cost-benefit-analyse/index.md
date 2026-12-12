# Samfundsøkonomisk cost-benefit-analyse (SCBA)

Samfundsøkonomisk cost-benefit-analyse omregner hver omkostning og gevinst ved en politik eller et program –
markedsomsatte og ikke-markedsomsatte – til en fælles pengeenhed, tilbagediskonterer fremtidige strømme til
nutidsværdi og modregner dem for at nå frem til ét tal: gør dette forslag samfundet bedre stillet, og hvor
meget?

## Hvorfor det er vigtigt

SCBA er standardmetoden for kvantitativ analyse i den økonomiske del af
[vurdering efter Green Book](../vurdering-efter-green-book/): HM Treasurys vejledning kræver, at forslag påviser en
positiv samfundsmæssig nettonutidsværdi (NPSV), hvor gevinsterne troværdigt kan værdisættes i penge, med
betalingsvilje som det grundlæggende værdisætningsprincip for ikke-markedsomsatte goder
(<https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>,
kapitel 5). Den disciplin, metoden håndhæver, er, at "samfundsøkonomisk" cost-benefit-analyse ikke er den
samme øvelse som en investeringsvurdering i den private sektor: den skal omfatte omkostninger og gevinster,
der rammer tredjeparter, som ikke er part i transaktionen (eksternaliteter), den skal bruge den
[samfundsmæssige diskonteringsrate](../samfundsmæssig-diskonteringsrate/) i stedet for en kommerciel kapitalomkostning,
og den bør anvende [fordelingsvægtning](../fordelingsvægtning/), hvor et pund betyder mere for en
fattigere husstand end for en rigere.

Hvor SCBA bryder sammen, er netop der, hvor kritikerne forventer det: goder uden en markedsanalogi – ren
luft, social sammenhængskraft, værdien af et reddet liv – skal værdisættes med metoder baseret på
[udtrykte præferencer](../værdisætning-ud-fra-udtrykte-præferencer/) eller [afslørede præferencer](../værdisætning-ud-fra-afslørede-præferencer/),
eller der skal konstrueres en [skyggepris](../skyggepriser/). Når værdisætningen er omstridt og ikke blot
vanskelig, anbefaler Green Book selv at falde tilbage på
[omkostningseffektivitetsanalyse](../omkostningseffektivitetsanalyse-i-den-offentlige-sektor/) eller
[multikriterieanalyse](../multikriterieanalyse/) i stedet for at tvinge et tal igennem, som
ingen tror på.

## Matematikken

```
NPSV = Σ [t=0 til T] (Gevinst_t − Omkostning_t) / (1 + r)^t

hvor:
  Gevinst_t    = alle værdisatte gevinster i år t, herunder ikke-markedsomsatte
                 goder værdisat via udtrykte/afslørede præferencer eller skyggepris
  Omkostning_t = alle værdisatte omkostninger i år t, herunder ressourcernes
                 alternativomkostning (se alternativomkostninger ved offentlige udgifter)
  r            = samfundsmæssig diskonteringsrate (HM Treasury fastsætter 3,5 %, faldende
                 til lavere rater efter år 30, jf. Green Book bilag A)
  T            = vurderingsperiode

Forhold mellem gevinst og omkostning (BCR) = Σ NV(Gevinster) / Σ NV(Omkostninger)
```

En BCR over 1 (eller en NPSV over nul) viser samfundsmæssig nettoværdi. Green Books kategorier for valuta
for pengene (som de bruges i vurderinger af transport og infrastruktur) navngiver BCR-intervaller: under
1,0 er dårlig valuta for pengene, 1,0–1,5 er lav, 1,5–2,0 er middel, 2,0–4,0 er høj, og over 4,0 er meget
høj. Følsomhedsanalyse – at beregne NPSV igen under pessimistiske og optimistiske antagelser – er
obligatorisk, ikke valgfri, fordi værdisatte ikke-markedsomsatte gevinster har brede usikkerhedsbånd.

## Regneeksempel

**Kommune**: en kommune vurderer en investering på £3 mio. i et nyt net af cykel- og gangstier over en
vurderingsperiode på 20 år med en diskonteringsrate på 3,5 %.

```
Omkostninger: £3 mio. i anlæg i år 0, £50.000/år til vedligeholdelse (år 1-20)
NV(vedligeholdelse) ≈ £50.000 × 14,2 (annuitetsfaktor for 20 år ved 3,5 %) ≈ £710.000
Samlet NV(omkostninger) ≈ £3,71 mio.

Gevinster (alle værdisat med offentliggjorte værdisætningsværktøjer fra DfT/WHO):
  Sundhedsgevinst fra mere fysisk aktivitet: £180.000/år
  Mindre sygefravær: £40.000/år
  Mindre trængsel (færre bilture): £60.000/år
  Samlet gevinststrøm: £280.000/år
NV(gevinster) ≈ £280.000 × 14,2 ≈ £3,98 mio.

NPSV = £3,98 mio. − £3,71 mio. = +£0,27 mio.
BCR = 3,98 / 3,71 = 1,07 → "lav" valuta for pengene
```

Projektet kommer over barren, men kun lige; en følsomhedskørsel med et 20 % lavere skøn over
sundhedsgevinsten (som afspejler den reelle usikkerhed i værdisætningen af fysisk aktivitet) vender BCR til
under 1,0, og netop derfor kræver Green Book, at følsomhedstabellen offentliggøres sammen med
overskriftstallet, ikke kun det centrale skøn.

**Velgørende organisation**: et program til forebyggelse af spædbørnsdødelighed, der koster £500.000 om
året, evalueres ved hjælp af værdien af et statistisk liv (VSL) – en skyggepris, ikke en observeret
markedspris – på omkring £2,1 mio. (HM Treasurys tal opdateret i 2023, som selv er udledt af undersøgelser af
udtrykte præferencer). At afværge ét spædbarnsdødsfald om året mod en omkostning på £500.000 giver en BCR
på 4,2, et godt stykke inde i "meget høj" valuta for pengene – men hele resultatet hviler på VSL-tallet, og
derfor skal enhver SCBA, der bruger VSL, oplyse det som en antagelse, ikke en kendsgerning.

## Sammenhængen med softwareudvikling

SCBA er den naturlige ramme for beslutninger om investering i platforme og infrastruktur i offentlig
software – at sammenligne en fælles identitetsplatform med ministeriers egne punktløsninger kræver fx, at
man værdisætter gevinster som lavere omkostninger til dobbelt onboarding, mindre svindel og hurtigere tid
til tjeneste, som ikke har nogen markedspris i sig selv. Udviklere, der bygger den underliggende tjeneste,
bør forvente, at programledere beder om input til analysen: enhedsomkostninger for transaktioner (se
[omkostning pr. transaktion](../omkostning-pr-transaktion/)), forventede mængder og omkostninger ved forringet
drift/nedetid. Den disciplin, det er vigtigst at tage med: tilbagediskontér fremtidige gevinster, navngiv
den kontrafaktiske baseline udtrykkeligt (se [kontrafaktisk analyse](../kontrafaktisk-analyse/)), og
præsentér aldrig et enkelt punktestimat uden dets følsomhedsinterval.

## Faldgruber

- **At tælle gevinster dobbelt.** At regne både "sparet tid" og "produktivitet vundet af den tid" som
  separate gevinstlinjer overdriver sagen; den sparede tid er gevinsten, og brugen af den længere nede i
  kæden er ikke en ekstra gevinst, medmindre det er dokumenteret uafhængigt.
- **At udelade fortrængte omkostninger.** Et projekt, der flytter trængsel fra én vej til en anden eller
  svindel fra én kanal til en anden, har ikke skabt den nettogevinst, som overskriftens NPSV antyder – se
  [fortrængning og tilskrivning](../fortrængning-og-tilskrivning/).
- **At bruge en privat diskonteringsrate.** At anvende en kommerciel kapitalomkostning (fx 8–10 %) i stedet
  for den samfundsmæssige diskonteringsrate undervurderer systematisk offentlige gevinster med lang
  horisont som sundheds- og miljøgevinster – se [samfundsmæssig diskonteringsrate](../samfundsmæssig-diskonteringsrate/).
- **At værdisætte det ubestridte og vifte det omstridte væk.** Hvis to tredjedele af et forslags gevinst er
  en sikkert værdisat effektiviseringsgevinst og en tredjedel en usikkert værdisat trivselsgevinst,
  blander overskriftens NPSV i stilhed et hårdt tal med et blødt; rapportér dem hver for sig.

## Kilder

- HM Treasury. "The Green Book: appraisal and evaluation in central government." 2022, Chapter 5.
  <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- HM Treasury. "Green Book supplementary guidance: value of a statistical life." 2023.
  <https://www.gov.uk/government/publications/green-book-supplementary-guidance-value-of-a-statistical-life>
- Department for Transport. "TAG unit A1.1: cost-benefit analysis." Transport Analysis Guidance.
  <https://www.gov.uk/guidance/transport-analysis-guidance-tag>
