# Kasu realiseerimine

Kasu realiseerimise juhtimine on distsipliin, mis tuvastab äriloogikas lubatud kasud, määrab neile lähtetaseme, jälgib neid ja *tõendab*, et need on pärast käivitamist ka tegelikult saabunud. Ühendkuningriigi avalikes investeeringutes kuulub see HM Treasury Green Booki viie juhtumi mudeli (Five Case Model) ja Infrastructure and Projects Authority (IPA) kasu juhtimise juhiste juurde. Ilma selleta jääb väide „süsteem säästis menetlejatel taotluse kohta kolmkümmend minutit“ igaveseks auditeerimata.

## Miks see on oluline

Äriloogika on lubadus; kasu realiseerimine on audit. Green Book nõuab, et iga kulutuse põhjendus läbiks viis testi — strateegilise, majandusliku, kommertsliku, finantsilise ja juhtimisliku —, ning juhtimisjuhtum peab kirjeldama, kuidas kasud realiseeritakse, *enne heakskiitu*: omanikud nimetatud, lähtetasemed fikseeritud ja mõõtmiskuupäevad paigas. IPA juhend *Benefits Management: A Guide to Realizing Benefits for Government Major Projects* (<https://www.gov.uk/government/publications/benefits-management-a-guide-to-realizing-benefits-for-government-major-projects>) on olemas, sest IPA enda aruandlus valitsuse suurprojektide portfelli kohta on korduvalt toonud tarnekindluse ja kasu realiseerimise esile suurprogrammide korduvate nõrkustena. Projekt võib oma tarneverstapostide järgi lõppeda „õigel ajal ja eelarve piires“ ning ikkagi jätta realiseerimata kasud, mis raha kulutamise üldse õigustasid — ja IPA juhised peavad just seda eristust kogu distsipliini mõtteks.

## Arvutus

```
Realiseerimismäär = realiseeritud kasu / prognoositud kasu   (iga kasu ja perioodi kohta)

Mehhanismid, mis teevad selle arvutatavaks:
  lähtetase fikseeritud ENNE käivitamist (muidu pole muutust võimalik mõõta)
  igal kasul: nimeline omanik, mõõdik, andmeallikas, mõõtmisgraafik
  prognoos korrigeeritud hindamisel optimismikallutatuse järgi (Green Booki nõue)
  kasud jaotatud: raha vabastavad / võimekust vabastavad / kvalitatiivsed,
  jälgitud ja raporteeritud eraldi
```

## Läbitöötatud näide

**Kohalik omavalitsus**: digitaalse ehitusloataotluste portaali äriloogika lubas aastas £300 000 vähem trüki- ja postikulusid (raha), 4500 vabastatud ametnikutundi (võimekus) ja suuremat taotlejate rahulolu (kvalitatiivne). Kaksteist kuud pärast käivitamist:

```
Kasu              Prognoos   Realiseeritud  Määr   Tõend
Rahaline sääst    £300 000   £210 000       70 %   finantsraamat vs. lähteaasta
Ametnikutunnid    4500       3200           71 %   ajakasutuse valimuuring
Rahulolu          +8 pp      +11 pp         138 %  taotlejate küsitluse andmed

Ülevaatusest tulenevad tegevused (kasu realiseerimise mõte):
rahaline puudujääk sai alguse kahest teenusvaldkonnast, kus
paberil taotlusi menetletakse endiselt erandkorras → sulgeda erandi tee;
järgmise äriloogika optimismikallutatuse korrektsioon tõsteti 10 %-lt 25 %-le
selle juhtumi prognoosivea põhjal.
```

70 % realiseerimismäär ei ole ebaõnnestumine — see on teadmine, mis võimaldab järgmist prognoosi paremini kalibreerida. Mõõtmata juhtum oleks väitnud igavesti 100 %, ja finantsmeeskonnal poleks olnud alust seda vaidlustada.

## Seos tarkvaraarendusega

Inseneriorganisatsioonid kiidavad platvormi- ja tööriistainvesteeringuid rutiinselt heaks prognoositud kasu põhjal ega auditeeri neid hiljem peaaegu kunagi — täpselt see haigus, mille parandamiseks kasu realiseerimise juhtimine on olemas. Kerge ülekanne: iga ettepanek üle olulisuse läve nimetab kasu omaniku, lähtetaseme mõõdiku ja kindla ülevaatuskuupäeva (tavaliselt kuus kuud pärast käivitamist), ja varasemate ettepanekute realiseerimismäärad peaksid vähendama seda, kui palju organisatsioon meeskonna või tarnija järgmist prognoosi usaldab. See sulgeb ringi tagasi [Green Booki hindamiseni](../green-booki-hindamine/), mis seab prognoosi, mida see distsipliin auditeerib. Sama loogika on laialt levinud tulemuse taga, et suur enamik generatiivse AI piloote ei näita mõõdetavat tulu — vt [AI tootlikkus avalikus sektoris](../ai-tootlikkus-avalikus-sektoris/) —, sest piloodid, mis väärtust *andsid*, olid peaaegu eranditult need, millel oli algusest peale nimeline ja jälgitav kasurida. See eeldab ka, et eristatakse tegelikult tarnitut tegelikult realiseeritust — vt [tulemused versus väljundid](../tulemused-versus-väljundid/).

## Lõksud

- **Puudub lähtetase enne käivitamist**: saatuslik ja parandamatu puudus — ilma selleta ei saa realiseerimismäära kunagi arvutada, ainult väita.
- **Omanikuta kasu**: kasu, millel pole nimelist omanikku, ei kogu keegi andmeid, ja iga portfelli ülevaatus raporteerib selle vaikimisi „üldiselt graafikus“ olevana.
- **Topeltarvestatud kasud programmiportfellis**: kaks projekti väidavad mõlemad oma kasuna sama vabastatud menetlejate võimekust — selle tabamiseks pidage kogu portfelli peale üht kasuregistrit.
- **Realiseerimisteater**: lihtsate kvalitatiivsete võitude silmapaistev mõõtmine ja raporteerimine, samal ajal kui raha- ja võimekusread jäävad vaikselt uurimata.
- **Tarne ja realiseerimise segiajamine**: projekt, mis sulgeb oma verstapostid „õigel ajal ja eelarve piires“, ei ütle midagi selle kohta, kas prognoositud kasu kunagi päriselt saabus — IPA juhised käsitlevad neid kahe eraldi küsimusena, millel on kaks eraldi tõendiahelat.

## Allikad

- HM Treasury, Green Book and Five Case Model guidance. <https://www.gov.uk/government/collections/the-green-book-and-accompanying-guidance-and-documents>
- Infrastructure and Projects Authority, *Benefits Management: A Guide to Realizing Benefits for Government Major Projects*. <https://www.gov.uk/government/publications/benefits-management-a-guide-to-realizing-benefits-for-government-major-projects>
- Infrastructure and Projects Authority, Annual Report on the Government Major Projects Portfolio. <https://www.gov.uk/government/collections/infrastructure-and-projects-authority-annual-report>
