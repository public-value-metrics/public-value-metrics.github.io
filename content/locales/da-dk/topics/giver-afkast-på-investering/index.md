# Giver-afkast på investering

Giver-afkast på investering er, hvad en specifik givers pund faktisk køber i resultater — ikke velgørenhedsorganisationens driftsrater, og ikke velgørenhedsorganisationens eget afkast på sit samlede budget. Det omrammer ROI fra organisationens perspektiv (hvor effektivt kører vi) til giverens perspektiv (hvad ændrer mit marginale bidrag), og de to tal behandles routinemæssigt, og forkert, som samme ting.

## Hvorfor det betyder noget

En velgørenhedsorganisations egen »ROI,« i det omfang frasen bruges overhovedet, beskriver normalt noget som [kostpris pr. modtager](../kostpris-pr-modtager/) eller [velgørenhedsorganisations overheadrate](../velgørenhedsorganisations-overheadrate/) — organisatoriske effektivitetsmålinger. En givers ROI er et helt andet spørgsmål: givet, at denne velgørenhedsorganisation allerede har anden indkomst, hvad tilføjer *denne* givers penge ved margin? Hvis en velgørenhedsorganisation ville levere samme program med eller uden en specifik £10.000-gave — fordi den har ample reserver, eller fordi en anden finansier ville have udfyldt gabet — er den gaves giver-ROI tæt på nul, uanset hvor god velgørenhedsorganisationens samlede overheadrate eller kostpris pr. resultat ser ud.

Dette er samme tilskrivnings-spørgsmål, der underbygger [value for money](../værdi-for-pengene/)-vurdering i britisk offentlig udgift og [tilskrivning og dødvægt](../additionalitet-og-dødvægt/) i programevaluering: skabt værdi er kun krediterbar til en finansier i det omfang, det ikke ville have sket alligevel. Store giver-rådgivede platforme og effektiv-givning-organisationer (Giving What We Can, GiveWell) bygger deres anbefalinger eksplicit omkring denne distinktion, og spørger ikke »er dette en god velgørenhedsorganisation,« men »har denne velgørenhedsorganisation uudfyldt plads til mere finansiering, sådan at min gave er tilskrivbar.«

## Beregningen

```
Giver-ROI ≠ velgørenhedsorganisationens driftseffektivitet

Giver-ROI  ≈  (resultat opnået med gaven) − (resultat, der
              ville have fundet sted uden den, dvs.
              kontrafaktualen)
            ─────────────────────────────────────────────
                         gavens størrelse

Nøgleinput:
  - Plads til mere finansiering (er velgørenhedsorganisationen
    finansieringsbegrænset ved margin?)
  - Funging (ville en anden giver have udfyldt gabet?)
  - Marginal kostpris-effektivitet ved det specifikke
    finansieringsniveau (kostpriser stiger ofte, da en
    intervention skalerer forbi sin letteste-at-nå-befolkning)
```

Se [effektiv altruisme kostpris-effektivitet](../effektiv-altruisme-kostpris-effektivitet/) for, hvordan GiveWell operationaliserer »plads til mere finansiering«-spørgsmålet, og [kontrafaktisk analyse](../kontrafaktisk-analyse/) for den generelle metode.

## Gennemregnet eksempel

En giver vælger mellem to £5.000-gaver:

- **Velgørenhedsorganisation C**: har et fuldt finansieret kerneprogram med £2 millioner i reserver og en venteliste af finansiere; den marginale £5.000 bliver sandsynligvis tilføjet til reserver eller en lavere-prioritet-aktivitet. Estimeret giver-tilskrivbart resultat: minimalt — pengene ændrer ikke obviously, hvad der sker.
- **Velgørenhedsorganisation D**: et lille, evidens-bakket program, der offentligt har angivet, det vil skulle afvise 200 mennesker næste kvartal uden en yderligere £50.000, og har rejst £42.000 af det. Den marginale £5.000 vil meget sandsynligt finansiere rigtig yderligere levering — lad os sige, 20 yderligere mennesker betjent, ved velgørenhedsorganisationens egen angivne kostpris pr. modtager på £250.

Samme gave-størrelse, samme giver, radikalt forskellig giver-ROI — ikke fordi Velgørenhedsorganisation C er en værre organisation (den kan have en bedre kostpris-pr.-resultat-figur samlet), men fordi dens marginale finansieringsgab allerede er lukket.

## Forbindelse til softwareudvikling

Giver-platforme og givning-anbefalings-redskaber viser alt for ofte kun organisation-niveau-effektivitetsmålinger (overheadrate, kostpris pr. modtager), fordi det er, hvad velgørenhedsorganisationer offentliggør i årsrapporter, og hvad er lettest at trække ind i en sammenligningstabel. At repræsentere giver-ROI ordentligt kræver et andet, sværere-at-source datapunkt: en velgørenhedsorganisations angivne aktuelle finansieringsgab eller »plads til mere finansiering,« hvilket ændrer sig gennem året og er sjældent struktureret data. Platforme, der ønsker at støtte genuint giver-ROI-ræsonnement, behøver enten en direkte feed fra finansieringsgab-offentliggørelser (som GiveWell vedligeholder manuelt for sine anbefalede velgørenhedsorganisationer) eller en eksplicit disclaimer, at en sammenligningstabel viser organisatorisk effektivitet, ikke giver-tilskrivbarhed. Se [velgørenhedsorganisations overheadrate](../velgørenhedsorganisations-overheadrate/) for målingen, giver-ROI oftest, og forkert, sammenblandes med.

## Faldgruber

- **At sammenblande velgørenhedsorganisations-effektivitet med giver-tilskrivbarhed.** En veldrevet, lav-overhead velgørenhedsorganisation kan stadig have en næsten-nul marginal giver-ROI, hvis den ikke er finansieringsbegrænset.
- **At ignorere funging.** Hvis en stor institutionel finansier ville have dækket gabet uanset, forskyder en individuel givers gave den finansiers penge snarere end at tilføje ny levering.
- **At antage lineær kostpris-effektivitet ved skala.** De letteste-at-nå modtagere betjenes ofte først; marginal kostpris pr. resultat stiger frekvent, da et program udvides, så ROI'en på det næste pund er ikke samme som ROI'en på det gennemsnitlige pund allerede brugt.
- **Intet angivet finansieringsgab.** En velgørenhedsorganisation eller platform, der ikke kan sige, hvad de næste £X ville finansiere, kan ikke støtte en genuin giver-ROI-påstand, kun en gennemsnit-kostpris-en.

## Kilder

- Giving What We Can, on funding gaps and cost-effectiveness in donation decisions. <https://www.givingwhatwecan.org/>
- GiveWell, »Our criteria« (room for more funding as an eksplicit criterion). <https://www.givewell.org/how-we-work/our-criteria>
- HM Treasury, the Green Book: appraisal and evaluation in central government. <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-governent>
