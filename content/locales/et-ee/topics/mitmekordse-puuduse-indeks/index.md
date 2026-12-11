# Mitmekordse puuduse indeks (IMD)

IMD on Inglismaa väikepiirkondade suhtelise puuduse ametlik mõõdik, mis järjestab kõik riigi 32 844 alumise kihi statistilist väikeala (Lower-layer Super Output Area, LSOA, igaühes umbes 1500 elanikku) kohast 1 (suurim puudus) kuni kohani 32 844 (väikseim puudus). Seda avaldab praegune Ministry of Housing, Communities and Local Government (MHCLG, varem MHCLG/DCLG), viimati Inglismaa puuduseindeksite 2019 (English Indices of Deprivation 2019) nime all, ja see suunab otse keskvalitsuse rahastust, rahvatervise prioriteete ja kümnete kohalike skeemide abikõlblikkust.

## Miks see on oluline

Puudus ei ole üks asi — naabruskond võib olla sissetulekult vaene, kuid turvaline, või piisava sissetulekuga, kuid kannatada halbade terviseväljundite ja kehvade eluasemete all. IMD eelkäijad (mis ulatuvad tagasi 1970. aastate Department of the Environmenti puudusenäitajateni) arenesid tänaseks seitsme valdkonnaga mudeliks just seepärast, et ühe näitaja järgi sihtimine (näiteks ainult töötuse määr) jättis rutiinselt kahe silma vahele piirkonnad, mis kannatasid puuduse all muul viisil. IMD 2019 ühendab sissetuleku, tööhõive, hariduse, tervise, kuritegevuse, eluaseme ja teenuste kättesaadavuse takistused ning elukeskkonna üheks LSOA koondjärjestuseks; iga valdkond on ehitatud oma näitajate korvist ja kaalutud MHCLG metoodika järgi. Kuna see toimib väikeala (LSOA), mitte kohaliku omavalitsuse tasandil, paljastab see puudusetaskud muidu jõukate piirkondade sees — põhjus, miks NHS England, haridusministeeriumi õpilastoetus (pupil premium) ja kümned kohalike omavalitsuste rahastamisvalemid tuginevad tegelikult IMD-le, mitte kohaliku omavalitsuse keskmisele sissetulekule. Tarkvara, mis määrab Inglismaal abikõlblikkust, prioritiseerib teavitustööd või raporteerib mõju piirkondade kaupa, peaks käsitlema IMD detsiili või järjestust esmaklassilise sisendina, mitte järelmõttena — ja kui programm sihib teadlikult kõige vähekindlustatumaid piirkondi, peaks selle hindamine rakendama sellele sihtimisele vastavat [jaotuslikku kaalumist](../jaotuslik-kaalumine/), selle asemel et väärtustada kasu naela samamoodi, olenemata sellest, kuhu see langeb.

## Arvutus

```
7 valdkonda, kaalutud:
  Sissetulek                                22,5 %
  Tööhõive                                  22,5 %
  Haridus, oskused ja koolitus              13,5 %
  Tervisepuudus ja puue                     13,5 %
  Kuritegevus                                9,3 %
  Eluaseme ja teenuste kättesaadavuse takistused  9,3 %
  Elukeskkond                                9,3 %

Iga valdkonna skoor: näitajad standardiseeritakse (järjestatakse ja
teisendatakse normaaljaotuse suunas) ning ühendatakse eksponentsiaalse
teisendusega, nii et suur puudus ühes näitajas ei saa valdkonna sees
täielikult tasakaalustuda väikese puudusega teistes.

IMD koondskoor (LSOA) = Σ (valdkonna skoor × valdkonna kaal)
LSOA-de järjestamine koondskoori järgi → 1 (suurim puudus) kuni 32 844 (väikseim puudus)
Detsiilid: järjekoht ÷ 3284 (ligikaudu), detsiil 1 = suurima puudusega 10 % LSOA-dest
```

## Läbitöötatud näide

