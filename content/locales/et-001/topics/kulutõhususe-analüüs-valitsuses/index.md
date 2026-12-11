# Kulutõhususe analüüs valitsuses

Kulutõhususe analüüs (cost-effectiveness analysis, CEA) võrdleb *sama* tulemuse saavutamise eri viiside kulusid, väljendatuna loomulikes ühikutes — kulu majutatud tänaval magaja kohta, kulu oodatud tasemeni jõudnud õpilase kohta, kulu vähendatud CO2 tonni kohta —, ilma tulemust ennast rahaks teisendamata.

## Miks see on oluline

Green Book käsitleb CEA-d varumeetodina, kui [sotsiaalse kulu-tulu analüüsi](../sotsiaalne-kulu-tulu-analüüs/) nõue iga kasu rahaliselt väärtustada muutub mitte ainult keeruliseks, vaid ebaausaks — kui usaldusväärse hinna panemine tulemusele nõuaks eeldusi, mida keegi tegelikult ei jaga (<https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>, 5. peatükk valikute hindamisest, kui tulemusi ei saa hõlpsasti rahaliselt väljendada). CEA on meetod, mis on kõige otsesemalt laenatud tervishoiuökonoomikast — see on struktuurilt identne sellega, kuidas NICE võrdleb ravimeetodeid kvaliteediga kohandatud eluaasta (QALY) kulu järgi —, kuid seda rakendatakse tervishoiuväliste avalike programmide puhul: haridussekkumised õpilase tulemuspunkti kohta, eluasemeprogrammid kodutuks jäämisest päästetud leibkonna kohta, tööhõiveprogrammid püsiva töötulemuse kohta.

CEA teenib oma koha sotsiaalse kulu-tulu analüüsi kõrval, mitte selle osana, sest mõnele tulemusele rahalise väärtuse pealesurumine annab numbri, mis on piisavalt täpne, et paista autoriteetne, ja piisavalt vaieldav, et olla avalikus arutelus väärtusetu. Hinna panemine tulemusele „laps loeb oodatud tasemel“ kutsub esile just sellise vastuväite, mis rööpast välja viib äriloogika parlamendikomisjonis. CEA hoiab vaidlusest kõrvale, keeldudes seda pidamast: see järjestab variandid *tulemuse enda* ühiku kulu järgi ja jätab eraldi poliitilise otsuse, kas tulemust tasub üldse taotleda, strateegilisele juhtumile.

## Arvutus

```
Kulutõhususe suhe (keskmine) = kogukulu / saavutatud tulemusühikud kokku

Täiendav kulutõhususe suhe (ICER), võrreldes varianti A variandiga B:
ICER = (kulu_A − kulu_B) / (tulemus_A − tulemus_B)

Kord:
1. Fikseerige tulemusühik ja mõõtmismeetod kõigi võrreldavate variantide jaoks.
2. Arvutage iga variandi kulu samal alusel (vt ../green-book-appraisal/, finantsjuhtum)
   sama ajahorisondi jooksul.
3. Jätke kõrvale domineeritud variandid: iga variant, mis maksab ühiku kohta rohkem
   kui odavam alternatiiv sama või parema tulemusega, langeb välja.
4. Järjestage ülejäänud variandid täiendava, mitte keskmise kulutõhususe suhte järgi.
```

CEA ei saa üksi öelda, kas programmi tasub üldse rahastada — ainult seda, milline sama eesmärgi saavutamise viisidest on ühiku kohta odavaim. Otsus, kas eesmärk ise on kulutust väärt, nõuab kas tagasipöördumist sotsiaalse kulu-tulu analüüsi juurde (kui usaldusväärne väärtus on olemas) või poliitilist või strateegilist otsust väljaspool arvutust. Kui tulemusi ei saa tõesti üheks ühikuks taandada — sest programm toodab mitut eri viisil olulist tulemust —, kasutage selle asemel [mitmekriteeriumilist otsuseanalüüsi](../mitmekriteeriumiline-otsuseanalüüs/).

## Läbitöötatud näide

**Kohalik omavalitsus**: nõukogu võrdleb kolme lähenemist tänaval magamise vähendamiseks, igaüks kalkuleeritud ühe aasta peale tulemuse „inimesed, kes on kolinud püsivasse elukohta vähemalt 6 kuuks“ järgi:

```
Variant                          Kulu       Saavutatud tulemused  Keskm. CER
Housing First (intensiivne)      £900 000   60                    £15 000 / tulemus
Varjupaik + edasikolimise tugi   £600 000   50                    £12 000 / tulemus
Tänavatöö + erasektori üüripind  £350 000   20                    £17 500 / tulemus

ICER, varjupaik vs. tänavatöö:  (600k − 350k)/(50 − 20) = £8333 täiendava tulemuse kohta
ICER, Housing First vs. varjupaik: (900k − 600k)/(60 − 50) = £30 000 täiendava tulemuse kohta
```

