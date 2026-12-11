# Tilskudsresultatrapportering (IRIS+)

Tilskudsresultatrapportering er praksissen for, at tilskudsmodtagere rapporterer standardiserede, sammenlignelige resultatmålinger tilbage til finansiere — i modsætning til, at hver finansier opfinder sin egen skræddersyede rapporteringsskabelon. IRIS+, vedligeholdt af Global Impact Investing Network (GIIN), er den mest bredt adopterede sådan standard: et katalog af forhåndsdefinerede sociale, miljømæssige, og finansielle præstationsmålinger, impact-investorer og, i stigende grad, bevillings-gørende fonde kræver eller anbefaler tilskudsmodtagere bruger.

## Hvorfor det betyder noget

Før standardiseret rapportering spurgte hver fond tilskudsmodtagere om et forskelligt sæt indikatorer i et forskelligt format, og en mellemstor velgørenhedsorganisation med ti finansiere kunne køre ti parallelle rapporteringsprocesser for overlappende arbejde — en veldokumenteret driver af rapporteringsbyrden, tilskudsresultat-standardisering eksisterer for at reducere. IRIS+ adresserer dette ved at give finansiere og tilskudsmodtagere et delt vokabular: kerne-målingssæt grupperet efter tema (f.eks. prisbilligt boligvæsen, ren energi-adgang, finansiel inklusion), hver måling defineret præcist nok, at »job skabt« eller »husholdninger betjent« betyder samme ting, uanset hvem rapporterer det, og tilpasset til FN's Sustainabledevelopmentgoals, så en finansier kan rulle tilskudsmodtager-niveau-data op til en portefølje-niveau-SDG-narrativ. GIIN rapporterer, at IRIS-målinger bruges af groft halvdelen af impact-investorer og det store meste af fondsforvaltere, banker, og udviklingsfinans-institutioner aktive i feltet.

Standardiseringen betyder mest noget, hvor den interagerer med [resultater versus output](../resultater-versus-output/): IRIS+ skubber rapportering mod definerede resultat- og impact-målinger snarere end, hvad en tilskudsmodtagers eksisterende sagsstyringssystem tilfældigvis logger, hvilket er netop gabet [kostpris pr. resultat](../kostpris-pr-resultat/) versus [kostpris pr. modtager](../kostpris-pr-modtager/) beskriver.

## Beregningen

Tilskudsresultatrapportering er en ramme og proces, ikke en formel:

```
1. Finansier vælger et kerne-målingssæt relevant for tilskud-
   dets tema (f.eks. IRIS+ "Financial Inclusion" eller
   "Sustainable Agriculture")
2. Hver måling har en fast definition, enhed, og beregnings-
   metode offentliggjort af GIIN — ikke opfundet pr. finansier
3. Tilskudsmodtager rapporterer mod samme målingsdefinitioner
   over alle sine finansiere ved brug af den standard, hvilket
   skærer dupliceret rapporteringsindsats
4. Finansier aggregerer tilskudsmodtager-niveau-målinger til
   portefølje-niveau-rapportering, sammenlignelig år over år og
   over tilskudsmodtagere ved brug af samme måling
```

Effektivitetsgevinsten er kombinatorisk: at standardisere N finansiere × M tilskudsmodtagere til et delt vokabular omdanner N×M skræddersyede rapporteringsrelationer til groft N+M kortlægninger mod en standard.

## Gennemregnet eksempel

**En tilskudsmodtager med tre finansiere, før standardisering**: rapporterer »mennesker betjent« til Finansier 1 ved brug af en hovedtælling-definition, »modtagere nået« til Finansier 2 ved brug af en husholdnings-definition, og »individer påvirket« til Finansier 3 ved brug af en tjeneste-episode-definition (sådan at en person, der besøger to gange, tæller to gange). Tre rapporter, tre tal, ingen sammenlignelige, og ingen sammenlignelige med en anden tilskudsmodtagers tal selv inden for samme finansiers portefølje.

**Samme tilskudsmodtager under IRIS+**: rapporterer mod en defineret IRIS+-individer-nået-måling sammen med en defineret resultatmåling fra det relevante kerne-målingssæt, ved brug af GIINs offentliggjorte beregningsmetodologi for begge. Alle tre finansiere modtager nu samme tal, beregnet på samme måde, og kan sammenligne denne tilskudsmodtagers kostpris pr. IRIS+-defineret enhed mod andre tilskudsmodtagere i deres portefølje ved brug af den identiske måling — ækvivalenten, ved rapporterings-infrastruktur-skala, af at have en delt [enhedskostprisdatabase](../enhedskostprisdatabaser/).

## Forbindelse til softwareudvikling

Tilskudsstyringsplatforme bør behandle IRIS+-målingsidentifikatorer som en fremmednøgle, ikke fritekst: at lagre den offentliggjorte målingskode sammen med en tilskudsmodtagers rapporterede værdi (snarere end et lokalt opfundet felt navngivet »modtagere«) er, hvad gør tvær-finansier- og tvær-portefølje-aggregering muligt senere uden et datarensningsprojekt. Hvor en platform skal støtte finansiere, der ikke har adopteret IRIS+, er det pragmatiske design at lade en lokal måling blive kortlagt til den nærmeste IRIS+-definition snarere end at tvinge hver finansier på standarden øjeblikkeligt — sammenlignelighed forbedres inkrementelt, da mere af grafen kortlægges på delte identifikatorer. Se søsteremnet [kostpris pr. resultat](../kostpris-pr-resultat/) for, hvad de rapporterede tal bør bruges til at beregne, når indsamlet.

## Faldgruber

- **At behandle IRIS+-adoption som automatisk sammenlignelighed.** To tilskudsmodtagere kan begge rapportere mod samme IRIS+-måling og stadig ikke være sammenlignelige, hvis deres underliggende datakvalitet eller kontrafaktuelle antagelser differerer; standarden fikser definitioner, ikke målingsstringens.
- **Finansier-opfundne »IRIS-tilpassede« målinger.** En måling, der blot er inspireret af IRIS+-sprog men ikke den faktiske offentliggjorte definition, genindfører fragmenteringen, standarden eksisterer for at løse.
- **Rapporteringsudmattelse fra overselektion.** At kræve, en tilskudsmodtager rapporterer mod et helt kerne-målingssæt, når kun to eller tre målinger er beslutningsrelevante, genskaber byrdeproblemet i en standardiseret indpakning.
- **Ingen resultatmåling overhovedet.** IRIS+ inkluderer mange rene output-målinger (f.eks. tællinger af mennesker betjent); at vælge kun de, og ingen af resultat-tier-målingerne, producerer [kostpris-pr.-modtager](../kostpris-pr-modtager/)-formet rapportering under et resultat-rapporterings-mærke.

## Kilder

- GIIN, IRIS+ system. <https://iris.thegiin.org/>
- GIIN, IRIS+ Catalog of Metrics. <https://iris.thegiin.org/metrics/>
- GIIN, About IRIS+. <https://iris.thegiin.org/about/>