**LSOA koondskoor** illustratiivsete standardiseeritud valdkonnaskooridega (0 = puudusesignaal puudub, suurem = suurem puudus):

```
Sissetulek           0,35 × 0,225 = 0,07875
Tööhõive             0,30 × 0,225 = 0,06750
Haridus              0,20 × 0,135 = 0,02700
Tervis               0,15 × 0,135 = 0,02025
Kuritegevus          0,10 × 0,093 = 0,00930
Eluaseme takistused  0,05 × 0,093 = 0,00465
Elukeskkond          0,08 × 0,093 = 0,00744

Koondskoor = 0,07875 + 0,06750 + 0,02700 + 0,02025
           + 0,00930 + 0,00465 + 0,00744  = 0,21489
```

Seejärel järjestatakse see koondskoor kõigi 32 844 LSOA skooride suhtes. Kui see paigutab LSOA järjekohale 2950, kuulub see detsiili 1 (2950 ÷ 3284 ≈ 0,9 ehk Inglismaa suurima puudusega 10 % naabruskondade hulka) — mis on paljude rahastamisvalemite jaoks lävi, mis avab abikõlblikkuse, olenemata sellest, kuidas ümbritsev kohalik omavalitsus keskmiselt skoorib.

## Seos tarkvaraarendusega

- Iga teenus, mis geokodeerib kasutajad postiindeksi või LSOA tasemele, saab ühendada avaldatud IMD otsingutabeli (MHCLG tasuta, versioonitud CSV) ja lisada puuduse detsiili kovariaadina — teavitustöö sihtimiseks, menetluskoormuse prioritiseerimiseks või tulemuste raporteerimiseks puuduse vahemike kaupa, kogumata uusi isikuandmeid.
- IMD detsiil on avalike digiteenuste standardne võrdsuse kontroll: teenuse kasutuselevõtu, väljalangevuse või rahulolu ristisjaotus IMD detsiili järgi toob esile ligipääsulüngad, mida koondmõõdik peidab — vt [digitaalne kaasatus](../digitaalne-kaasatus/) ja [kodanike rahulolu mõõdikud](../kodanike-rahulolu-mõõdikud/).
- Kuna IMD järjestus on suhteline (see jagab alati Inglismaa peale fikseeritud järjekohtade hulga), ei saa see näidata, kas puudus riigis ajas suureneb või väheneb — ainult seda, kus piirkonnad selles väljaandes üksteise suhtes paiknevad; ärge ehitage absoluutse trendi töölaudu ainult toore IMD järjestuse peale.

## Lõksud

- **IMD järjestuste võrdlemine väljaannete vahel (2015 vs. 2019) ajatrendina** — aluseks olevad näitajad, geograafia ja metoodika muutuvad väljaannete vahel; MHCLG soovitab selgesõnaliselt mitte kasutada järjekohtade muutusi tõendina, et piirkonna puudus suurenes või vähenes.
- **LSOA tasandi IMD rakendamine üksikisikutele** — detsiili 1 LSOA-s on ikkagi puuduseta leibkondi ja detsiili 10 LSOA-s ikkagi puudusega leibkondi; IMD kirjeldab piirkondi, mitte inimesi, ja selle kasutamine üksikisiku abikõlblikkuse asendusnäitajana liigitab valesti mõlemas suunas.
- **Valdkonnatasandi üksikasjade eiramine koondjärjestuse kasuks** — kahel identse koondskooriga LSOA-l võivad olla täiesti erinevad valdkonnaprofiilid (üks tervise-, teine kuritegevuspuudusega); ühele probleemile suunatud sihtimisskeem peaks kasutama asjakohase valdkonna skoori, mitte segatud koondskoori.

## Allikad

- Ministry of Housing, Communities and Local Government. "English Indices of Deprivation 2019."
  <https://www.gov.uk/government/statistics/english-indices-of-deprivation-2019>
- MHCLG. "The English Indices of Deprivation 2019: Technical Report."
