# Tulemuspõhine vastutus (OBA)

Tulemuspõhine vastutus (Outcomes-Based Accountability, OBA), mida nimetatakse ka tulemustel põhinevaks vastutuseks (Results-Based Accountability, RBA), on Mark Friedmani raamistik kahe küsimuse eraldamiseks, mida avaliku sektori aruandlus harjumuspäraselt segi ajab: „kas elanikkonnal läheb hästi?“ (elanikkonna vastutus) ja „kas sellel konkreetsel programmil läheb hästi?“ (tulemuslikkuse vastutus). Friedmani sõnul on nende kahe segiajamine kõige levinum põhjus, miks hästi juhitud programme süüdistatakse elanikkonna suundumustes, mida nad pole kunagi suutnud mõjutada.

## Miks see on oluline

Friedman esitas raamistiku raamatus *Trying Hard Is Not Good Enough* (2005), väites, et enamik avalikku aruandlust kas uputab otsustajad elanikkonna tasandi statistikasse, mida ükski üksik asutus ei kontrolli (teismeliste raseduste määr, töötuse määr, oodatav eluiga), või uputab nad programmi tasandi tegevuste loenditesse (teenindatud kliendid, tehtud suunamised), mis ei ütle midagi selle kohta, kas kellegi elu paranes. RBA panus on väike distsiplineeritud sõnavara, mis hoiab need kaks lahus: elanikkonna tulemused (kogu elanikkonna heaolu tingimused, näiteks „lapsed sünnivad tervena“) ei kuulu ühelegi üksikule asutusele ja nõuavad paljude partnerite ühist liikumist; tulemuslikkuse mõõdikud (kui hästi konkreetne programm oma konkreetseid kliente teenindab) kuuluvad ühele asutusele ja neid tuleks hinnata ainult selle järgi, mida see asutus tegelikult mõjutada saab. Friedmani „kolm tulemuslikkuse küsimust“ — kui palju me tegime, kui hästi me seda tegime ja kas kellelgi läheb paremini? — on nüüd juurdunud USA osariikide ja maakondade sotsiaalteenuste lepingutes ning RBA-ga joondatud nõustamisfirma ja tööriistakomplekti Clear Impact kaudu laialt kasutusel Ühendkuningriigi ja Rahvaste Ühenduse kohalike omavalitsuste teenuste tellimises. Praktiline panus on lepinguline: eluasemeprogrammi ei tohiks rahastamisest ilma jätta, sest linna kodutuse määr tõusis makromajanduslikel põhjustel väljaspool selle haaret, kuid kindlasti tuleks see rahastamisest ilma jätta, kui selle enda kliente ei majutata.

## Arvutus

```
Elanikkonna vastutus („suur pilt“, mida kogukond, piirkond või riik jagab):
  Tulemus      — heaolu tingimus (nt „elanikud on majanduslikult kindlustatud“)
  Näitaja(d)   — selle tingimuse mõõdik (nt töötuse määr, leibkonna mediaansissetulek)
  → ükski programm ei oma näitajat; muutus nõuab paljusid panustajaid

Tulemuslikkuse vastutus (see, mille eest üks programm vastutab):
  Kui palju me tegime?        — tegevuse maht (teenindatud kliendid, tarnitud ühikud)
  Kui hästi me seda tegime?   — kvaliteet/tõhusus (% programmi lõpetanuid, kulu kliendi kohta)
  Kas kellelgi läheb paremini? — oluline tulemus (% tööl 6 kuud pärast programmi,
                                 enne-pärast või võrdlusrühma suhtes)

Programmi hinnatakse kolmanda tulemuslikkuse küsimuse järgi, mitte kunagi otse
elanikkonna näitaja järgi, välja arvatud juhul, kui selle mastaap ja disain
võiksid seda usutavalt üksi liigutada.
```

## Läbitöötatud näide

**Linna rahastatud tööhõive toetusprogramm**, 500 osalejat aastas, mille kohalik omavalitsus on tellinud RBA-stiilis tulemuslikkuse raamistiku alusel:

