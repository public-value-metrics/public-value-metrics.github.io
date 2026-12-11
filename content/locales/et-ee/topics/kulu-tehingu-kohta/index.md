# Kulu tehingu kohta

Kulu tehingu kohta on valitsuse digiteenuse peamine ühikuökonoomika mõõdik: kanali osutamise kogukulu jagatud selle kaudu lõpetatud tehingute arvuga. See oli vana GOV.UK Performance Platformi lipulaev-näitaja ja see on number, mis rahastas kümme aastat „vaikimisi digitaalse“ investeeringuid — ja just seepärast on see ka mõõdik, millega kõige kergemini manipuleeritakse.

## Miks see on oluline

Cabinet Office'i 2012. aasta Digital Efficiency Report esitas kanalikulude võrdluse sõnastuses, mis jäi meelde: digitaalsed tehingud osutusid umbes 20 korda odavamaks kui telefoni teel ja umbes 50 korda odavamaks kui silmast silma, illustratiivsete kohaliku omavalitsuse arvudega ligikaudu £0,15 veebitehingu kohta, £2,83 telefoni teel ja £8,62 silmast silma. See üks võrdlus sai õigustuseks valitsuse digistrateegias nimetatud 25 näidisteenuse ümberkujundamisele ja igale ministeeriumi äriloogikale, mis on sestpeale kanalivahetuse säästudele viidanud. Arv on suurusjärgu signaalina tõesti kasulik, kuid suhe sõltub täielikult sellest, mida kummalgi poolel arvestatakse: õiglane telefonikanali kulu sisaldab kõnekeskuse töötajaid, telefonilepingut, koolitust ja ruume; õiglane digitaalne kulu sisaldab majutust, tootemeeskonna jooksvaid palku, kasutajatoe aega nurjunud teekondade jaoks ja abistatud digikanalit, mida nõuab [digitaalse teenusestandardi](../digitaalne-teenusestandard/) 5. punkt. Eemaldage digitaalselt poolelt piisavalt neist ja iga teenus paistab odav.

## Arvutus

```
Kulu tehingu kohta = kanalile jaotatud kogukulu / lõpetatud tehingud

Kanalile jaotatud kogukulu peaks sisaldama:
  + majutus ja taristu
  + toote-, inseneri- ja tugimeeskonna kulu (amortiseeritud)
  + sisu ja teenusedisaini kulu (amortiseeritud)
  + abistatud digi- ja ligipääsetavustoe kulu
  + ebaõnnestumisnõudluse kulu (kasutajad, kellel digitaalne nurjub ja kes lähevad telefonile)
  − ühekordne ehituskulu amortiseeritakse teenuse eeldatava eluea peale,
    mitte ei kanta tervenisti esimese aasta kuludesse

Levinud raamatupidamistrikk:
  „Piirkulu tehingu kohta“ (ainult majutus, kui teenus on valmis) esitatakse
  nii, nagu oleks see „keskmine kulu tehingu kohta“ (kogukulu koos
  meeskonnaga, kes seda edasi ehitab ja käitab). Suure aktiivse
  tarnemeeskonnaga teenuse puhul võivad need erineda 10 korda või rohkem.
```

## Läbitöötatud näide

**Sõidukimaksu pikendamise teenus**: 4 miljonit tehingut aastas.

```
Ainult piirkulu (trikk):
  Ainult majutus + makseteenus = £180 000 aastas
  Kulu tehingu kohta = 180 000 / 4 000 000 = £0,045
  → äriloogikas esitatud pealkirjanumber

Täiskulu (aus number):
  Majutus + maksed                      £180 000
  Toote- ja inseneri meeskond (8 FTE)   £720 000
  Kasutajatugi (nurjunud/küsimustega tehingud) £310 000
  Abistatud digi telefoniliin           £140 000
  Kokku                                 £1 350 000
  Kulu tehingu kohta = 1 350 000 / 4 000 000 = £0,3375

Täiskulu on endiselt ligikaudu 8 korda odavam kui Digital Efficiency
Reporti £2,83 telefonikanali võrdlusalus — päris ja kaitstav sääst —,
kuid 7,5 korda kõrgem kui lühiteel esitatud ainult piirkulu.
Mõlemad numbrid on „tõesed“; ainult üks on võrreldav telefonikanali
kuluga, mille vastu seda pannakse.
```

## Seos tarkvaraarendusega

Kulu tehingu kohta on koht, kus arhitektuuriotsused muutuvad finantsnumbriks: teenus, mis skaleerub puhtalt automaatselt ja vajab vähe käsitsi sekkumist, viib selle arvu aja jooksul alla; teenus, mis tekitab segaste veaolekutega palju tugipileteid, viib selle üles, olenemata majutuse tõhususest. See on loomulik kaaslane [digitaalse teenusestandardi](../digitaalne-teenusestandard/) 10. punktile („määratlege, milline näeb välja edu, ja avaldage tulemusandmed“) ning teemale [teenusestandardid ja tehingumõõdikud](../teenusestandardid-ja-tehingumõõdikud/), mis kirjeldab täielikumat KPI-de kogumit, mille osa see arv on. See toidab otse ka [kanalivahetuse säästude](../kanalivahetuse-säästud/) arvutusi ja tuleks ühitada [omamise kogukuluga valitsuse IT-s](../omamise-kogukulu-valitsuse-it-s/), et platvormi ja jagatud teenuste üldkulud ei kaoks vaikselt.

## Lõksud

- **Keskmiseks kuluks maskeeritud piirkulu**: ainult majutuskulu esitamine pärast teenuse valmimist, jättes välja jooksva meeskonna, kes seda hooldab, arendab ja toetab — vt ülaltoodud näidet.
- **Abistatud digi kulu väljajätmine**: kanal ei vasta „vaikimisi digitaalse“ nõuetele ja selle tegelik kulu ei ole kaetud, kui [digitaalse kaasatuse](../digitaalne-kaasatus/) nõutud telefoni- või paberivaru kalkuleeritakse eraldi või jäetakse tähelepanuta.
- **Ebaõnnestumisnõudluse eiramine**: tehingud, mis algavad digitaalselt ja nurjuvad ning tekitavad niikuinii telefonikõne või paberivormi, on digikanali kulu, mitte selle kanali kulu, mis nurjumise kinni püüab.
- **Eri keerukusega tehingute võrdlemine kanalite vahel**: telefonikõned käsitlevad ebaproportsionaalselt keerulisi juhtumeid (mitu ülalpeetavat, vigade parandamine, haavatavad taotlejad); keskmise telefonikulu võrdlemine keskmise digitaalse kuluga liialdab suhtega, kui tehingute segu ei ole viidud vastavusse.

## Allikad

- Cabinet Office, Digital Efficiency Report (2012). <https://www.gov.uk/government/publications/digital-efficiency-report/digital-efficiency-report>
- GOV.UK Service Manual, service standard, point 10: define what success looks like. <https://www.gov.uk/service-manual/service-standard/point-10-define-success-publish-performance-data>
- Cabinet Office, Government Digital Strategy (2012). <https://www.gov.uk/government/publications/government-digital-strategy>
