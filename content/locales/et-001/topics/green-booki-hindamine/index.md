# Green Booki hindamine (viie juhtumi mudel)

Green Book on HM Treasury kohustuslik juhend Ühendkuningriigi valitsuse kuluettepanekute hindamiseks ja evalveerimiseks. Selle keskne tööriist, viie juhtumi mudel, sunnib äriloogikat vastama viiele eraldi küsimusele — kas see on hea mõte, kas see annab väärtust, kas seda saab hankida, kas seda saab endale lubada ja kas seda saab ellu viia —, selle asemel et suruda kõik kokku üheks numbriks, mille minister saab lihtsalt läbi lasta.

## Miks see on oluline

Iga Ühendkuningriigi keskvalitsuse kuluettepanek, mis ületab ministeeriumi delegeeritud piirmäärad, peab enne rahastuse vabastamist läbima Green Booki hindamise, ja HM Treasury Green Book Review 2020 (avaldatud pärast kriitikat, et protsess oli vaesemate piirkondade suhtes kallutatud, vt <https://www.gov.uk/government/publications/green-book-review-2020-findings-and-response>) karmistas nõuet, et variante võrreldaks tõelise „minimaalse tegevuse“ (do minimum) lähtealusega ning et strateegiline sobivus oleks tõendatud enne, kui raha eest saadavat väärtust üldse hinnatakse. Viie juhtumi mudel ise on Green Bookist vanem — see sai alguse Office of Government Commerce'ist standardse äriloogika struktuurina —, kuid 2022. aasta Green Booki väljaanne sätestab selle kohustusliku kujuna igale äriloogikale, mis taotleb Treasury heakskiitu: <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>.

Juhtumi viieks jagamise mõte on, et ettepanek võib kukkuda läbi mis tahes ühes mõõtmes, olenemata teistest. Strateegiliselt põhjendatud ja kulutõhus IT-platvormi vahetus võib ikkagi kukkuda läbi kommertsjuhtumis, kui seda suudab tarnida ainult üks tarnija (tekitades ainupakkumise riski), või juhtimisjuhtumis, kui ministeeriumil puudub sellise suurusega programmide elluviimise kogemus. Üks „raha eest saadava väärtuse“ hinne peidab just sellise ebaõnnestumise viisi.

## Arvutus

Viie juhtumi mudel on struktuur, mitte valem, kuid igal juhtumil on oma kvantitatiivne või tõenduslik test:

```
1. Strateegiline juhtum
   Tõendid organisatsiooni strateegiaga seotud kulueesmärgi kohta.
   Test: kas muutuseks on üldse põhjust? („mitte midagi teha“ on alati variant.)

2. Majanduslik juhtum
   Variantide hindamine „minimaalse tegevuse“ lähtealuse suhtes,
   kasutades sotsiaalset kulu-tulu analüüsi või kulutõhususe analüüsi.
   Test: milline variant maksimeerib avaliku netoväärtuse?
   Vt ../social-cost-benefit-analysis/ ja ../cost-effectiveness-analysis-in-government/

3. Kommertsjuhtum
   Turuga suhtlemine, hanketee, riskide jaotus ostja
   ja tarnija vahel.
   Test: kas eelistatud varianti saab hankida vastuvõetavatel tingimustel?

4. Finantsjuhtum
   Taskukohasus ministeeriumi eelarvepiirides, rahastamisallikas,
   bilansiline käsitlus.
   Test: kas me saame seda endale lubada sel aastal ja igal järgneval aastal?

5. Juhtimisjuhtum
   Juhtimine, projektiplaan, kasu realiseerimise plaan, riskiregister.
   Test: kas see organisatsioon suudab selle tegelikult ellu viia?
   Vt ../benefits-realization/
```

Kvantitatiivne hindamine asub majanduslikus juhtumis: variante võrreldakse [sotsiaalse diskontomääraga](../sotsiaalne-diskontomäär/) korrigeeritud nüüdispuhasväärtuse alusel, kasutades [sotsiaalse kulu-tulu analüüsi](../sotsiaalne-kulu-tulu-analüüs/) meetodit, või kui kasusid ei saa ausalt rahaliselt väärtustada, [kulutõhususe analüüsi](../kulutõhususe-analüüs-valitsuses/) või [mitmekriteeriumilise otsuseanalüüsi](../mitmekriteeriumiline-otsuseanalüüs/) kaudu.

## Läbitöötatud näide

**Kohalik omavalitsus**: £12 miljoni suurust eluasemete remondi IT-süsteemi hindav nõukogu läbib viis juhtumit järgmiselt. Strateegiline juhtum: remondijärjekord rikub ilma sekkumiseta 18 kuu jooksul seadusjärgset korralike kodude standardit (decent homes). Majanduslik juhtum: kolm varianti kalkuleeritud 10-aastase hindamisperioodi peale 3,5 % diskontomääraga (2022. aasta Green Booki standardse sotsiaalse ajaeelistuse määra järgi) — „minimaalne tegevus“ (pärandsüsteemi lappimine, NPV −£4,1 mln), „ostmine“ (valmistoode, NPV +£2,3 mln), „ehitamine“ (eritellimusel platvorm, NPV +£0,6 mln pärast tarkvaraarenduse 40 % optimismikallutatuse rakendamist diskonteerimata kapitalikulule Green Booki lisa A järgi). Majandusliku juhtumi võidab ostmine. Kommertsjuhtum: on kaks elujõulist tarnijat, konkurentsipõhine hange on teostatav — läbib. Finantsjuhtum: kapital on saadaval Public Works Loan Boardilt, tegevuskulud mahuvad keskpika perioodi finantsplaani — läbib. Juhtimisjuhtum: nõukogu on viimase viie aasta jooksul ellu viinud kaks võrreldavat süsteemi — läbib. Ettepanek liigub edasi „ostmisega“.

**Keskvalitsuse ministeerium**: ettepanek tugeva majandusliku juhtumiga (NPV +£40 mln), kuid kus asjakohane akrediteering on ainult ühel tarnijal, kukub läbi kommertsjuhtumi konkurentsi testis, sundides kas ainupakkumise erandit (millel on oma kontrollikoormus) või spetsifikatsiooni ümberkujundamist turu avamiseks — majanduslik juhtum üksi poleks seda kunagi esile toonud.

## Seos tarkvaraarendusega

Valitsuses või toetustega rahastatud organisatsioonides töötavad inseneride meeskonnad näevad tavaliselt ainult majanduslikku juhtumit, sest just seda osa palutakse toote- ja inseneriosakonna juhtidel põhjendada („mis on selle migratsiooni ROI?“). Kuid Treasury või toetuskomisjoni läbiv äriloogika vajab kõiki viit, ja insenerid on sageli parimal positsioonil vastama kommertsjuhtumile (kas seda saab tegelikult hankida või lukustab see meid ühe tarnija suletud vormingusse?) ja juhtimisjuhtumile (kas meil on tarnevõimekus või sõltub see sellest, et kolm konkreetset inimest ei lahku?). Käsitlege palvet „ainult äriloogika numbrite“ järele palvena ühe viiendiku tegeliku otsuse järele. Vt [raha eest saadav väärtus](../raha-eest-saadav-väärtus/) selle kohta, kuidas majandusliku juhtumi tulemust tavaliselt kokku võetakse, ja [omamise kogukulu](../omamise-kogukulu-valitsuse-it-s/) finantsjuhtumi tavapärase kvantitatiivse tuuma kohta.

## Lõksud

- **Majandusliku juhtumi kirjutamine esimesena ja strateegilise juhtumi kohandamine sellele.** Green Book Review 2020 leidis, et just see ebaõnnestumise viis kallutas hindamist juba hästi tõendatud kohtade ja sektorite poole, kinnistades piirkondlikku ebavõrdsust; strateegiline juhtum peaks eesmärgi paika panema enne variantide võrdlemist.
- **„Minimaalse tegevuse“ käsitlemine „mitte millegi tegemisena“.** Õige lähtealus on odavaim variant, mis täidab endiselt minimaalsed õiguslikud või ohutuskohustused, mitte fantaasia nullkulust — sõna-sõnalise nulliga võrdlemine paisutab iga variandi näilist väärtust.
- **Kommerts- ja juhtimisjuhtumi vahelejätmine, sest majanduslik juhtum on tugev.** Kõrge NPV-ga ettepanek, mida ei saa konkurentsipõhiselt hankida ega toetava organisatsiooni poolt ellu viia, ei ole rahastatav ettepanek; Treasury hindajad lükkavad sellistel alustel rutiinselt tagasi ka veenva majandusliku juhtumiga ettepanekuid.
- **Viie juhtumi mudeli rakendamine üks kord, alguses.** Green Book nõuab, et juhtum vaadataks üle igas järgnevas heakskiiduväravas (strateegiline ülevaatlik juhtum, ülevaatlik äriloogika, täielik äriloogika), kui kulud ja tõendid täpsustuvad — ülevaatlikus etapis külmutatud juhtum jätab vahele kulude kasvu, mille hilisem värav oleks tabanud.

## Allikad

- HM Treasury. "The Green Book: appraisal and evaluation in central government." 2022.
  <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- HM Treasury. "Green Book Review 2020: findings and response." 2020.
  <https://www.gov.uk/government/publications/green-book-review-2020-findings-and-response>
- HM Treasury / Infrastructure and Projects Authority. "Guide to developing the project business case." <https://www.gov.uk/government/publications/project-business-case-guide>
