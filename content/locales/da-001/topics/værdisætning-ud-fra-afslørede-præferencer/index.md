# Værdisætning ud fra afslørede præferencer

Metoder med afslørede præferencer (revealed preference) udleder værdien af et ikke-markedsomsat gode fra
observerbar adfærd på et beslægtet marked i stedet for at spørge folk direkte. Hedonisk prissætning og
rejseomkostningsmetoden er de to arbejdsheste: begge tager udgangspunkt i en reel transaktion og regner sig
tilbage til en implicit pris for det, der aldrig blev solgt direkte.

## Hvorfor det er vigtigt

Hvor metoder med [udtrykte præferencer](../værdisætning-ud-fra-udtrykte-præferencer/) stiller et hypotetisk spørgsmål,
observerer metoder med afslørede præferencer, hvad folk faktisk betalte for, hvilket Green Book under
ellers lige vilkår behandler som generelt mere troværdig evidens, fordi det ikke er udsat for hypotetisk
bias – deltagerne i en hedonisk undersøgelse af huspriser har reelt betalt det tillæg eller fradrag, der
måles (<https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>,
bilag 2). Hedonisk prissætning opdeler en markedspris – typisk huspriser – i implicitte priser for hver af
godets egenskaber, så analytikere fx kan isolere det pristillæg, husstande faktisk betaler for at bo et
mere stille sted eller med bedre luftkvalitet, statistisk kontrolleret for alle andre egenskaber, der også
påvirker husprisen (størrelse, beliggenhed, skoledistrikt). Rejseomkostningsmetoden gør det tilsvarende
for rekreative steder uden entré: den tid og de penge, folk bruger på at rejse til et sted, afslører en
nedre grænse for, hvad stedet er værd for dem, fordi ingen påtager sig en omkostning, der overstiger, hvad
besøget er værd for dem.

Begge metoder har en strukturel begrænsning: de kan kun værdisætte det, der er indlejret i en eksisterende
markedstransaktion. Støj nær en landingsbane viser sig i huspriserne, fordi folk, der går op i støj,
sorterer sig over i mere stille boliger; eksistensværdien af en art, som ingen besøger eller bor i nærheden
af, viser sig slet ikke i nogen transaktion, hvilket netop er det hul, metoder med
[udtrykte præferencer](../værdisætning-ud-fra-udtrykte-præferencer/) findes for at udfylde.

## Matematikken

```
Hedonisk prissætning:
  Huspris = f(bygningens egenskaber, beliggenhedens egenskaber,
              den miljøegenskab, man er interesseret i, ...)
  Estimeres ved regression; koefficienten for miljøegenskaben
  (når alt andet holdes konstant) er dens implicitte pris.

  Implicit pris for egenskaben X = ∂(Huspris) / ∂X

Rejseomkostningsmetoden:
  Besøgsrate (besøg pr. indbygger fra zone i) = f(rejseomkostning fra zone i,
              alternative steder, socioøkonomiske kontrolvariable)
  Estimér en efterspørgselskurve for besøg som funktion af rejseomkostningen.
  Forbrugeroverskud = arealet under den estimerede efterspørgselskurve
                    = stedets værdi for de besøgende
```

Begge metoder kræver et statistisk sundt sæt af kontrolvariable – udelades en forstyrrende egenskab
(hedonisk) eller et nærliggende alternativt sted (rejseomkostning), skævvrides den implicitte pris i en
retning, der ikke altid er oplagt på forhånd, og derfor kræver Green Book bilag 2, at
regressionsspecifikationen og kontrolvariablene rapporteres, ikke kun den overordnede koefficient.

## Regneeksempel

**Staten**: Green Books egen metode til skyggeprisen på kulstof bygger delvis på hedonisk evidens, men et
enklere illustrativt tilfælde er flystøj. En hedonisk undersøgelse, der regresserer salgspriser for huse i
et område under en indflyvningsrute mod afstandsvægtet støjbelastning, kontrolleret for størrelse, alder og
skoledistrikt, finder, at hver stigning på 1 decibel i den gennemsnitlige støjbelastning hænger sammen med
et fald i husprisen på 0,5 %. For et typisk hus til £280.000 i det berørte område:

