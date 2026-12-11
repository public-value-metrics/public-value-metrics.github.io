# Digitaalne teenusestandard

GOV.UK teenusestandard (Service Standard) on värav, mille iga keskvalitsuse digiteenus peab läbima, enne kui see saab avalikuks minna: 14 avaldatud punkti, mida hindab iga tarneetapi lõpus sõltumatu komisjon. See on mehhanism, mis muudab loosungi „ehitage häid avalikke teenuseid“ dokumenteeritud otsuseks „läbis või kukkus läbi“ — ja 2012. aasta valitsuse digistrateegia „vaikimisi digitaalse“ mandaadi otsene järeltulija.

## Miks see on oluline

Enne teenusestandardi olemasolu jäi valitsuse IT ebaõnnestumine harva nähtavaks enne käivitamist ja harva omistatavaks otsusele, millele keegi saaks osutada. 2012. aasta valitsuse digistrateegia kohustas ministeeriume kujundama 25 suurima mahuga avalikkusele suunatud tehinguteenust ümber „vaikimisi digitaalseks“ ja toetas kohustust vastavusmehhanismiga: teenused ei tohtinud GOV.UK-s avalikuks minna ilma teenusehindamise läbimiseta toonase 26-punktilise standardi järgi (2019. aastal koondati see 18 punktiks ja täna kehtib 14-punktiline standard, mis hõlmab kolme rühma — kasutajate vajaduste mõistmine, hea teenuse pakkumine ja õige tehnoloogia kasutamine). Teenusehindamine on päris sündmus: GDS-i või ministeeriumi hindajate komisjon vaatab tõendid üle, küsitleb meeskonda ja annab iga punkti kohta otsuse — läbis, ei läbinud või „ei ole täidetud“ —, mis avaldatakse teenuse hindamislehel. Hindamisel läbikukkumine takistab teenusel liikuda suletud beetast avalikku beetasse või beetast täiskasutusse — see on tõeline värav, mitte ülevaatus.

## Arvutus

Teenusestandard on raamistik, mitte valem, kuid see toimib etapiviisilise otsuse struktuurina:

```
Avastamine → Alfa hindamine     → Beeta hindamine     → Täiskasutuse hindamine
             (pole kõigile        (kohustuslik enne     (kohustuslik enne
              teenustele           avaliku beeta         „beeta“ sildi eemaldamist
              kohustuslik, kuid    käivitamist)          ja vana kanali sulgemist)
              soovitatav)

Iga hindamine: tõendid + meeskonna intervjuu → komisjoni otsus punkti kohta
  Täidetud / Osaliselt täidetud / Ei ole täidetud
Üldtulemus: Läbis / Läbis tingimustega / Kukkus läbi (vajalik uus hindamine)

Läbikukkumise kulu ≈ parandamiseks vajaliku järgmise sprinditsükli kulu
                   + viivitus [kanalivahetuse säästudes](../kanalivahetuse-säästud/),
                     mille tarnimiseks teenust rahastati
```

10. punkt („määratlege, milline näeb välja edu, ja avaldage tulemusandmed“) toidab [kulu tehingu kohta](../kulu-tehingu-kohta/) ja [teenusestandardite ja tehingumõõdikute](../teenusestandardid-ja-tehingumõõdikud/) näitajaid — standard nõuab mõõtmist, mitte ainult teenust.

## Läbitöötatud näide

**Kohaliku omavalitsuse eluasemetaotluse teenus**: nõukogu meeskond jõuab beeta hindamiseni teenusega, mis täidab 14 punktist 11, kuid kukub läbi 5. punktis („tagage, et kõik saavad teenust kasutada“), sest internetiühenduseta taotlejatele puudub abistatud digi tee, ja 9. punktis, sest isikuandmed logitakse rakenduse veajälgedesse lihttekstina.

