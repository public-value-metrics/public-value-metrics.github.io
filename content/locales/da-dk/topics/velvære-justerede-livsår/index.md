# Velvære-justerede-livsår (WELLBY)

En WELLBY er et yderligere point af livstilfredshed, på den standard 0-10-velvære-skala, for en person for et år. Det er den strukturelle analog til QALY brugt i sundhedsøkonomi — en enkelt enhed, der lader dig sammenligne interventioner, hvis resultater ikke har andet i fælles — men bygget på subjektivt velvære snarere end kliniske sundhedstilstande, og fastsat i HM Treasurys »Wellbeing guidance for appraisal: supplementary Green Book guidance« (2021).

## Hvorfor det betyder noget

Kostpris-fordel-vurdering behøver en fælles enhed for at sammenligne en ungdomsklub-bevilling mod et vejsikkerheds-skema mod en mentalsundheds-tjeneste, ingen af hvilke deler en resultatmåling. Sundhedsøkonomi løste dette for kliniske interventioner med QALY: et kvalitetsjusteret leveår, vægtet fra 0 (død) til 1 (fuld sundhed). HM Treasurys velvære-vejledning udvider samme logik til ikke-sundheds-offentlig-udgift, ved brug af ONS's harmoniserede liv-tilfredshed-spørgsmål (»Generelt, hvor tilfreds er du med dit liv i disse dage?«, besvaret 0-10) som resultatstigen i stedet for en sundhedstilstand-indeks. En WELLBY på 1 betyder en persons livstilfredshed, der stiger med et helt point for et år (eller, ækvivalent, ti menneskers tilfredshed, der stiger med 0,1 point hver for et år — WELLBY'er summer over en befolkning på den måde, QALY'er gør). HM Treasurys vejledning sætter en illustrativ monetær værdi pr. WELLBY (omkring £13.000, 2019/20-priser) udledt ved at forene subjektivt-velvære-data med andre tilgange til værdien af et leveår, og giver vurderere en måde at pengegøre resultater — ensomhedsreduktion, fællesskabskohæsion, grøn-areal-adgang — [velfærdsvurderings](../velfærdsvurdering/)-teknikker tidligere kun kunne beskrive, ikke sammenligne på fælles fodslag med sundheds- eller sikkerheds-udgift.

## Beregningen

```
WELLBY = Δ livstilfredshed (0-10-skala) × antal år, ændringen
        persisterer (summeret over alle påvirkede mennesker)

Pengegjortvelværefordel = WELLBY'er genereret × værdi pr.
                          WELLBY (HMT-referenceværdi)

cf. QALY = Δ sundhedstilstand-nytte (0-1-skala) × år levet i
          den tilstand
```

0-10-tilfredsheds-skalaen og 0-1-QALY-nytte-skalaen er ikke udskifteliege uden et konverteringsskridt; HM Treasurys vejledning diskuterer forening af de to, sådan at, for eksempel, en sundhedsintervention vurderet i QALY'er og en social intervention vurderet i WELLBY'er ikke stille dobbelttælles eller forbliver usammenlignelige inden for samme [Green Book-vurdering](../green-book-vurdering/).

## Gennemregnet eksempel

**Lokal myndigheds ensomhedstjeneste**: et venskabs-skema betjener 400 isolerede ældre indbyggere. Opfølgnings-undersøgelser viser gennemsnitlig livstilfredshed stiger fra 5,2 til 6,0 (en gevinst af 0,8 point), og effekten estimeres at persistere for 2 år, før den fader.

```
WELLBY'er = 400 mennesker × 0,8 point × 2 år = 640 WELLBY'er

Pengegjortværdi = 640 × £13.000 = £8.320.000
```

Mod en årlig program-kostpris på £300.000 (£600.000 over 2 år) er fordel-kostpris-forholdet groft 8.320.000 / 600.000 ≈ **13,9:1** — en figur, der nu kan sidde i samme vurderingstabel som et sundheds-skemas kostpris-pr.-QALY-afværget eller et transport-skemas rejsetid-besparelser.

**Velgørenhedsorganisation, mindre skala**: et fællesskabs-kunst-program når 50 deltagere med en målt tilfredsheds-gevinst af 0,3 point, varende 1 år.

```
WELLBY'er = 50 × 0,3 × 1 = 15 WELLBY'er
Pengegjortværdi = 15 × £13.000 = £195.000
```

## Forbindelse til softwareudvikling

- Enhver borgervendt tjeneste, der allerede indsamler et liv-tilfredshed- eller velvære-undersøgelses-item (mange lokal-myndighed- og sundheds-og-omsorgs-platforme gør, følgende ONS's fire standard-velvære-spørgsmål), kan beregne WELLBY'er direkte fra eksisterende datapipelines snarere end at bestille skræddersyet økonomisk evaluering for hver tjenesteændring.
- WELLBY'er giver ingeniørteams, der bygger for [Social Value Act](../loven-om-social-værdi/)-rapportering eller [socialt afkast på investering](../socialt-afkast-på-investering/), en nationalt standardiseret, HM-Treasury-godkendt nævner, der undgår proliferationen af skræddersyede »impact-scores,« der ikke kan sammenlignes over kontrakter eller leverandører.
- Fordi WELLBY'er er additive over mennesker og tid, komponerer de rent ind i den type befolkningsniveau-resultat-sporing brugt i [resultat-baseret-ansvarlighed](../resultat-baseret-ansvarlighed/)-systemer — et tjenestedashboard kan rapportere kumulative WELLBY'er genereret pr. kvartal på den måde, et sundhedssystem rapporterer QALY'er opnået.

## Faldgruber

- **At antage selvrapporterede tilfredsheds-gevinster er helt tilskrivbare interventionen.** Uden en kontrafaktual (sammenligningsgruppe eller før-/efter-design med kontroller) kan du ikke skille WELLBY-gevinsten fra generelle tendenser; se [kontrafaktisk analyse](../kontrafaktisk-analyse/).
- **At blande WELLBY'er og QALY'er i en total uden forening.** HM Treasurys vejledning er eksplicit, at de to bruger forskellige skalaer og forskellige underliggende teorier om værdi; at summere dem naivt dobbelttæller overlappende velfærd.
- **At bruge referenceværdien ukritisk.** £-pr.-WELLBY-figuren er et nationalt gennemsnits-estimat med rigtige usikkerheds-bånd; HM Treasury-vejledning anbefaler sensitivitets-analyse, ikke at behandle den som en fast vekselkurs.

## Kilder

- HM Treasury. »Wellbeing guidance for appraisal: supplementary Green Book guidance.« (2021)
  <https://www.gov.uk/government/publications/wellbeing-guidance-for-appraisal-supplementary-green-book-guidance>
- ONS. »Personal well-being user guidance« (the four standard wellbeing questions).
  <https://www.ons.gov.uk/peoplepopulationandcommunity/wellbeing>
- HM Treasury. »The Green Book: Central Government Guidance on Appraisal and Evaluation.«