Keskmise kulu järgi on tänavatöö varjupaiga poolt domineeritud, kuid *täiendav* samm tänavatöölt varjupaigale maksab ainult £8333 iga täiendava majutatud inimese kohta — odav võrreldes Housing Firsti sammuga, mis maksab £30 000 iga täiendava inimese kohta lisaks sellele, mida varjupaik saavutab. Piiratud eelarvega omavalitsus, mis tegevust laiendab, peaks eelistama varjupaiga laiendamist enne Housing Firsti, kuigi Housing First paistab oma keskmise suhte järgi parem.

**Keskvalitsus**: lugemisoskuse järelaitamise programmi kolme tarnemudelit võrreldakse näitaja „kulu vanusele vastava lugemistasemeni jõudnud õpilase kohta“ järgi: individuaalõpe (£1800 õpilase kohta), väikerühmaõpe (£700 õpilase kohta) ja ainult digitaalne sekkumine (£150 õpilase kohta, kuid pärast kaasatuse vähenemise arvestamist ainult 40 % väikerühmaõppe tulemusmäärast osaleja kohta). Pärast tegeliku lõpetamise arvestamist maksab ainult digitaalne sekkumine £375 tasemeni jõudnud õpilase kohta — endiselt odavaim, kuid CEA ei saa öelda, kas ainult digitaalse sekkumisega aidatud õpilaste väiksem absoluutarv sama eelarve juures kui väikerühmaõppel on vastuvõetav vahetuskaup vähemate õpilaste sügavama aitamise vastu; see on jaotuslik otsus, mille CEA annab tagasi otsustajatele.

## Seos tarkvaraarendusega

CEA on õige raam alati, kui inseneride meeskonnad hindavad tarneviise *sama* teenuse tulemuse jaoks — kulu edukalt kontrollitud isikusamasuse kohta kolme isikutuvastuse tarnija vahel, kulu õigesti suunatud juhtumi kohta kahe menetlusautomaatika lahenduse vahel, kulu parandatud ligipääsetavusvea kohta sisemise ja lepingulise parandustöö vahel. Distsipliin, mille see otse kaasa toob: määrake tulemusühik enne kulude võrdlemist (mitte „suletud piletid“ — väljund —, vaid „tegelikult lahendatud kasutajavajadus“) ja arvutage alati täiendav suhe töötava süsteemi ja kavandatud asendaja vahel, mitte iga süsteemi keskmist kulu eraldi. Vt [tulemused versus väljundid](../tulemused-versus-väljundid/) ja [kulu tulemuse kohta](../kulu-tulemuse-kohta/).

## Lõksud

- **Keskmiste, mitte täiendavate suhete võrdlemine laiendamise otsustamisel.** Nagu tänaval magamise näide näitab, ei ole parima keskmise suhtega variant alati odavaim järgmine ostetav tulemusühik.
- **Tulemusühiku valimine, mis on tegelikult väljund.** „Tehtud suunamised“ või „läbiviidud sessioonid“ mõõdavad tegevust, mitte tulemust, mille saavutamiseks programm on olemas; väljunditel põhinev CEA annab enesekindla välimusega numbri, mis vastab valele küsimusele.
- **Tõeliselt erinevate tulemuste võrdlemine.** CEA kehtib ainult siis, kui iga variant sihib sama tulemust, mida mõõdetakse samal viisil; „kulu majutatud tänaval magaja kohta“ võrdlemine näitajaga „kulu stabiilses üürisuhtes hoolduselt lahkunud noore kohta“ vajab üldist tulemusmõõdikut või [mitmekriteeriumilist otsuseanalüüsi](../mitmekriteeriumiline-otsuseanalüüs/), mitte CEA-d.
- **Tulemuste püsivuse eiramine.** Odavam variant, mille tulemused ei püsi (õpilane, kes pärast sekkumise lõppu taandareneb), ei ole võrreldava horisondi peale mõõdetuna tegelikult kulutõhusam; viige järelperiood võrreldavates variantides vastavusse.

## Allikad

- HM Treasury. "The Green Book: appraisal and evaluation in central government." 2022, Chapter 5.
  <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- National Institute for Health and Care Excellence. "Developing NICE guidelines: the manual" — kulutõhususe meetod, millest see valitsuse kohandus laenab.
  <https://www.nice.org.uk/process/pmg20>
- What Works Centre for Homelessness Impact. Cost-effectiveness evidence on homelessness interventions. <https://whatworks-homelessness.org.uk/>