```
Implicit pris pr. decibel = £280.000 × 0,5 % = £1.400 pr. husstand
Husstande berørt af en stigning på 3 dB fra en ny landingsbane = 18.000
Samlet implicit omkostning ved den øgede støj = £1.400 × 3 × 18.000 = £75,6 mio.
```

Det er en kapitaliseret engangsomkostning (indlejret i husprisen), og vurderingen skal passe på ikke at
tælle den dobbelt sammen med en separat skønnet årlig strøm af omkostninger ved støjgener.

**Velgørende organisation**: en miljøorganisation bruger rejseomkostningsmetoden til at værdisætte et
naturreservat med gratis adgang. Spørgeskemadata om de besøgendes postnumre giver en gennemsnitlig
rejseomkostning tur-retur (tiden værdisat til Green Books anbefalede værdi for fritid plus brændstof) på
£14 pr. besøg, med 40.000 besøg om året. Den estimerede efterspørgselskurve – besøgsrater, der falder, når
rejseomkostningen fra en zone stiger – indebærer et forbrugeroverskud pr. besøg ud over de faktisk brugte
£14 på omkring £9.

```
Samlet årlig værdi = 40.000 besøg × (£14 brugt + £9 forbrugeroverskud)
                   = 40.000 × £23 ≈ £920.000/år
```

Det overgår langt reservatets indtægt fra entré på nul og giver organisationens bestyrelse et forsvarligt
tal for stedets rekreative værdi, når den argumenterer over for bevillingsgivere.

## Sammenhængen med softwareudvikling

Tænkning i afslørede præferencer dukker oftere op i produktanalyse i den offentlige sektor, end praktikerne
er klar over: brugsdata fra en gratis offentlig digital tjeneste er i sig selv evidens for værdi baseret på
afslørede præferencer (hyppighed, sessionslængde og – mest sigende – mønstre med gentaget brug kontra
engangsbrug kan analyseres på samme måde, som en rejseomkostningsmodel behandler besøgshyppighed mod
afstand). Hvor en tjeneste har reelle alternativer (en papirkanal, en telefonlinje), kan den "omkostning",
borgerne påtager sig ved at bruge den digitale kanal i stedet (tid, data, en enhed), skønnes og
sammenlignes med brugen, hvilket direkte genspejler rejseomkostningslogikken. Se
[standarden for digitale tjenester](../standarden-for-digitale-tjenester/) og
[værdien af åbne data](../værdien-af-åbne-data/), som står over for præcis dette værdisætningsproblem for et
gode uden direkte markedspris.

## Faldgruber

- **Bias fra udeladte variable i hedoniske modeller.** At udelade en korreleret egenskab
  (skolekvalitet, der hænger sammen med både huspris og den miljøvariabel, man interesserer sig for)
  skævvrider skønnet over den implicitte pris; specifikationen skal rapporteres og granskes, ikke kun
  resultatet.
- **At overse alternative steder i rejseomkostningsundersøgelser.** En besøgendes afslørede værdi for et
  sted undervurderes, hvis der findes et nærmere alternativ, som der ikke kontrolleres for – vedkommende
  kommer måske primært, fordi det er gratis, ikke fordi stedet er enestående værdifuldt.
- **At anvende afslørede præferencer på et gode helt uden genklang på et marked.** Eksistensværdi,
  optionsværdi og arveværdi viser sig ikke i nogen transaktion og kan ikke genfindes med hedoniske
  metoder eller rejseomkostningsmetoden – det hul hører til
  [værdisætning ud fra udtrykte præferencer](../værdisætning-ud-fra-udtrykte-præferencer/).
- **At forveksle kapitaliseret værdi (engangsværdi) med en årlig strøm.** Hedoniske effekter på huspriser
  er typisk kapitaliserede engangsværdier; at behandle dem som en årlig gevinststrøm puster vurderingen op.

## Kilder

- HM Treasury. "The Green Book," Annex 2: valuing non-market impacts.
  <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- Department for Transport / Civil Aviation Authority. Aircraft noise valuation studies used in
  airport appraisal. <https://www.gov.uk/guidance/aviation-noise>
- Rosen S. "Hedonic Prices and Implicit Markets: Product Differentiation in Pure Competition."
  Journal of Political Economy, 1974.
- Clawson M, Knetsch JL. "Economics of Outdoor Recreation." Johns Hopkins University Press, 1966
  (rejseomkostningsmetodens oprindelse).
