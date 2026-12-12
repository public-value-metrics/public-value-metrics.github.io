# Omkostning pr. resultat

Omkostning pr. resultat er programmets samlede udgifter divideret med antallet af personer, der opnår en
defineret, meningsfuld ændring i deres situation – ikke antallet, der blot har modtaget en ydelse. Det er
det skarpeste effektivitetsmål, en bevillingsgiver eller et leveranceteam kan bruge, fordi det tvinger et
forudgående spørgsmål frem, som de fleste velgørende organisationer undgår: hvad tæller præcis som succes?

## Hvorfor det er vigtigt

En fødevarebank kan opgive to vidt forskellige tal fra samme års regnskab. Omkostningen pr. udleveret
madpakke kan være £15. Omkostningen pr. husstand, der efterfølgende opnår fødevaresikkerhed – ikke
længere har brug for akut fødevarehjælp, verificeret ved en opfølgning – kan være £340. Begge er sande.
Kun det ene fortæller en bevillingsgiver, om pengene virker. Afstanden mellem dem er afstanden mellem et
output og et resultat: en udleveret madpakke er et output; en husstand, der ikke længere er i krise, er
et resultat. Se [resultater versus output](../resultater-versus-output/).

Den britiske tredje sektor har brugt to årtier på at bygge en infrastruktur, der tvinger denne skelnen
frem. New Philanthropy Capitals "four pillar approach" til velgørende organisationers effektivitet beder
udtrykkeligt organisationerne om at angive deres resultater før deres output, og Inspiring Impact – det
britiske samarbejde om effektmåling, som bakkes op af bevillingsgivere – udgiver en Outcomes Matrix,
som mange tilskudsansøgninger nu kræver udfyldt. Trussell Trusts årlige forskningsprogram "State of
Hunger", som drives sammen med Heriot-Watt University, findes netop fordi optællinger af madpakker
alene intet siger om, hvorvidt folk slipper ud af fødevareusikkerhed.

Omkostning pr. resultat giver først mening, når man har fastlagt det kontrafaktiske scenarie: et
resultat, der ville være opnået "alligevel", er ikke et resultat, programmet har købt. Se
[kontrafaktisk analyse](../kontrafaktisk-analyse/) og
[fortrængning og tilskrivning](../fortrængning-og-tilskrivning/).

## Matematikken

```
Omkostning pr. resultat = Programmets samlede omkostning / Antal modtagere, der opnår det definerede resultat

hvor:
  Programmets samlede omkostning = direkte leveringsomkostning + rimelig andel af fællesomkostninger
  Defineret resultat             = en forudfastlagt, målbar tilstandsændring
                                    (fx "fødevaresikker ved opfølgning efter 6 måneder",
                                    ikke "modtog en madpakke")
```

Sammenlign med [databaser over enhedsomkostninger](../databaser-over-enhedsomkostninger/) (fx sektorspecifikke
benchmarks for enhedsomkostninger) for at vurdere, om en given omkostning pr. resultat er god,
gennemsnitlig eller dårlig sammenlignet med lignende indsatser.

## Regneeksempel

**Fødevarebank, ét år**:

- Programmets samlede omkostning: £450.000
- Udleverede madpakker: 30.000
- Omkostning pr. madpakke (et outputmål): £450.000 / 30.000 = **£15**

Organisationen gennemfører også en opfølgende undersøgelse efter seks måneder blandt en stikprøve af
husstande og finder, at 35 % af de husstande, der modtog tre eller flere madpakker, oplyser, at de ikke
længere har brug for akut fødevarehjælp, og scorer over tærsklen for fødevaresikkerhed i et
standardiseret spørgeskemamodul om fødevaresikkerhed. Af 1.800 husstande, der modtog tre eller flere
madpakker det år, opnår 630 dette resultat.

```
Omkostning pr. resultat = £450.000 / 630 = £714 pr. husstand, der opnår fødevaresikkerhed
```

Tallet £714 er det, en bevillingsgiver bør bruge, når organisationen sammenlignes med et pilotprojekt med
kontantoverførsler eller en gældsrådgivningstjeneste – ikke £15. Hvis et sammenligneligt program med
kontantoverførsler i samme region opnår fødevaresikkerhed for £500 pr. husstand, er fødevarebanken ikke
oplagt den mest effektive vej til samme resultat, selv om dens omkostning pr. madpakke ser billig ud.

## Sammenhængen med softwareudvikling

De fleste sagsbehandlingssystemer er bygget til at registrere output, fordi output er det, der sker inde
i transaktionen (en madpakke udleveres, en formular indsendes). Resultater sker som regel senere, ofte
uden for systemets normale registreringsvindue, og kræver en bevidst designbeslutning: byg en
opfølgningsmekanisme (en udløser for en spørgeskemaundersøgelse, et forløb for genkontakt, en
datasamkøring) som en førsteklasses funktion, ikke en eftertanke, der skrues på til en årsrapport.
Udviklere, der bygger platforme til tilskudsforvaltning eller sagsbehandling for sektoren, bør behandle
"hvad er resultathændelsen, og hvordan observerer vi den" som et kravspørgsmål, der stilles, før
datamodellen ligger fast – det er langt sværere at eftermontere et resultatfelt end en outputtæller. Se
[resultater versus output](../resultater-versus-output/) og [logikmodel](../logikmodel/) for, hvordan den
samtale om krav kan struktureres, og [omkostning pr. modtager](../omkostning-pr-modtager/) for det
hurtigere, grovere mål, teams griber efter, når resultatopfølgningen endnu ikke er bygget.

## Faldgruber

- **At rapportere output forklædt som resultater.** "Antal nåede personer" er ikke "antal hjulpne
  personer". Hvis målet kan frembringes af en systemlog uden opfølgende kontakt, er det næsten med
  sikkerhed et output.
- **Manipulation af nævneren.** At indsnævre resultatgruppen til "dem, der gennemførte programmet",
  fjerner i stilhed dem, der faldt fra – ofte de sværeste sager – og puster den tilsyneladende rate op.
  Angiv nævneren som alle, der startede, ikke alle, der blev færdige.
- **Intet kontrafaktisk scenarie.** At tælle alle, der opnåede resultatet, også dem, der ville have gjort
  det alligevel, overdriver, hvad programmet har købt. Se [kontrafaktisk analyse](../kontrafaktisk-analyse/).
- **At sammenligne på tværs af uforenelige resultatdefinitioner.** "Fødevaresikker" målt med et
  valideret spørgeskemamodul kan ikke sammenlignes med "fødevaresikker" selvrapporteret i en
  tilfredshedsformular; en rangliste over omkostning pr. resultat er kun ærlig, når
  resultatdefinitionerne stemmer overens.

## Kilder

- New Philanthropy Capital (NPC), "Four Pillar Approach" to charity effectiveness. <https://www.thinknpc.org/resource-hub/four-pillar-approach/>
- Inspiring Impact, Outcomes Matrix and impact measurement resources. <https://inspiringimpact.org/>
- Trussell Trust and Heriot-Watt University, "State of Hunger" research programme. <https://www.trusselltrust.org/state-of-hunger/>
- GiveWell, "Our criteria" (omkostningseffektivitet som det førende kriterium for anbefaling af velgørende organisationer). <https://www.givewell.org/how-we-work/our-criteria>
