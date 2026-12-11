# AI väärtus valitsuses

AI väärtus valitsuses tähendab nõuet, et avalikus teenuses kasutatav tehisintellekti süsteem ületaks sama raha eest saadava väärtuse ja avaliku väärtuse lati nagu iga teine kuluotsus — mitte madalama lati, sest see on uus, ega kõrgema, sest seda kardetakse. See on küsimus, millele tarnemeeskond peab oskama vastata enne, mitte pärast AI funktsiooni käivitamist: kas see loob rohkem väärtust, kui see maksab, kui kindlustamine, järelevalve ja risk on ausalt hinnastatud?

## Miks see on oluline

Ühendkuningriigi Central Digital and Data Office (CDDO) avaldas 2024. aastal valitsusele mõeldud generatiivse AI raamistiku (Generative AI Framework for Government), tuginedes 2023. aasta juuni ajutistele juhistele. Raamistik on üles ehitatud kümnele põhimõttele, mis käsitlevad seda, mis generatiivne AI on, selle eetilisi mõjusid, tööriistade turvalisust, kvaliteedi tagamise kontrolle, generatiivse AI kogu elutsükli juhtimist, tõeliste kasutusjuhtude leidmist, valitsusasutuste koostööd, läbipaistvust, oskusi ja juhtimist. Raamistik nõuab „sisulist inimkontrolli“ ja kogu elutsükli juhtimist, sest AI projektide äriloogikal on eriomane ebaõnnestumise viis, mida muudel IT-kuludel ei ole: piloodi pealkirjaks olevat tootlikkuse numbrit on lihtne toota ja lihtne paisutada, sest see mõõdetakse enne, kui tööriista tekitatud kontrollimise, parandamise ja järelevalve koormus on arvesse võetud. Raamistiku kõrval nõuab algoritmilise läbipaistvuse registreerimise standard (Algorithmic Transparency Recording Standard, ATRS), et avalik-õiguslikud asutused avaldaksid algoritmiliste tööriistade kohta, millel on üksikisikuid puudutavatele otsustele märkimisväärne mõju, standardiseeritud kirje: eesmärk, kasutatud andmed, toimivus, õigluse testimine ja inimjärelevalve korraldus. Nii saab AI süsteemi kindlustamise kulust avalik teave, mitte sisemine hinnang, mille meeskond võib vaikselt vahele jätta.

## Arvutus

AI kasutuselevõttu hinnatakse lisana standardsele [raha eest saadava väärtuse](../raha-eest-saadav-väärtus/) hindamisele, mitte selle asemel, ja AI-spetsiifilised liikmed tuuakse eraldi välja, selle asemel et need ühte „tootlikkuse kasvu“ numbrisse peita:

```
AI süsteemi netoväärtus =
    tootlikkuse kasv (säästetud aeg × töötaja täiskulu)
  − litsentsi- ja arvutuskulu
  − inimkontrolli ja järelevalve kulu (AI väljundi kontrollimine enne
    selle põhjal tegutsemist — see ei kahane nullini ka küpsete tööriistade puhul)
  − ATRS-i dokumenteerimise ja pideva seire kulu
  − riskiga korrigeeritud kahjukulu vigadest, kallutatusest või hallutsinatsioonidest,
    kaalutud selle järgi, kes kahju kannab (distributional-weighting)

Piloodi tootlikkuse arv, milles järelevalve liige puudub, ei ole
võrreldav tavapärase tegevuse kulubaasiga, mis sisaldab juba
samaväärset inimkontrolli — vt ai-productivity-in-the-public-sector,
kust see laiem tootlikkuse mõõtmise distsipliin pärineb.
```

## Läbitöötatud näide

**Kohalik omavalitsus kasutab generatiivse AI tööriista, et koostada rutiinsetele kohalikku maksu (council tax) puudutavatele päringutele esimene vastuse mustand**: 25 000 päringut aastas, mida varem käsitlesid täielikult menetlejad keskmiselt 14 minutiga päringu kohta; töötaja täiskulu £34 tunnis.

