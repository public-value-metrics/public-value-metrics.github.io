# Kodanike rahulolu mõõdikud

Kodanike rahulolu mõõdikud mõõdavad, kuidas inimesed hindavad oma otsest kogemust avaliku teenusega — eraldi üldisest usaldusest institutsioonide vastu ja eraldi sellest, kas teenus saavutas tegelikult hea tulemuse. Teenus võib olla meeldiv ja tulemusetu või tulemuslik ja ebameeldiv; nende kahe vaheline lõhe on iseenesest diagnostiline teave, mida tarnemeeskond peaks jälgima.

## Miks see on oluline

Rahulolu mõõdetakse kahel eri tasandil, mida aetakse rutiinselt segi. Teenuse tasandil nõuavad Ühendkuningriigi nüüdseks suletud Performance Platform ja tänane GOV.UK teenusejuhend (service manual) igale teenusele rahuloluküsitlust (tavaliselt viiepalline skaala „väga rahul“ kuni „väga rahulolematu“, esitatud tehingu hetkel) kui üht neljast kohustuslikust teenuse KPI-st — vt [teenusestandardid ja tehingumõõdikud](../teenusestandardid-ja-tehingumõõdikud/). Institutsioonide tasandil mõõdab Ühendkuningriigi Civil Service People Survey igal aastal töötajate kaasatust ja kogemust kõigis keskvalitsuse ministeeriumides, ning eraldi küsitleb OECD programm „Trust in Government“ avalikkuse usaldust riigivalitsuse vastu liikmesriikides, jälgides pikaajalist languse ja taastumise mustrit, mida kujundavad tugevasti kriisid (nii 2008. aasta finantskriis kui ka COVID-19 pandeemia tekitasid OECD usaldusnäitajates järske, nähtavaid muutusi). Kodanikele suunatud teenuseid ehitavad insenerid peavad rahulolu ja tulemust lahus hoidma, sest teenusedisainis on tuntud ebaõnnestumise viis: kaunilt kujundatud ja hõlpsasti kasutatav digitaalne toetustaotluse vorm võib saada väga kõrge rahulolu, samal ajal kui selle taga olev poliitika — abikõlblikkuse reeglid, menetlusjärjekorrad, toetuse suurus — ei jäta taotlejat paremasse olukorda. Rahulolu mõõdab liidest; see ei mõõda selle taga loodud väärtust.

## Arvutus

```
Netorahulolu = % rahulolevaid (või väga rahulolevaid) − % rahulolematuid (või väga rahulolematuid)
               (neutraalsed / arvamuseta vastused jäetakse mõlemast liikmest välja,
               kuid loetakse iga protsendi arvutamisel vastuste baasi)

Rahulolu ja tulemuse lõhe = rahuloluskoor − tulemuse saavutamise skoor
               (mõlemad normaliseeritud 0–100; suur positiivne lõhe näitab teenust,
               mis „tundub hea“, kuid annab sisuliselt vähem)

Usaldusindeks (OECD stiilis) = % küsitlusele vastajatest, kes vastavad „jah“
               küsimusele „kas teil on usaldus [riigivalitsuse] vastu?“,
               jälgitud aegreana, tavaliselt jaotatuna vanuse,
               sissetuleku ja hariduse järgi
```

## Läbitöötatud näide

**Kohaliku omavalitsuse kohaliku maksu (council tax) e-arvete teenus**: eduka tehingu hetkel tehtud rahuloluküsitlusele vastas 2400 inimest: 1650 rahul või väga rahul, 250 rahulolematu või väga rahulolematu, 500 neutraalset.

```
Netorahulolu = (1650/2400 × 100) − (250/2400 × 100)
             = 68,75 % − 10,42 %
             = +58,3 netorahulolu
```

Eraldi võetuna paistab see tugev. Küsitlust näidatakse aga ainult kasutajatele, kes tehingu *edukalt* lõpetavad — tuntud mõõtmiskallutatus (vt lõkse allpool). Kui panna see kõrvuti lõpetamismäära mõõdikuga teemast [teenusestandardid ja tehingumõõdikud](../teenusestandardid-ja-tehingumõõdikud/), selgub, et lõpetamismäär on ainult 71 %, mis tähendab:

