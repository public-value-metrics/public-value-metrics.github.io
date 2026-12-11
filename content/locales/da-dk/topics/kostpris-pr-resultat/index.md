# Kostpris pr. resultat

Kostpris pr. resultat er samlet programudgift delt med antallet af mennesker, der opnår en defineret, meningsfuld ændring i deres omstændigheder — ikke antallet, der blot modtog en tjeneste. Det er den skarpeste effektivitetsmåling en finansier eller leveringsteam kan bruge, fordi den tvinger et forudgående spørgsmål, de fleste velgørenhedsorganisationer undgår: hvad, nøjagtigt, tæller som succes?

## Hvorfor det betyder noget

En fødevarebank kan rapportere to meget forskellige tal fra samme års regnskaber. Kostpris pr. fødevarepakke uddelt kunne være £15. Kostpris pr. husholdning, der går videre til at opnå fødevaresikkerhed — ikke længere behøvende nødhjælp, verificeret ved et opfølgningspunkt — kunne være £340. Begge er sande. Kun en fortæller en finansier, om pengene virker. Gabet mellem dem er gabet mellem et output og et resultat: en pakke overdraget er et output; en husholdning ikke længere i krise er et resultat. Se [resultater versus output](../resultater-versus-output/).

Den britiske tredje sektor har tilbragt to decennier på at bygge infrastruktur for at tvinge denne distinktion. New Philanthropy Capitals »fire-søjle-tilgang« til velgørenhedseffektivitet spørger eksplicit organisationer om at angive deres resultater før deres output, og Inspiring Impact — det britiske finansier-bakkede impact-målingssamarbejde — offentliggør en Outcomes Matrix, mange finansieringsansøgninger nu kræver velgørenhedsorganisationer udfylder. Trussell Trusts årlige »State of Hunger«-forskningsprogram, kørt med Heriot-Watt University, eksisterer netop, fordi pakketællinger alene ikke siger noget om, om mennesker undflyr fødevareusikkerhed.

Kostpris pr. resultat betyder kun noget, når du har fastsat kontrafaktualen: et resultat opnået »alligevel« er ikke et resultat, programmet købte. Se [kontrafaktisk analyse](../kontrafaktisk-analyse/) og [forskydning og tilskrivning](../forskydning-og-tilskrivning/).

## Beregningen

```
Kostpris pr. resultat = samlet programkostpris / antal
                        modtagere, der opnår det definerede
                        resultat

hvor:
  Samletprogramkostpris = direkte leveringskostpris + fair
                          andel af overhead
  Defineret resultat     = en forhåndsspecificeret, målbar
                          tilstandsændring (f.eks.
                          "fødevaresikker ved 6-måneders-
                          opfølgning", ikke "modtog en
                          fødevarepakke")
```

Sammenlign mod [enhedskostprisdatabaser](../enhedskostprisdatabaser/) (f.eks. sektor-specifikke enhedskostprisbenchmark) for at bedømme, om en given kostpris pr. resultat er god, gennemsnitlig, eller dårlig relativt til sammenlignelige interventioner.

## Gennemregnet eksempel

**Fødevarebank, et år**:

- Samlet programkostpris: £450.000
- Pakker uddelt: 30.000
- Kostpris pr. pakke (en output-måling): £450.000 / 30.000 = **£15**

Velgørenhedsorganisationen kører også en seks-måneders-opfølgningsundersøgelse med en sample af husholdninger, og finder, at 35 % af husholdninger, der modtog tre eller flere pakker, rapporterer ikke længere at behøve nødhjælp og scorer over fødevaresikkerheds-tærsklen på et standard-fødevaresikkerheds-undersøgelsesmodul. Af 1.800 husholdninger, der modtager tre-plus pakker det år, opnår 630 det resultat.

```
Kostpris pr. resultat = £450.000 / 630 = £714 pr. husholdning
der opnår fødevaresikkerhed
```

Det £714-tal er det, en finansier, der sammenligner denne velgørenhedsorganisation til et kontant-overførsel-pilotprojekt eller en gældsrådgivningstjeneste, bør bruge — ikke £15. Hvis et sammenligneligt kontant-overførsel-program i samme region opnår fødevaresikkerhed ved £500 pr. husholdning, er fødevarebanken ikke obviously den mere effektive rute til samme resultat, selv om dens pr.-pakke-kostpris ser billig ud.

## Forbindelse til softwareudvikling

De fleste sagsstyringssystemer er bygget til at logge output, fordi output er, hvad der sker inde i transaktionen (en pakke overdrages, en formular indsendes). Resultater sker normalt senere, ofte uden for systemets normale indfangningsvindue, og kræver en bevidst designbeslutning: byg en opfølgningsmekanisme (en undersøgelsesudløser, en genkontakt-workflow, en datasammenkædnings-øvelse) som en førsteklasse-funktion, ikke en eftertanke boltet på for en årlig rapport. Ingeniører, der bygger tilskudsstyrings- eller sagsstyringsplatforme for sektoren, bør behandle »hvad er resultathændelsen, og hvordan observerer vi den« som et krav-spørgsmål spurgt, før datamodellen er fastsat — det er langt sværere at retrofitte et resultatfelt end en output-tæller. Se [resultater versus output](../resultater-versus-output/) og [logikmodel](../logikmodel/) for, hvordan man strukturerer den kravsamtale, og [kostpris pr. modtager](../kostpris-pr-modtager/) for den hurtigere, kruderere måling teams griber efter, når resultatsporing ikke er bygget endnu.

## Faldgruber

- **At rapportere output klædt som resultater.** »Mennesker nået« er ikke »mennesker hjulpet.« Hvis målingen kan produceres af en systemlog uden opfølgningskontakt, er det næsten helt sikkert et output.
- **Nævnermanipulation.** At snævre resultatbefolkningen til »de, der fuldførte programmet,« dropper stille de mennesker, der faldt fra — ofte de hårdeste sager — og inflaterer den tilsyneladende rate. Angiv nævneren som alle, der startede, ikke alle, der fuldførte.
- **Ingen kontrafaktual.** At tælle alle, der opnåede resultatet, inklusive de, der ville have alligevel, overvurderer, hvad programmet købte. Se [kontrafaktisk analyse](../kontrafaktisk-analyse/).
- **At sammenligne over inkompatible resultatdefinitioner.** »Fødevaresikker« målt ved et valideret undersøgelsesmodul er ikke sammenligneligt med »fødevaresikker« selvrapporteret i en tilfredshedsformular; en kostpris-pr.-resultat-ligatabel er kun ærlig, når resultatdefinitionerne matcher.

## Kilder

- New Philanthropy Capital (NPC), »Four Pillar Approach« to charity effectiveness. <https://www.thinknpc.org/resource-hub/four-pillar-approach/>
- Inspiring Impact, Outcomes Matrix and impact measurement resources. <https://inspiringimpact.org/>
- Trussell Trust and Heriot-Watt University, »State of Hunger« research programme. <https://www.trusselltrust.org/state-of-hunger/>
- GiveWell, »Our criteria« (cost-effectiveness as the leading criterion for charity recommendation). <https://www.givewell.org/how-we-work/our-criteria>
