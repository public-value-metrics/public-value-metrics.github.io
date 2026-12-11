# Offentlig tjenesteproduktivitet

Offentlig tjenesteproduktivitet måler, hvor effektivt offentlig udgift omdanner input (personale, kapital, varer og tjenester) til kvalitetsjusterede output, for tjenester — sundhed, uddannelse, politi, socialomsorg — der ikke har nogen markedspris og derfor intet indtægtstal at dele kostpriser ind i. UK Office for National Statistics har offentliggjort denne serie siden midten af 2000'erne, og den forbliver det mest metodologisk udviklede nationale forsøg på at besvare »bliver regeringen bedre eller værre til at omdanne penge til offentlige tjenester?«

## Hvorfor det betyder noget

I et marked er produktivitet (outputværdi) / (inputkostpris), og outputværdi er observerbar, fordi nogen betaler for det. En hofteoperation, en skoleplads, og en politipatrulje har ingen salgspris, så naivt kan du kun måle *input* (hvad blev brugt) — hvilket lokker kommentatorer til at behandle stigende offentlig udgift som automatisk dårligt, da mere input med flad overskriftsaktivitet ser ud som faldende produktivitet. ONS-metodologien, fastsat i dens »Sources and Methods«-publikationer for offentlig tjenesteproduktivitet, løser dette ved at konstruere et *output*-indeks fra aktivitetsvolumener (operationer udført, elever undervist, forbrydelser undersøgt) og derefter *kvalitetsjustere* det outputindeks — for sundhed, inkorporerende overlevelsesrater og ventetider; for uddannelse, inkorporerende opnåelse; for politi, inkorporerende resultater som sagsløsning — sådan at en tjeneste, der gør samme antal operationer, men opnår bedre overlevelsesrater, registrerer som mere produktiv, ikke blot som dyrere. Overskrifts-fundet, der gentager sig over ONS-udgivelser, er alvorligt for sektoren: britisk offentlig tjenesteproduktivitet faldt skarpt under COVID-19-pandemien og havde ved ONS's egne midt-2020'er-udgivelser stadig ikke genoprettet sig til 2019-niveauer i flere undersektorer inklusive sundhedsvæsen, selv da udgift steg — et gab, der omrammer »mere finansiering« og »mere produktivitet« som to helt separate spørgsmål.

## Beregningen

```
Outputindeks (volumen) = Σ (aktivitet_i × relativ
                         enhedskostprisvægt_i), basisår-
                         vægtet over alle tjenesteaktiviteter
                         (f.eks. hofteoperationer, grå-stær-
                         operationer, lægekonsultationer),
                         analog til et Laspeyres-/Paasche-
                         volumenindeks

Kvalitetsjustering     = outputindeks × kvalitetsjusterings-
                         faktor (f.eks. inkorporerende en
                         ændring i overlevelsesrater,
                         ventetider, opnåelse, eller recidiv
                         som en multiplikator på rå volumen)

Inputindeks            = Σ (arbejdstimer × arbejdskostprisvægt)
                         + (varer/tjenester kostpris,
                         deflateret) + (kapitalforbrug)

Samlet faktorproduktivitetsvækst = % ændring i kvalitets-
                                   justeret outputindeks −
                                   % ændring i inputindeks
```

## Gennemregnet eksempel

**Illustrativ NHS-akutsektor-produktivitetsberegning** (strukturen følger ONS-metodologien):

```
År 1: outputvolumenindeks = 100,0 (basisår), inputindeks =
      100,0 → produktivitetsindeks = 100,0

År 2: aktivitetsvolumen stiger 3,0% (flere operationer, flere
      aftaler) men gennemsnitlig ventetid forværres, hvilket
      anvender en kvalitetsjusterings-rabat på −1,0%
      Kvalitetsjusteret outputindeks = 100 × 1,030 × 0,990
      = 101,97

      Input stiger: personaleantal +4,0%, andre kostpriser
      (deflateret) +1,5%, vægtet inputindeks = 100 × 1,032
      = 103,2

Produktivitetsvækst = (101,97 / 100 − 1) − (103,2 / 100 − 1)
                     = 1,97% − 3,2% = −1,23 procentpoint

Tolkning: aktivitet steg, men input steg hurtigere og kvalitet
faldt en smule, så produktivitet — output pr. enhed input —
faldt, selv om "mere omsorg blev leveret."
```

