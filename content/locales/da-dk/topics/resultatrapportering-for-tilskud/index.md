# Resultatrapportering for tilskud (IRIS+)

Resultatrapportering for tilskud er praksis, hvor tilskudsmodtagere rapporterer standardiserede,
sammenlignelige resultatmål tilbage til bevillingsgiverne – i modsætning til at hver bevillingsgiver
opfinder sin egen skræddersyede rapporteringsskabelon. IRIS+, som vedligeholdes af Global Impact
Investing Network (GIIN), er den mest udbredte standard af denne art: et katalog af foruddefinerede
sociale, miljømæssige og finansielle præstationsmål, som impact-investorer og i stigende grad
tilskudsgivende fonde kræver eller anbefaler, at modtagerne bruger.

## Hvorfor det er vigtigt

Før standardiseret rapportering bad hver fond modtagerne om et forskelligt sæt indikatorer i et
forskelligt format, og en mellemstor velgørende organisation med ti bevillingsgivere kunne have ti
parallelle rapporteringsprocesser kørende for overlappende arbejde – en veldokumenteret drivkraft bag den
rapporteringsbyrde, som standardisering af resultatrapportering for tilskud findes for at mindske. IRIS+
løser det ved at give bevillingsgivere og modtagere et fælles sprog: kernesæt af mål (Core Metrics Sets)
grupperet efter tema (fx billige boliger, adgang til ren energi, finansiel inklusion), hvor hvert mål er
defineret så præcist, at "skabte job" eller "betjente husstande" betyder det samme, uanset hvem der
rapporterer, og koblet til FN's verdensmål for bæredygtig udvikling, så en bevillingsgiver kan samle
data fra den enkelte modtager til en fortælling om verdensmålene på porteføljeniveau. GIIN oplyser, at
IRIS-målene bruges af omkring halvdelen af impact-investorerne og et stort flertal af de fondsforvaltere,
banker og udviklingsfinansieringsinstitutioner, der er aktive på feltet.

Standardiseringen har størst betydning, hvor den spiller sammen med
[resultater versus output](../resultater-versus-output/): IRIS+ skubber rapporteringen hen mod definerede
resultat- og effektmål i stedet for det, som en modtagers eksisterende sagsbehandlingssystem tilfældigvis
logger, hvilket præcis er det hul, som [omkostning pr. resultat](../omkostning-pr-resultat/) over for
[omkostning pr. modtager](../omkostning-pr-modtager/) beskriver.

## Matematikken

Resultatrapportering for tilskud er en ramme og en proces, ikke en formel:

```
1. Bevillingsgiveren vælger et kernesæt af mål, der passer til tilskuddets tema
   (fx IRIS+ "Financial Inclusion" eller "Sustainable Agriculture")
2. Hvert mål har en fast definition, enhed og beregningsmetode,
   offentliggjort af GIIN – ikke opfundet af den enkelte bevillingsgiver
3. Modtageren rapporterer efter de samme måldefinitioner til alle sine
   bevillingsgivere, der bruger standarden, og skærer dobbeltrapportering væk
4. Bevillingsgiveren samler modtagernes mål til rapportering på porteføljeniveau,
   sammenlignelig fra år til år og på tværs af modtagere, der bruger samme mål
```

Effektivitetsgevinsten er kombinatorisk: at standardisere N bevillingsgivere × M modtagere på ét fælles
sprog forvandler N×M skræddersyede rapporteringsrelationer til omkring N+M koblinger til én standard.

## Regneeksempel

**En modtager med tre bevillingsgivere, før standardisering**: rapporterer "betjente personer" til
bevillingsgiver 1 efter en definition baseret på antal personer, "nåede modtagere" til bevillingsgiver 2
efter en definition baseret på husstande og "berørte personer" til bevillingsgiver 3 efter en definition
baseret på forløb (så én person, der kommer to gange, tæller to gange). Tre rapporter, tre tal, ingen af
dem sammenlignelige, og ingen af dem sammenlignelige med en anden modtagers tal, selv inden for samme
bevillingsgivers portefølje.

**Samme modtager under IRIS+**: rapporterer efter et defineret IRIS+-mål for nåede personer sammen med et
defineret resultatmål fra det relevante kernesæt og bruger GIIN's offentliggjorte beregningsmetode for
begge. Alle tre bevillingsgivere modtager nu det samme tal, beregnet på samme måde, og kan sammenligne
denne modtagers omkostning pr. IRIS+-defineret enhed med andre modtagere i deres portefølje ved hjælp af
det identiske mål – i rapporteringsinfrastrukturens skala svarer det til at have en fælles
[database over enhedsomkostninger](../databaser-over-enhedsomkostninger/).

## Sammenhængen med softwareudvikling

Platforme til tilskudsforvaltning bør behandle IRIS+-målenes identifikatorer som en fremmednøgle, ikke
som fritekst: at gemme den offentliggjorte målkode sammen med modtagerens rapporterede værdi (i stedet for
et lokalt opfundet felt med navnet "modtagere") er det, der senere gør sammenlægning på tværs af
bevillingsgivere og porteføljer mulig uden et datarensningsprojekt. Hvor en platform skal understøtte
bevillingsgivere, der ikke har taget IRIS+ i brug, er det pragmatiske design at lade et lokalt mål
kobles til den nærmeste IRIS+-definition i stedet for at tvinge alle bevillingsgivere over på standarden
med det samme – sammenligneligheden forbedres gradvist, efterhånden som mere af grafen kobles til fælles
identifikatorer. Se søsteremnet [omkostning pr. resultat](../omkostning-pr-resultat/) for, hvad de rapporterede
tal bør bruges til at beregne, når de først er indsamlet.

## Faldgruber

- **At tro, at ibrugtagning af IRIS+ automatisk giver sammenlignelighed.** To modtagere kan begge
  rapportere efter samme IRIS+-mål og stadig ikke være sammenlignelige, hvis deres underliggende
  datakvalitet eller kontrafaktiske antagelser er forskellige; standarden fastlægger definitioner, ikke
  målingens stringens.
- **"IRIS-tilpassede" mål opfundet af bevillingsgiveren.** Et mål, der blot er inspireret af IRIS+'
  sprog, men ikke er den faktisk offentliggjorte definition, genindfører den fragmentering, standarden
  findes for at løse.
- **Rapporteringstræthed fra at vælge for meget.** At kræve, at en modtager rapporterer efter et helt
  kernesæt, når kun to eller tre mål er relevante for beslutningerne, genskaber byrdeproblemet i en
  standardiseret indpakning.
- **Slet intet resultatmål.** IRIS+ indeholder mange rene outputmål (fx antal betjente personer); at
  vælge kun dem og ingen af målene på resultatniveau giver rapportering formet som
  [omkostning pr. modtager](../omkostning-pr-modtager/) under en etiket om resultatrapportering.

## Kilder

- GIIN, IRIS+ system. <https://iris.thegiin.org/>
- GIIN, IRIS+ Catalog of Metrics. <https://iris.thegiin.org/metrics/>
- GIIN, About IRIS+. <https://iris.thegiin.org/about/>
