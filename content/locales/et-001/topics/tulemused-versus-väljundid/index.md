# Tulemused versus väljundid

Väljund on tegevuse otsene, loendatav toode — see on olemas hetkel, mil osutamine toimub, olenemata sellest, milline mõju sellel on. Tulemus on muutus, mis järgneb asjaosalistele inimestele, kohale või süsteemile. „500 inimest osales tööotsingu töötoas“ on väljund: see on tõsi ka siis, kui ükski neist tööd ei leia. „500 inimese töövõimalused paranesid“ on tulemusväide, ja see nõuab tõendeid muutuse, mitte ainult osalemise kohta — segadus, mis toodab rohkem eksitavaid toetusaruandeid kui peaaegu ükski teine sektori mõõtmisviga.

## Miks see on oluline

HM Treasury Magenta Book ja sellised rahastajad nagu National Lottery Community Fund nõuavad tulemuste aruandlust just seepärast, et väljundid on see, mida programmid vaikimisi raporteerivad: neid on odav loendada, need on alati olemas ja paistavad alati positiivsed. Väljundite arv ei saa programmi ebaõnnestumise tulemusel sõna otseses mõttes kunagi langeda — rohkem läbiviidud sessioone on alati „rohkem“ —, samas kui tulemus võib paljastada, et programm ei tööta. National Audit Office on korduvalt kritiseerinud valitsuse programme tegevuste tasemete raporteerimise eest, nagu oleksid need eduka tõendid; tarkvarasüsteem, mis teeb lihtsaks ainult väljundite raporteerimise, tugevdab seda vaikimisi, sest väljundid ei nõua järelandmete kogumist, tulemused aga nõuavad.

## Arvutus

Valemit ei ole, kuid on usaldusväärne test mõõdiku liigitamiseks:

```
Väljundi test:  kas see on loendatav osutamise hetkel ja tõene ka siis, kui saajat see ei mõjuta?
Tulemuse test:  kas see nõuab tähenduslikuks olemiseks enne-pärast- või koos-ilma-võrdlust?

Kui number võib olla tõene nii, et keegi ei saa mingit kasu, on see väljund.
```

See asub laiema [loogikamudeli](../loogikamudel/) ahela sees ja sõltub [muutuse teoorias](../muutuse-teooria/) määratletud tulemusseostest; tulemuse rahaks teisendamine kasutab teema [sotsiaalne tulu investeeringult](../sotsiaalne-tulu-investeeringult/) meetodeid.

## Läbitöötatud näide

**Kohalik omavalitsus (tööhõive toetus)**: väljund — 500 inimest osales tööotsingu töötubades. Tulemus — 12 kuu järelkontrollis on neist 500-st 140 (28 %) püsival tööl (6+ kuud). Sarnaste tunnustega, kuid programmile ligipääsuta võrdlusrühma tööhõive baasmäär on sama perioodi jooksul 15 %. Neto tulemuse tõus: 28 % − 15 % = 13 protsendipunkti, nii et hinnanguliselt 500 × 0,13 = 65 täiendavat inimest on tööl, kes muidu poleks olnud — omistatav tulemus, mis erineb nii 500 osaleja arvust kui ka 140 toorest tööhõive arvust.

**Heategevusorganisatsioon (kirjaoskuse heategevus)**: väljund — 300 lapsele viidi läbi 1200 lugemissessiooni. Tulemus — keskmine lugemisiga paranes 6 kuu jooksul 8 kuu võrra, võrreldes oodatava loomuliku arengu 6 kuu baasmääraga. Neto tulemuse kasv: 8 − 6 = 2 kuud täiendavat lugemisea paranemist lapse kohta, mis on omistatav programmile, mitte kogu 8 kuu arv.

## Seos tarkvaraarendusega

Sündmuste logid ja tehingusüsteemid mõõdavad väljundeid peaaegu automaatselt — lehevaatamised, sessioonid, suletud piletid, broneeritud kohtumised —, sest need tekivad süsteemi oma töö tegemisel. Tulemused nõuavad andmemudelit, mis kogub sama isiku kohta andmeid hilisemal ajahetkel võrreldes lähtetaseme või võrdlusrühmaga, ja see tuleb teadlikult sisse disainida: järelküsitlused, lingitud halduskirjed või võrdlusrühm. Aruandlustööriist, mis toetab ainult esimest, suunab organisatsiooni vaikselt ainult väljundite aruandluse poole, ükskõik mida rahastaja küsis. Vt [loogikamudel](../loogikamudel/) selle kohta, kus tulemused vastutusahelas asuvad, [kulu tulemuse kohta](../kulu-tulemuse-kohta/) selle eristuse ühikukulu mõõdikuks muutmise kohta ja [avaliku sektori KPI-d](../avaliku-sektori-kpi-d/) mõõdikute valiku laiema mustri kohta.

## Lõksud

- **Väljundite raporteerimine nii, nagu oleksid need tulemused.** „500 inimest osales“ vihjab kasule seda näitamata; märgistage osalemine selgesõnaliselt väljundina.
- **Lähtetaseme või võrdlusrühma puudumine.** Tulemusarv ilma kontrafaktuaalita — vt [kontrafaktuaalne analüüs](../kontrafaktuaalne-analüüs/) — ei suuda eraldada programmi mõju sellest, mis oleks juhtunud niikuinii.
- **Optimeerimine rahastatud mõõdiku järgi.** Kui rahastus on seotud väljundi mahuga, maksimeerivad tarnemeeskonnad ratsionaalselt osalemist püsiva muutuse asemel — Goodharti seaduse ebaõnnestumise viis.
- **Tulemuspesu.** Väljundmõõdiku ümbernimetamine tulemusena kõlava sõnastusega („kaasatuse tulemused: 500 osalejat“) ilma ühegi järelmõõtmiseta selle taga.

## Allikad

- HM Treasury, Magenta Book (2020). <https://www.gov.uk/government/publications/the-magenta-book>
- National Lottery Community Fund, outcomes reporting guidance. <https://www.tnlcommunityfund.org.uk/>
- National Audit Office, value-for-money report methodology. <https://www.nao.org.uk/>