```
Baaskulu (ilma AI-ta):
  25 000 × (14/60) × £34 = £198 333 aastas

Piloodi pealkirjaväide: AI koostab vastuse 90 sekundiga,
menetleja „ainult vaatab üle ja saadab“ — väidetav uus aeg on 3 minutit
  25 000 × (3/60) × £34 = £42 500 aastas
  → väidetav sääst £155 833 aastas (näib murranguline)

Täiskulu arv, mõõdetud pärast 3 kuud reaalset kasutust, mitte
piloodi hoolikalt valitud testjuhtudel:
  Tegelik ülevaatuse ja parandamise aeg vastuse kohta: 6 minutit
  (mustandeid tuleb keeruliste või emotsionaalselt tundlike
  päringute puhul päriselt toimetada)
  25 000 × (6/60) × £34 = £85 000 aastas
  Litsentsi- ja arvutuskulu: £38 000 aastas
  ATRS-i dokumentatsioon ning kvartaalne kallutatuse ja kvaliteedi seire: £14 000 aastas
  Kogukulu = 85 000 + 38 000 + 14 000 = £137 000 aastas

Tegelik sääst = 198 333 − 137 000 = £61 333 aastas — ehtne ja
säilitamist väärt, kuid tublisti alla poole piloodi pealkirjaväitest,
ja selle leidmiseks oli vaja ausalt mõõdetud järelevalveaega,
mitte piloodi parima juhtumi oma.
```

## Seos tarkvaraarendusega

Siin kohtuvad teemad [AI tootlikkus avalikus sektoris](../ai-tootlikkus-avalikus-sektoris/) ja see teema: inseneride meeskonnad, kes ehitavad AI funktsioone avalikesse teenustesse, vastutavad mõõtevahendite eest, mis teevad näite „tegeliku“ arvu üldse võimalikuks. Nad logivad tegelikku ülevaatusaega, mustandi ja saadetud vastuse erinevust (edit distance) ning eskaleerimise määra, selle asemel et usaldada piloodi demotingimusi. AI funktsioone tuleks hinnata [digitaalse teenusestandardi](../digitaalne-teenusestandard/) 9. punkti (turvaline teenus, kasutaja privaatsus) järgi ja võrrelda teemaga [avaliku sektori küberturvalisuse väärtus](../avaliku-sektori-küberturvalisuse-väärtus/), kui tööriist puutub kokku kodanike andmetega. Iga AI süsteem, millel on märkimisväärne mõju üksikisikuid puudutavatele otsustele, vajab ATRS-i kirjet, enne kui seda saab hindamiseks valmis lugeda — samamoodi nagu teenus vajab enne avalikuks tegemist läbitud [digitaalse teenusestandardi](../digitaalne-teenusestandard/) hindamist.

## Lõksud

- **AI-pesu (AI-washing)**: olemasoleva reeglipõhise automaatika ümbernimetamine „AI-ks“, et pääseda ligi AI kasutuselevõtuks eraldatud rahale või tähelepanule, ilma täpsus- ja kallutatusriskideta, mis raamistiku lisakontrolli tegelikult õigustavad.
- **Piloodi tootlikkuse mõõtmine tootmise tootlikkuse asemel**: piloodid töötavad hoolikalt valitud testjuhtudel ning pühendunud ja tähelepanelike ülevaatajatega; tootmises on kogu segane juhtumite valik ja ülevaatajad, kellel tekib aja jooksul automaatikakallutatus ja kes kontrollivad väljundeid liiga vähe — mõlemad moonutavad ausat järelevalvekulu arvu.
- **ATRS-i registreerimise vahelejätmine, sest tööriist „ei tee tegelikult automatiseeritud otsuseid“**: standardi lävi on märkimisväärne mõju üksikisikut puudutavale otsusele, ja enamik kodanikele suunatud AI mustandi- või triaaživahendeid ületab selle ka siis, kui inimene formaalselt otsuse kinnitab.
- **Vigade jaotusliku mõju eiramine**: AI süsteemi kõigi kasutajate keskmine veamäär võib varjata palju kõrgemat vea- või kallutatusmäära teatud rühmadele; [jaotuslikku kaalumist](../jaotuslik-kaalumine/) tuleks rakendada riskiga korrigeeritud kahju liikmele, mitte ainult koondtäpsusele.

## Allikad

- Central Digital and Data Office, Generative AI Framework for Government (2024). <https://www.gov.uk/government/publications/generative-ai-framework-for-hmg>
- Algorithmic Transparency Recording Standard. <https://www.gov.uk/government/collections/algorithmic-transparency-recording-standard-hub>
- HM Treasury, Green Book: central government guidance on appraisal and evaluation. <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-governent>