```
Elanikkonna näitaja (kontekst, mitte programmi tulemuskaart):
  Linna töötuse määr: 6,2 % (eelmisel aastal 5,8 %, tõusu põhjustas tehase
  sulgemine väljaspool programmi kontrolli)

Tulemuslikkuse mõõdikud (programmi tegelik vastutus):
  Kui palju:          500 registreerunud osalejat (eesmärk 480) — täidetud
  Kui hästi:          78 % lõpetamismäär; kulu lõpetaja kohta = £340 000 / 390 lõpetajat ≈ £872
  Paremini järjel:    390 lõpetajast 260 on 6 kuu möödudes püsival tööl = 66,7 %
                      võrreldes sobitatud võrdlusrühma 41 %-ga (vt counterfactual-analysis)
```

Elanikkonna vastutuse lugemisviisis paistab programm ebaõnnestuvat — linna töötuse määr tõusis tema valvel. RBA tulemuslikkuse vastutuse lugemisviisis on programm edukas: see täitis oma mahueesmärgi, hoidis kvaliteeti stabiilsena ja saavutas tööhõivetulemuse, mis on sobitatud võrdlusrühmast 25,7 protsendipunkti kõrgem, samal ajal kui elanikkonna näitaja liikus põhjustel (tehase sulgemine), mis olid täielikult väljaspool programmi kontrolli.

## Seos tarkvaraarendusega

RBA vastab otse tuttavale SRE eristusele: elanikkonna näitajad on nagu äritasandi põhjanaela mõõdikud (North Star), mida ükski üksik inseneride meeskond algusest lõpuni ei oma (ettevõtte tulu, turuosa), samas kui tulemuslikkuse mõõdikud on nagu meeskonna enda SLO-d — asjad, mida selle meeskonna disainiotsused tegelikult liigutavad. Töölaud, mis raporteerib mõlemat märgistamata, kumb on kumb, kutsub esile just selle vale omistamise, mille ärahoidmiseks RBA loodi: valveinseneri süüdistamise mõõdikus, mida kontrollib sõltuvusmeeskond. Tulemuslepingute aruandlustööriistade tellimisel või ehitamisel ehitage kolmik „kui palju / kui hästi / paremini järjel“ esmaklassiliste, eraldi filtreeritavate väljadena, mitte ühe segatud KPI-na — see on sama distsipliin nagu juhtivate ja järelnäitajate eraldamine teemas [avaliku sektori KPI-d](../avaliku-sektori-kpi-d/). RBA on ka vastutusloogika, mis on teema [tasumine tulemuste eest ja sotsiaalse mõju võlakirjad](../tasumine-tulemuste-eest-ja-sotsiaalse-mõju-võlakirjad/) aluseks: tulemustasu leping saab õiglaselt maksta ainult „paremini järjel“ tulemuslikkuse mõõdiku, mitte kunagi elanikkonna näitaja eest, välja arvatud juhul, kui sekkumine on tõesti selle peamine mõjutaja.

## Lõksud

- **Programmile maksmine või selle karistamine elanikkonna näitaja järgi, mida see ei saa kontrollida**: see on just see viga, mille ärahoidmiseks RBA olemas on; jälgige alati, kas programm on elanikkonna tulemuse suur või väike panustaja, enne kui sellele tagajärgi siduda.
- **„Kui palju“ raporteerimine nii, nagu oleks see „paremini järjel“**: tegevuste loendeid (teenindatud kliendid) on kõige lihtsam koguda ja need on kõige vähem informatiivsed; nõudke, et küsimusele „kas kellelgi läheb paremini“ vastataks päris tulemusandmetega, ideaalis kontrafaktuaali suhtes (vt [kontrafaktuaalne analüüs](../kontrafaktuaalne-analüüs/)).
- **RBA näitajate käsitlemine igavesti fikseerituna**: Friedmani meetod on selgesõnaliselt iteratiivne — tsükkel „andmed, lugu, mis töötab, tegevuskava“ —, mitte ühekordne tulemuskaardi disainiharjutus.
- **Võrdlusrühma puudumine „paremini järjel“ jaoks**: enne-pärast-muutus ilma kontrafaktuaalita ajab programmi mõju segi suundumusega, mida elanikkond oleks niikuinii näidanud.

## Allikad

- Mark Friedman, *Trying Hard Is Not Good Enough: How to Produce Measurable Improvements for Customers and Communities*, Trafford Publishing, 2005.
- Clear Impact, "What is Results-Based Accountability?"
  <https://clearimpact.com/results-based-accountability/>
