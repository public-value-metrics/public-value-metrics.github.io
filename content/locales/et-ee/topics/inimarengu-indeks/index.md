# Inimarengu indeks (HDI)

HDI on ÜRO peamine alternatiiv riikide järjestamisele ainult sissetuleku järgi: see ühendab oodatava eluea, hariduse ja sissetuleku üheks arvuks vahemikus 0 kuni 1, lähtudes eeldusest — mida põhjendas majandusteadlane Amartya Sen ja mille töötas ÜRO jaoks välja Mahbub ul Haq —, et areng tähendab inimeste võimaluste laiendamist teha ja olla, mitte ainult seda, mida nad teenivad. Seda on alates 1990. aastast avaldatud igal aastal ÜRO Arenguprogrammi (UNDP) inimarengu aruandes.

## Miks see on oluline

Enne HDI-d mõõdeti „arengut“ peaaegu täielikult rahvamajanduse koguprodukti järgi elaniku kohta, mis ei ütle midagi selle kohta, kas kasv jõuab tavaliste inimeste tervise või hariduseni. Seni võimekuse lähenemine (capability approach) raamis arengu ümber tegelike vabaduste laienemiseks, ja ul Haq muutis selle avaldatavaks indeksiks, mille järgi UNDP sai järjestada iga riigi, sundides valitsusi, kes rikastusid ainult sissetuleku kaudu, kuid jätsid tervise või koolihariduse unarusse, silmitsi seisma halvema kohaga, kui nende SKP viitas (Pärsia lahe naftariigid ja mõned kaevandusmajandused on tavapärased näited). HDI kolmeosaline struktuur on ka [mitmemõõtmelise vaesusindeksi](../mitmemõõtmeline-vaesusindeks/) otsene metodoloogiline eellane: mõlemad keelduvad laskmast ühel mõõtmel teise puudujääki tagasi osta, kasutades aritmeetilise asemel geomeetrilist keskmist. UNDP avaldab iga väljaande kohta täielikud tehnilised märkused ja alusandmed (<https://hdr.undp.org/data-center/human-development-index>), mis on kanooniline allikas kõigile, kes indeksile tuginevad, selle asemel et seda uuesti tuletada.

## Arvutus

```
Oodatava eluea indeks (LEI)        = (LE − 20) / (85 − 20)

Keskmise kooliaastate arvu indeks  = keskmine kooliaastate arv / 15
Oodatava kooliaastate arvu indeks  = oodatav kooliaastate arv / 18
Haridusindeks (EI)                 = (keskmise aastate indeks + oodatava aastate indeks) / 2

Sissetulekuindeks (II)             = (ln(RKT elaniku kohta) − ln(100)) / (ln(75000) − ln(100))

HDI = (LEI × EI × II) ^ (1/3)     [kolme alamindeksi geomeetriline keskmine]
```

Geomeetriline keskmine on teadlik valik: kuna see korrutab, mitte ei keskmista, ei saa väga kõrge skoor ühes mõõtmes täielikult tasakaalustada väga madalat skoori teises — disain, mille UNDP võttis kasutusele 2010. aastal just tasakaalutuse karistamiseks, asendades varasema aritmeetilise keskmise valemi.

## Läbitöötatud näide

**Keskmise sissetulekuga riik**: oodatav eluiga 72 aastat, keskmine kooliaastate arv 8, oodatav kooliaastate arv 13, rahvamajanduse kogutulu (RKT) elaniku kohta $12 000.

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

HDI 0,713 kuulub UNDP „kõrge inimarengu“ vahemikku (0,700–0,799); „väga kõrge“ algab 0,800-st. Pange tähele, kui tundlik on tulemus kõige nõrgema alamindeksi suhtes: kui keskmine kooliaastate arv oleks 8 asemel 4 (MYSI = 0,267, EI = 0,494), langeb HDI väärtuseni (0,800 × 0,494 × 0,723)^(1/3) ≈ 0,639 — terve vahemiku võrra allapoole —, kuigi midagi muud ei muutunud.

## Seos tarkvaraarendusega

- Geomeetrilise keskmise mustrit saab otse taaskasutada iga liitteenuse või tootehinde puhul, kus te ei taha, et üks tugev mõõde kataks kriitiliselt nõrga — näiteks avaliku digiteenuse ligipääsetavuse, jõudluse ja töökindluse hinnete korrutuslik ühendamine kaalutud keskmise asemel, nii et kiire, kuid ligipääsmatu teenus ei saaks hinnet „hea“.
- HDI sissetuleku logaritmiline teisendus (lisanaela kahanev piirväärtus) on sama loogika, mis on hindamises aluseks [jaotuslikule kaalumisele](../jaotuslik-kaalumine/): lisa $1000 tähendab vaesele leibkonnale palju rohkem kui rikkale, ja mõlema lineaarne käsitlemine hinnastab mõju valesti.
- Iga töölaud, mis raporteerib ühte segatud „digitaalse kaasatuse“ või „kodanike tulemuste“ hinnet, peaks dokumenteerima oma koondamisvalemi sama selgesõnaliselt nagu UNDP tehnilised märkused — vt [avaliku sektori KPI-d](../avaliku-sektori-kpi-d/) ja [avaliku väärtuse tulemuskaart](../avaliku-väärtuse-tulemuskaart/).

## Lõksud

- **Keskmistamine geomeetrilise keskmise asemel** — aritmeetiline keskmine laseb kõrgel sissetulekul kehva tervise või hariduse täielikult varjata; kogu 2010. aasta metoodikamuudatuse mõte oli see asendamine peatada.
- **HDI võrdlemine aastast aastasse, nagu oleks see inflatsiooniga korrigeeritud SKP** — UNDP muudab indeksi alust perioodiliselt (uued miinimum- ja maksimumpiirid, muudetud koolihariduse ülempiirid), nii et koha muutus võib peegeldada metoodika uuendust, mitte tegelikku nihet; kontrollige alati, millisest inimarengu aruande väljaandest arv pärineb.
- **HDI käsitlemine vaesuse mõõdikuna** — see on riigi keskmine ega ütle midagi riigisisese jaotuse kohta; selleks kasutage [mitmemõõtmelist vaesusindeksit](../mitmemõõtmeline-vaesusindeks/) või UNDP eraldi ebavõrdsusega korrigeeritud HDI-d.

## Allikad

- UNDP. "Human Development Index (HDI)" technical notes and data.
  <https://hdr.undp.org/data-center/human-development-index>
- UNDP. Human Development Report 1990 (indeksi kasutuselevõtt).
- Sen A. "Development as Freedom." Oxford University Press, 1999.
