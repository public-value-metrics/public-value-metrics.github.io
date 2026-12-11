# Skyggepris

En skyggepris er en estimeret værdi tildelt et gode, en ressource, eller en eksternalitet, der ikke har nogen observerbar markedspris, eller hvis markedspris er fordrejet og ikke afspejler dens sande samfundsmæssige værdi. Statslig vurdering afhænger af et lille sæt officielle skyggepriser — kulstof, ikke-arbejdstid, arbejdsløs arbejdskraft — offentliggjort centralt, så hvert departement bruger samme tal.

## Hvorfor det betyder noget

Skyggepriser eksisterer, fordi [samfundsøkonomisk cost-benefit-analyse](../samfundsøkonomisk-cost-benefit-analyse/) ikke kan fungere uden en monetær værdi for hver kostpris og fordel, og flere af de mest konsekvensfulde — et ton kulstof udstødt, en times pendlertid, en times ellers arbejdsløs arbejdskraft — har ingen markedspris overhovedet, eller en markedspris, der fejlrepræsenterer deres sande samfundsmæssige kostpris. HM Treasury og Department for Energy Security and Net Zero offentliggør i fællesskab skyggeprisen på kulstof brugt over hele britisk statslig vurdering (<https://www.gov.uk/government/publications/valuing-greenhouse-gas-emissions-in-policy-appraisal>), udledt ikke fra nogen kulstofmarkedspris, men fra en mål-konsistent tilgang: kulstofværdien sættes til den marginale afhjælpningskostpris, der er nødvendig for at nå Storbritanniens lovfæstede kulstofbudgetter, hvilket er en fundamentalt anderledes logik end at observere, hvad kulstof faktisk handles for på EU eller UK Emissions Trading Scheme.

Skyggelønnen følger en lignende logik på arbejdskraftsiden. At beskæftige nogen, der ellers ville have været arbejdsløs, koster ikke samfundet deres fulde løn — en del af den løn er en overførsel fra opgivne ydelsesbetalinger og tabt fritids-/søgetid snarere end et nyt netto-træk på samfundets ressourcer — så Green Book-vejledning sætter en skyggepris under markedslønnen for arbejdskraft trukket fra arbejdsløshed, hvilket afspejler den sande alternativkostning af den arbejdskraft (se [alternativkostning i offentlige udgifter](../alternativkostning-i-offentlige-udgifter/)) snarere end dens markedspris.

## Beregningen

```
Skyggepris på kulstof (illustrativ struktur, aktuelle værdier
fra det officielle BEIS/DESNZ-kulstofværdiredskab — brug ikke
forældede tal):
  Handlet sektor-værdi: informeret af ETS-tilladelsesprisbaner
  Ikke-handlet sektor (mål-konsistent)-værdi: sat til den
    marginale afhjælpningskostpris nødvendig for at nå
    lovfæstede kulstofbudgetter, stigende over tid, når
    nemmere afhjælpningsmuligheder udtømmes
  Anvendt som: £/ton CO2e × ton udstødt eller afhjulpet af
    muligheden, diskonteret ved den samfundsmæssige
    diskonteringsrate for fremtidige år

Skyggelønnen (SWR):
  SWR = Markedsløn − (værdi af opgivet fritid/søgetid sparet
                      + værdi af velfærdsbetalinger ikke
                      længere betalt)
  Typisk udtrykt som en fraktion af markedslønnen (f.eks. SWR
    = 0,6 × markedsløn i et højarbejdsløshedsområde, i henhold
    til Green Book Annex A-vejledning om arbejdsmarkeder med
    reservekapacitet)
```

Begge tal er politiske konventioner sat centralt, ikke empiriske markedsobservationer — hele pointen med en skyggepris er at substituere for et manglende eller fordrejet marked, så en vurdering, der bruger en, skal citere den aktuelle officielle kilde snarere end at udlede sit eget tal, netop så hvert departements vurdering er sammenlignelig.

## Gennemregnet eksempel

**National regering**: en oversvømmelsesforsvarsprojektvurdering estimerer, at det undgår 400 ton CO2e-udstødning pr. år (gennem reduceret brug af nødudstyr og reduceret indlejret kulstof fra undgået genopbygning) over en 30-årig vurderingslivstid, sammenlignet mod en »gør minimum«-baseline.

```
Illustrativ skyggepris på kulstof: £280/ton CO2e (år 1,
  stigende over vurderingsperioden i henhold til den
  officielle ikke-handlede kulstofvaluesskema)
Kulstoffordel år 1 = 400 × £280 = £112.000
```

Fordi det officielle skema har kulstofværdien *stigende* over vurderingsperioden (afspejlende stramere kulstofbudgetter), skal analytikeren anvende den korrekte årspecifikke værdi for hvert år af det 30-årige flow, ikke en flad rate — at bruge år 1-værdien hele vejen igennem ville underdrive senere-års-fordele og fordreje rangeringen mod alternative oversvømmelsesforsvars-design med forskellige kulstofprofiler.

**Lokal myndighed**: en kommunes beskæftigelsesstøtteprogram for langtidsarbejdsløse borgere placerer 150 personer i job, der betaler £11/time. At værdisætte dette ved brug af den fulde markedsløn ville kreditere programmet med £11 × arbejdstimer som en samfundsmæssig fordel, men skyggelønstilgangen anerkender, at disse ikke var arbejdere trukket fra andre job — den sande alternativkostning af deres arbejdskraft før programmet var lav.

```
Markedsløn: £11,00/time
Skyggeløn (illustrativ, høj lokal arbejdsløshed): 0,6 ×
markedsløn = £6,60/time
Netto samfundsmæssig fordel tilskrivbar pr. arbejdstime ≈
£11,00 − £6,60 = £4,40/time
  (den "ekstra" værdi skabt ved at flytte genuint ledig
   arbejdskraft ind i produktion, i modsætning til lønnen
   selv, som stort set er en overførsel)
```

Dette er hvorfor vurderinger af beskæftigelsesprogrammer i højarbejdsløshedsområder kan vise en positiv netto samfundsmæssig værdi, selv når samme program, kørt i et fuldbeskæftigelsesområde, hvor forskudt arbejdskraft blot ville blive trukket fra andre job, ikke ville.

## Forbindelse til softwareudvikling

Skyggeprissætning rører sjældent softwarelevering direkte, men det betyder noget, hver gang en businesscase påstår en kulstof- eller samfundsmæssig fordel fra en IT-ændring — en datacenterkonsolidering, der påstår kulstofbesparelser, eller en papirløs-tjeneste, der påstår undgået udskrivnings- og postkulstof, skal bruge den aktuelle officielle skyggepris på kulstof snarere end et opfundet tal, og skal anvende det korrekte år-for-år-skema snarere end en flad rate, netop som med enhver anden Green Book-vurderingsinput. Se [samlede ejerskabsomkostninger i statslig IT](../samlet-ejerskabskostpris-i-statslig-it/) og [offentlig sektors cybersikkerhedsværdi](../statslig-cybersikkerhedsværdi/), som begge ofte behøver en skyggepris for en svær-at-pengegøre input (brudrisiko, nedetid) sammen med direkte kostprissatte elementer.

## Faldgruber

- **At bruge et forældet kulstof- eller løntal.** Begge værdier revideres periodisk af central vejledning; en vurdering bygget på et forkastet tal vil ikke overleve Treasury-granskning.
- **At anvende en flad skyggekulstofpris over en flerdekade-vurdering.** Det officielle skema stiger over tid; at bruge år 1's værdi hele vejen igennem fejlangiver profilen af fordele eller kostpriser.
- **At forveksle skyggelønnen med en rabat på arbejderens faktiske løn.** Skyggelønnen justerer *vurderingens* værdisætning af arbejdskraftinputtet, ikke lønnen, arbejderen faktisk betales — at sammenblande de to inviterer (fejlagtigt) at retfærdiggøre under-markedsløn.
- **At udlede en skræddersyet skyggepris i stedet for at bruge den officielle.** Skyggepriser er politiske konventioner netop, så vurderinger er sammenlignelige over departementer; et lokalt opfundet tal, hvor godt argumenteret det end er, bryder den sammenlignelighed.

## Kilder

- HM Treasury / Department for Energy Security and Net Zero. "Valuing greenhouse gas emissions in
  policy appraisal." <https://www.gov.uk/government/publications/valuing-greenhouse-gas-emissions-in-policy-appraisal>
- HM Treasury. »The Green Book: appraisal and evaluation in central government,« Annex A (shadow
  price of labour, non-work time values).
  <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- Little IMD, Mirrlees JA. »Project Appraisal and Planning for Developing Countries.« Heinemann,
  1974 (foundational shadow-pricing methodology).