Dette er netop det mønster ONS-udgivelser gentagne gange har rapporteret for dele af NHS post-pandemi: stigende udgift og stigende rå aktivitet eksisterende sammen med faldende målt produktivitet, når kvalitetsjustering og inputvækst begge tages i betragtning.

## Forbindelse til softwareudvikling

Offentlig tjenesteproduktivitet er befolkningsniveau-analogen til ingeniørproduktivitetsdebatter (storypoints leveret versus [DORA-målinger](../dora-målinger-for-offentlig-værdi/) versus [flowmålinger](../flowmålinger-i-statslig-levering/)): rå gennemstrømning uden en kvalitetsjustering er netop lige så misvisende på et hospital som »linjer kode leveret« er på et softwareteam. Teams, der bygger præstationsdatapipelines for departementer, bør behandle kvalitetsjustering som et førsteklasse, versioneret transformationsstadie, ikke en fodnote — fordi ONS's egen troværdighed afhænger af, den justering er transparent, reproducerbar, og revideret, når bedre kvalitetsdata ankommer (ONS reviderer tidligere års produktivitetsestimater, når underliggende kvalitetsdata — f.eks. overlevelsesrater — finaliseres, så et nedstrøms-system, der forbruger disse statistikker, skal håndtere bagdaterede revisioner, ikke blot tilføje nye perioder). Det skærer også direkte med [samlet ejerskabskostpris](../samlet-ejerskabskostpris-i-statslig-it/) og [AI-produktivitet i den offentlige sektor](../ai-produktivitet-i-den-offentlige-sektor/): et system, der øger rå aktivitetsvolumen uden at forbedre eller vedligeholde kvalitet, er ikke, på ONS's egen definition, en produktivitetsforbedring.

## Faldgruber

- **At behandle inputvækst som produktivitetsvækst.** Mere udgift finansierende mere personale producerer mere *aktivitet*, ikke mere *produktivitet*, med undtagelse af hvor output pr. enhed input også stiger — de to sammenblandes routinemæssigt i politisk kommentar.
- **At ignorere kvalitetsjustering helt.** Et outputindeks bygget kun fra rå aktivitetstællinger vil vise »produktivitetsgevinster« fra at gøre mere af noget lavereværdi eller laverekvalitet; ONS's kvalitetsjustering eksisterer specifikt for at fange dette.
- **At sammenligne produktivitetsindekser over undersektorer uden matchende metodologi-vintage.** Sundheds-, uddannelses-, og politi-produktivitet er hver bygget fra forskellige aktivitets- og kvalitetsdatakilder på forskellige revisionscykler — en naiv tvær-sektor-sammenligning sammenligner inkompatible instrumenter.
- **At læse et enkelt års produktivitetsfald som en permanent tendens.** Pandemi-æra- og post-pandemi-produktivitetstal har vist signifikant år-til-år-volatilitet, da kvalitetsdata (f.eks. ventelister, elektiv genopretning) selv flyttede sig; ONS advarer konsekvent mod overtolkning af enkelt-år-bevægelser.

## Kilder

- Office for National Statistics, »Public Service Productivity« series.
  <https://www.ons.gov.uk/economy/economicoutputandproductivity/publicservicesproductivity>
- Office for National Statistics, »Public Service Productivity: Total, UK — Sources and Methods.«
  <https://www.ons.gov.uk/economy/economicoutputandproductivity/publicservicesproductivity>
