# Human Development Index (HDI)

HDI er FN's vigtigste alternativ til at rangordne lande efter indkomst alene: det kombinerer forventet
levetid, uddannelse og indkomst til ét tal mellem 0 og 1 ud fra den præmis – fremført af økonomen
Amartya Sen og udviklet for FN af Mahbub ul Haq – at udvikling handler om at udvide, hvad mennesker kan
gøre og være, ikke kun hvad de tjener. Det er blevet offentliggjort hvert år i FN's
Udviklingsprograms (UNDP) Human Development Report siden 1990.

## Hvorfor det er vigtigt

Før HDI blev "udvikling" næsten udelukkende målt ved BNI pr. indbygger, som intet siger om, hvorvidt
væksten når almindelige menneskers sundhed eller uddannelse. Sens kapabilitetstilgang gentænkte
udvikling som udvidelsen af reelle friheder, og ul Haq gjorde det til et indeks, som UNDP kunne
offentliggøre og rangordne alle lande efter. Det tvang regeringer, der var blevet rige på indkomst alene,
men havde forsømt sundhed eller skolegang, til at se en dårligere placering i øjnene, end deres BNP
antydede (olielandene ved Den Persiske Golf og nogle råvareøkonomier er standardeksemplerne). HDI's
tredelte struktur er også den direkte metodiske forfader til
[Multidimensional Poverty Index](../multidimensional-poverty-index/): begge nægter at lade én dimension
købe et underskud i en anden tilbage ved at bruge et geometrisk i stedet for et aritmetisk gennemsnit.
UNDP offentliggør fulde tekniske noter og de underliggende data for hver udgave
(<https://hdr.undp.org/data-center/human-development-index>), som er den kanoniske kilde for alle, der
bygger videre på indekset i stedet for at udlede det på ny.

## Matematikken

```
Indeks for forventet levetid (LEI)  = (LE − 20) / (85 − 20)

Indeks for gennemsnitlige skoleår   = gennemsnitligt antal skoleår / 15
Indeks for forventede skoleår       = forventet antal skoleår / 18
Uddannelsesindeks (EI)              = (Indeks for gns. skoleår + Indeks for forv. skoleår) / 2

Indkomstindeks (II)                 = (ln(BNI pr. indbygger) − ln(100)) / (ln(75000) − ln(100))

HDI = (LEI × EI × II) ^ (1/3)     [geometrisk gennemsnit af de tre delindeks]
```

Det geometriske gennemsnit er bevidst: fordi det ganger i stedet for at tage gennemsnit, kan en meget
høj score i én dimension ikke fuldt ud opveje en meget lav score i en anden – et design, som UNDP
indførte i 2010 netop for at straffe ubalance, og som erstattede den tidligere formel med aritmetisk
gennemsnit.

## Regneeksempel

**Mellemindkomstland**: forventet levetid 72 år, gennemsnitligt 8 skoleår, forventet 13 skoleår, BNI pr.
indbygger $12.000.

```
LEI = (72 − 20) / (85 − 20)              = 52 / 65   = 0,800
MYSI = 8 / 15                                        = 0,533
EYSI = 13 / 18                                       = 0,722
EI = (0,533 + 0,722) / 2                             = 0,628
II = (ln(12000) − ln(100)) / (ln(75000) − ln(100))
   = (9,393 − 4,605) / (11,225 − 4,605)
   = 4,788 / 6,620                                   = 0,723

HDI = (0,800 × 0,628 × 0,723) ^ (1/3)
    = (0,363) ^ (1/3)                                ≈ 0,713
```

En HDI på 0,713 ligger i UNDP's bånd for "høj menneskelig udvikling" (0,700–0,799); "meget høj" begynder
ved 0,800. Læg mærke til, hvor følsomt resultatet er over for det svageste delindeks: hvis det
gennemsnitlige antal skoleår var 4 i stedet for 8 (MYSI = 0,267, EI = 0,494), falder HDI til
(0,800 × 0,494 × 0,723)^(1/3) ≈ 0,639 – et helt bånd ned – selv om intet andet ændrede sig.

## Sammenhængen med softwareudvikling

- Mønstret med geometrisk gennemsnit kan genbruges direkte til enhver sammensat score for en tjeneste
  eller et produkt, hvor én stærk dimension ikke må dække over en kritisk svag – fx ved at kombinere
  scorer for tilgængelighed, ydeevne og pålidelighed for en offentlig digital tjeneste ved
  multiplikation i stedet for vægtet gennemsnit, så en tjeneste, der er hurtig, men utilgængelig, ikke
  kan score "god".
- HDI's logaritmiske transformation af indkomst (aftagende marginalværdi af et ekstra pund) er samme
  logik som bag [fordelingsvægtning](../fordelingsvægtning/) i vurderinger: $1.000 ekstra betyder
  langt mere for en fattig husstand end for en rig, og at behandle begge lineært prissætter effekten
  forkert.
- Ethvert dashboard, der viser én samlet score for "digital inklusion" eller "borgerresultater", bør
  dokumentere sin sammenlægningsformel lige så eksplicit, som UNDP's tekniske noter gør – se
  [nøgletal i den offentlige sektor](../nøgletal-i-den-offentlige-sektor/) og [scorecard for offentlig værdi](../scorecard-for-offentlig-værdi/).

## Faldgruber

- **At tage gennemsnit i stedet for at bruge det geometriske gennemsnit** – et aritmetisk gennemsnit
  lader høj indkomst skjule dårlig sundhed eller uddannelse fuldstændigt; hele pointen med
  metodeændringen i 2010 var at stoppe den substitution.
- **At sammenligne HDI fra år til år, som om det var inflationskorrigeret BNP** – UNDP omlægger med
  mellemrum indekset (nye minimums- og maksimumsgrænser, reviderede lofter for skolegang), så en ændret
  placering kan afspejle en metodeopdatering, ikke en reel forskydning; tjek altid, hvilken udgave af
  Human Development Report et tal stammer fra.
- **At behandle HDI som et fattigdomsmål** – det er et nationalt gennemsnit og siger intet om fordelingen
  inden for et land; brug til det formål [Multidimensional Poverty Index](../multidimensional-poverty-index/)
  eller UNDP's separate ulighedsjusterede HDI (Inequality-adjusted HDI).

## Kilder

- UNDP. "Human Development Index (HDI)" technical notes and data.
  <https://hdr.undp.org/data-center/human-development-index>
- UNDP. Human Development Report 1990 (indekset blev introduceret her).
- Sen A. "Development as Freedom." Oxford University Press, 1999.