```
Tegelik rahulolu on mõõtmata 29 % puhul, kes teekonnast loobusid —
tõenäoliselt kõige rahulolematum rühm, sest loobumine on iseenesest
tugev negatiivne signaal, mida küsitlus kunagi ei püüa.
```

**Riikliku tasandi näide (OECD stiilis usaldusrea ülesehitus)**: usaldus riigivalitsuse vastu oli 1. aastal 42 %, langes 2. aastal (kriisiaastal) 34 %-ni ja taastus 3. aastal 39 %-ni — trajektoor, mis on tüüpiline šoki ja osalise taastumise mustrile, mida OECD on suurte kriiside järel liikmesriikides dokumenteerinud.

## Seos tarkvaraarendusega

Paigutage rahuloluküsitlused kasutajateekonna igasse olulisse väljumispunkti, mitte ainult eduka lõpetamise juurde — see on selle valdkonna kõige levinum inseneriviga, mis muudab rahulolumõõdiku vaikselt ellujäänute kallutatusega edevusmõõdikuks. Kui võimalik, pange rahuloluskoor samale töölauale lõpetamis- või tulemusmõõdikuga, et meeskond ei saaks tähistada kasvavat rahulolu, samal ajal kui lõpetamismäär vaikselt langeb (vt [kulu tehingu kohta](../kulu-tehingu-kohta/) ja [digitaalne kaasatus](../digitaalne-kaasatus/) selle kohta, kes jäävad digitaalse rahulolu valimist üldse välja — mittedigitaalsed ja abistatud digikasutajad on teenusesisestes küsitlustes süstemaatiliselt alaesindatud). Rahulolu- ja usaldusandmed toidavad otse ka [Moore'i strateegilise kolmnurga](../avalik-väärtus/) legitiimsuse haru ning kuuluvad [avaliku väärtuse tulemuskaardi](../avaliku-väärtuse-tulemuskaart/) „kliendi“ ja „legitiimsuse“ vaatenurka — vt [usalduse ja legitiimsuse mõõdikud](../usalduse-ja-legitiimsuse-mõõdikud/) selle teenusetaseme mõõdiku institutsioonitasandi vaste kohta.

## Lõksud

- **Ellujäänute kallutatus lõpetamishetke küsitlustes**: teekonnast loobunud kasutajad ei näe küsitlust kunagi, nii et kõrge teenusesisese rahulolu skoor võib eksisteerida koos madala lõpetamismäära ja suure nähtamatu rahulolematute mittelõpetajate rühmaga.
- **Rahulolu käsitlemine tulemuse asendusnäitajana**: hästi kujundatud liides halvasti kujundatud poliitikale saab hea rahulolu ja halva tulemuse — raporteerige alati mõlemat, mitte kunagi üht teise asemel.
- **Väikesed, mitteesinduslikud valimid näilise täpsusega**: mõnesaja ise valitud vastaja rahuloluskoor, mis raporteeritakse ühe kümnendkoha täpsusega, viitab kindlusele, mida valimi suurus ei toeta.
- **Demograafilise jaotuse eiramine**: riiklikud usaldus- ja rahulolunäitajad, mida ei ole jaotatud vanuse, sissetuleku, puude või digitaalse ligipääsu järgi, võivad varjata rühmade väga erinevaid kogemusi — muster, mille jaoks OECD enda Trust in Government väljaanded andmed selgesõnaliselt jaotavad.

## Allikad

- OECD, "Trust in Government." <https://www.oecd.org/en/topics/trust-in-government.html>
- UK Cabinet Office, "Civil Service People Survey" results.
  <https://www.gov.uk/government/collections/civil-service-people-survey-results>
- GOV.UK Service Manual, "Measuring Success." <https://www.gov.uk/service-manual/measuring-success>
