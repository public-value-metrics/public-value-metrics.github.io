# Omkostningseffektivitet i effektiv altruisme

Effektiv altruisme (EA) rangordner velgørende indsatser efter, hvor meget godt de gør – oftest udtrykt
som reddede liv eller vundet sundhed pr. brugt dollar – og styrer pengene hen til den indsats, der køber
mest godt på marginalen. GiveWell er feltets mest indflydelsesrige praktiker: organisationen
offentliggør eksplicitte, opdaterede skøn over omkostning pr. reddet liv og omkostning pr. resultat for
en kort liste af "topvelgørenheder" og anbefaler donorerne at give til den, der i øjeblikket har plads
til mere finansiering til den bedste pris.

## Hvorfor det er vigtigt

GiveWell angiver omkostningseffektivitet som det førende kriterium i sin offentliggjorte metode: den
leder efter evidensbaserede indsatser, skønner deres omkostningseffektivitet i en fælles enhed og
rangordner på tværs af helt uafhængige formål – myggenet mod malaria, tilskud af A-vitamin,
kontantoverførsler, betalinger som incitament til vaccination – langs den ene akse. Det er en direkte
overførsel af tænkningen bag QALY og DALY fra sundhedsøkonomien til filantropien: ligesom et
sundhedsvæsen spørger "hvor mange QALY'er pr. pund på marginalen", spørger GiveWell "hvor mange liv,
eller leveår, pr. dollar på marginalen" og behandler formålene som udskiftelige, når de først er
omregnet til den fælles enhed. Se [omkostningseffektivitetsanalyse i den offentlige sektor](../omkostningseffektivitetsanalyse-i-den-offentlige-sektor/)
for den offentlige fætter til denne tankegang.

Det mest citerede tal fra GiveWell handler om Against Malaria Foundation (AMF), som uddeler
insektmiddelbehandlede myggenet. I GiveWells offentliggjorte regneeksempel (baseret på
finansieringsdata fra 2020) finansierede omkring $4.500 nok net til at afværge ét dødsfald, efter at
der var taget højde for ufuldstændig brug af nettene, dødeligheden uden net og en korrektion for
fungibilitet – muligheden for, at AMF alligevel ville have fået en del af pengene fra andre donorer.
GiveWell siger udtrykkeligt, at tallet flytter sig over tid og på tværs af geografier, efterhånden som
malariaforekomst, netpriser og finansieringshuller ændrer sig, og at omkostningen ved at redde et liv
generelt forventes at stige over tid, efterhånden som de billigste muligheder bliver brugt først; det er
en illustration af metoden, ikke en fast pris.

## Matematikken

```
Omkostningseffektivitet = Indsatsens omkostning / Enheder af skabt gavn
                          (fx $ pr. reddet liv, $ pr. afværget DALY, $ pr. QALY)

GiveWells kæde for et program med myggenet, illustrativt:
  $ pr. købt og leveret net
    ÷ andel af nettene, der faktisk bruges
    ÷ beskyttede personer pr. net
    × årlig dødelighed uden net
    × reduktion i dødelighed, der kan tilskrives brugen af net (fra RCT-evidens)
    × års beskyttelse pr. net
    ÷ korrektion for fungibilitet (penge, der fortrænger andre donorers finansiering)
  = $ pr. reddet liv (fratrukket kontrafaktiske finansieringseffekter)
```

Kæden er vigtig, fordi hvert trin er et sted, hvor skøn over omkostningseffektivitet ofte går galt – se
faldgruberne nedenfor – og fordi den gør det eksplicit, at "omkostning pr. reddet liv" aldrig er en rå,
observeret pris; det er et modelleret skøn bygget af flere input, der hver især er usikre.

## Regneeksempel

To hypotetiske indsatser, begge evidensbaserede, konkurrerer om de samme marginale £100.000:

- **Myggenet (i stil med AMF)**: omkring $4.500 pr. reddet liv i GiveWells offentliggjorte
  regneeksempel baseret på data fra 2020, dvs. meget groft 20 reddede liv pr. £100.000 afhængigt af
  den anvendte valutakurs og det anvendte år.
- **Ormekursprogram**: ingen plausibel gevinst i dødelighed overhovedet, men stærk evidens for
  langsigtede indkomstgevinster af ormekur i barndommen; GiveWell værdisætter det i indkomstgevinst,
  ikke reddede liv, hvilket gør det svært at sammenligne direkte med myggenet uden en fælles enhed.
  GiveWell bruger en eksplicit ramme med "moralske vægte" til at omregne begge til én intern enhed til
  rangordningen.

EA-metodens disciplin er at tvinge denne sammenligning frem i lyset i stedet for at finansiere begge,
fordi begge "lyder gode". Se [socialt afkast af investeringer](../socialt-afkast-af-investeringer/) for den
tilsvarende tvangsmekanisme, som britiske socialøkonomiske virksomheder og lokale indkøbere bruger, og
som stiller det samme spørgsmål – hvad er det bedste afkast pr. pund – i et sprog af monetariseret
værdi i stedet for liv og DALY'er.

## Sammenhængen med softwareudvikling

Udviklere, der bygger donorplatforme, værktøjer til matchning af tilskud eller effektdashboards for
EA-orienterede bevillingsgivere (Open Philanthropy, GiveWell selv, platforme for effektiv velgørenhed som
Giving What We Can), skal repræsentere skøn over omkostningseffektivitet som intervaller med angivne
antagelser, ikke som enkelttal – den underliggende model har flere usikre input, der ganges sammen, og
at koge det ned til ét tal på et dashboard giver et forkert billede af den sikkerhed, GiveWell selv
angiver. Versionér hvert skøn efter udgivelsesdato; GiveWell reviderer sine tal, nogle gange betydeligt,
når der kommer ny RCT-evidens eller nye data om finansieringshuller, og en platform, der gemmer et
gammelt tal, bliver i stilhed forkert.

## Faldgruber

- **At behandle et skøn over omkostningseffektivitet som en fast pris.** Det er output fra en model med
  flere usikre input, der ganges sammen (brugsrater, dødelighed uden indsats, korrektion for
  fungibilitet); angiv dato og version.
- **At overse fungibilitet/fortrængning.** At finansiere en organisation, der alligevel ville have fået
  pengene fra en anden donor, køber mindre kontrafaktisk gavn, end overskriften antyder – se
  [additionalitet og dødvægt](../additionalitet-og-dødvægt/) og
  [fortrængning og tilskrivning](../fortrængning-og-tilskrivning/).
- **At sammenligne på tværs af uforenelige enheder uden omregning.** "Reddede liv" og "vundet indkomst"
  kan ikke sammenlignes direkte uden en eksplicit ramme med moralske vægte; at stille dem op side om side,
  som om de kunne, er en kategorifejl.
- **Tunnelsyn inden for ét formål.** At rangordne kun inden for ét formålsområde (fx kun velgørende
  organisationer inden for global sundhed) og kalde vinderen "den mest omkostningseffektive velgørende
  organisation" overdriver påstanden; GiveWells rangordning på tværs af formål er bevidst snæver (global
  sundhed og trivsel), ikke universel.

## Kilder

- GiveWell, "Our criteria." <https://www.givewell.org/how-we-work/our-criteria>
- GiveWell, "How Much Does It Cost to Save a Life?" (February 2024 version). <https://www.givewell.org/how-much-does-it-cost-to-save-a-life/february-2024-version>
- GiveWell, Against Malaria Foundation review. <https://www.givewell.org/charities/amf>
- Giving What We Can, on cost-effectiveness across causes. <https://www.givingwhatwecan.org/>