```
Läbikukkumise otsene kulu:
  Uue hindamise aeg: 6–8-nädalane ootamine järgmise vaba komisjonini
  Parandussprint: 2 arendajat × 3 nädalat × £550 päevas ≈ £34 650
  Abistatud digi kanali disain: 1 uurija × 2 nädalat ≈ £5000

Viivituse kulu: teenus pidi prognoosi järgi viima 40 % 18 000 aastasest
eluasemepäringust £8,50 maksvatest telefonikõnedest £0,20 maksvatesse
digitaalsetesse tehingutesse
  = 7200 × (£8,50 − £0,20) = £59 760 aastas kaotatud, proportsionaalselt
    ~2-kuulise viivituse peale ≈ £9960

Läbikukkunud hindamise kogukulu ≈ £49 610
```

Arvutuse mõte ei ole täpsus — vaid see, et läbikukkunud hindamisel on päris, arvutatav hind, ja just seepärast on väraval hambad.

## Seos tarkvaraarendusega

Inseneride jaoks on standard niisama palju arhitektuuri ja tarne kontrollnimekiri kui poliitikadokument: 11. punkt („valige õiged tööriistad ja tehnoloogia“) ja 12. punkt („tehke uus lähtekood avatuks“) on otsesed inseneriotsused, ja 14. punkt („käitage usaldusväärset teenust“) nõuab samu teenustaseme eesmärke (SLO) ja intsidendiprotsesse, mida vajab iga tootmissüsteem. See on selle teemarühma katusraamistik — [kulu tehingu kohta](../kulu-tehingu-kohta/) ja [kanalivahetuse säästud](../kanalivahetuse-säästud/) on see, mida standard püüab rahaliselt kaitsta, [digitaalne kaasatus](../digitaalne-kaasatus/) on see, mille tagamiseks 5. punkt olemas on, ja [valitsus kui platvorm](../valitsus-kui-platvorm/) komponendid (GOV.UK Notify, Pay, One Login) täidavad 13. punkti („kasutage avatud standardeid, ühiseid komponente ja mustreid ning panustage neisse“) suuresti vaikimisi. Vt ka [ehitada või osta valitsuses](../ehitada-või-osta-valitsuses/) selle kohta, kuidas „õigete tööriistade“ punkt hankeotsustes välja paistab.

## Lõksud

- **Hindamise käsitlemine käivituspäeva vastavuslinnukesena**: meeskonnad, kes loevad 14 punkti esimest korda nädal enne beeta hindamist, kukuvad etteaimatavalt läbi; standard on mõeldud otsuste kujundamiseks alates avastamisetapist, mitte nende tagantjärele auditeerimiseks.
- **Prototüübi, mitte teenuse hindamine**: lihvitud demo võib läbida ülevaatuse, milles teenuse päris versioon — abistatud digiga kaasav ja intsidentide halduse all — läbi kukuks; hindajad peaksid seda lõhet uurima, kuid ise sertifitseeritud väiksemad teenused jätavad selle sageli vahele.
- **Uue hindamise puudumine enne laiendamist**: 5 % juurutuse juures hinnatud teenus ei jää 100 % juures automaatselt vastavaks — koormus, ebaõnnestumisnõudlus ja äärmusjuhtude kasutajad muutuvad.
- **Teenusestandardi ja disainisüsteemi segiajamine**: GOV.UK disainisüsteemi komponendid täidavad mõned punktid (järjepidevus, ligipääsetavus), kuid standard hõlmab ka meeskonna ülesehitust, agiilset praktikat ja andme-eetikat — hästi kujundatud teenus võib ikkagi kukkuda läbi punktides 2, 6 või 9.

## Allikad

- GOV.UK Service Manual, Service Standard. <https://www.gov.uk/service-manual/service-standard>
- GOV.UK Service Manual, point 14: operate a reliable service. <https://www.gov.uk/service-manual/service-standard/point-14-operate-a-reliable-service>
- Cabinet Office, Government Digital Strategy (2012). <https://www.gov.uk/government/publications/government-digital-strategy>
- GOV.UK Service Manual, service assessments. <https://www.gov.uk/service-manual/service-assessments>
