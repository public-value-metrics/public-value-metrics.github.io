# Avaliku sektori küberturvalisuse väärtus

Avaliku sektori küberturvalisuse väärtus on riski vähendamise hinnastamise distsipliin: kui palju on väärt muuta kodanike andmete leke vähem tõenäoliseks, arvestades, et turvakulutused ei tooda toimides nähtavat väljundit, kuid ebaõnnestudes väga nähtava? Toetuste-, tervise- või maksuandmeid hoidva teenuse puhul on just see omadus „toimides nähtamatu“ põhjus, miks see vajab selgesõnalist väärtusargumenti, mitte ainult nõuetele vastavuse linnukest.

## Miks see on oluline

Ühendkuningriigi National Cyber Security Centre'i küberhindamisraamistik (Cyber Assessment Framework, CAF) annab avaliku sektori organisatsioonidele struktureeritud viisi muuta turvalisus hinnatavaks, tulemuspõhiseks distsipliiniks, mitte kontrollnimekirjaks: see määratleb neli kõrgetasemelist eesmärki (turvariski juhtimine, kaitse küberrünnete eest, küberturvasündmuste tuvastamine ja intsidentide mõju minimeerimine), mis on jagatud toetavateks tulemusteks, mille järgi süsteemi omanikku saab hinnata, samas vaimus nagu [digitaalse teenusestandardi](../digitaalne-teenusestandard/) 9. punkt („looge turvaline teenus, mis kaitseb kasutajate privaatsust“). Sellel, mille eest CAF-hindamine kaitseb, on dokumenteeritud hinnasilt: IBM-i Cost of a Data Breach Report jälgib keskmist leketekulu sektorite kaupa ja on järjekindlalt leidnud, et avalik sektor on vahemiku madalamas otsas võrreldes rahanduse või tervishoiuga — viimased väljaanded panevad avaliku sektori keskmiseks umbes $2,6–2,9 miljonit lekke kohta —, kuid „madalam kui rahanduses“ ei ole „madal“, ja valitsuse lekked kannavad kulusid, mida aruande arvud täielikult ei kajasta: kodanike usalduse kaotus digikanalite vastu, mis pärsib [digitaalset kasutuselevõttu](../kanalivahetuse-säästud/), millest kanalinihke äriloogikad sõltuvad, ning poliitiline ja õiguslik kulu andmete paljastamisest, mida riik sundis kodanikke üldse üle andma.

## Arvutus

Turvainvesteeringut väärtustatakse samamoodi nagu mis tahes riski vähendamise kulutust: oodatava kahju vähenemisena, kasutades klassikalist riskijuhtimise samasust.

```
Aastane oodatav kahju (ALE) = ühekordne oodatav kahju (SLE)
                              × aastane esinemissagedus (ARO)

Turvameetme väärtus =
  ALE_enne_meedet − ALE_pärast_meedet − meetme aastakulu

Meedet tasub rahastada, kui:
  (ALE_enne − ALE_pärast) > meetme aastakulu

CAF-hindamine ei anna otse tõenäosust, kuid teenuse
CAF-tulemusprofiil (millised toetavad tulemused on „saavutatud“,
„osaliselt saavutatud“ või „saavutamata“) on mõistlik asendussisend
ARO hindamiseks — süsteemil, millel on haldamata privilegeeritud
ligipääs või testimata intsidentidele reageerimise plaan, on
realistlik ARO oluliselt kõrgem kui süsteemil, kus mõlemad on paigas.
```

## Läbitöötatud näide

**Maakonnanõukogu juhtumihaldussüsteem, mis hoiab 40 000 elaniku sotsiaalhoolekande andmeid**:

```
Ühekordne oodatav kahju (lekke kulu), kasutades avaliku sektori
keskmist hiljutisest IBM Cost of a Data Breach Reportist ≈ £2,1 mln
(konverteeritud suurusjärgu arv — tuletage alati uuesti kehtivast
aruande väljaandest, mitte ärge kasutage fikseeritud numbrit uuesti)

Praegune ARO (haldamata privilegeeritud ligipääs, testimata
intsidentidele reageerimine, sisemise CAF-enesehindamise järgi,
mis näitab mitut „saavutamata“ tulemust) ≈ hinnanguliselt 8 % aastas
  ALE_enne = £2,1 mln × 0,08 = £168 000 aastas

Kavandatud meede: privilegeeritud ligipääsu haldus + testitud
intsidentidele reageerimise plaan, mis viib asjakohased CAF-tulemused
olekusse „saavutatud“, hinnanguliselt vähendab ARO 3 %-le aastas
  ALE_pärast = £2,1 mln × 0,03 = £63 000 aastas

Meetme aastakulu (tööriistad + protsess + testimine) = £45 000

Meetme väärtus = (168 000 − 63 000) − 45 000 = £60 000 aastas
  neto positiivne — rahastage. Aritmeetika näitab ka, et meedet
  tasuks rahastada ka peaaegu kolmekordse kulu juures, ja just
  selline tundlikkuskontroll peaks saatma iga hinnangulistel
  tõenäosustel põhinevat ALE arvu.
```

## Seos tarkvaraarendusega

Insenerid omavad enamikku ALE võrrandi hoobadest: ligipääsukontrolli disain, sõltuvuste ja paikade hügieen, logimise ja tuvastamise katvus ning intsidentidele reageerimise tööriistad liigutavad kõik otse ARO liiget, mistõttu CAF-hindamine meenutab sama palju tehnilise arhitektuuri ülevaatust kui poliitikaauditit. See on [tehniline võlg kui avaliku väärtuse kulumine](../tehniline-võlg-kui-avaliku-väärtuse-kulumine/) selle kõige teravamal kujul — paikamata, jälgimata ja halva ligipääsukontrolliga süsteemid on võlg, mille intressimakse on sabarisk, mitte ühtlane pidurdus —, ja see tuleks ühildada teemaga [omamise kogukulu valitsuse IT-s](../omamise-kogukulu-valitsuse-it-s/), et turvakulutusi ei käsitletaks süsteemi tegelikust käituskulust eraldi. See on ka otsene sisend [raha eest saadava väärtuse](../raha-eest-saadav-väärtus/) hindamistesse Green Booki alusel: riskiga korrigeeritud kulu on iga variantide hindamise „kulu“ poole osa, mitte lõpus külge poltitud järelmõte.

## Lõksud

- **CAF-enesehindamise käsitlemine turvalisuse endana**: lõpetatud hindamine kirjeldab turvaseisundit; see ei loo seda — väärtus on saavutatud tulemustes, mitte dokumendis.
- **Globaalsete keskmiste lekkekulude kasutamine kohaliku hinnanguna ilma kohanduseta**: IBM-i arvud on keskmised suurtest ja mitmekesistest valimitest; väikese kohaliku omavalitsuse realistlik ühekordne oodatav kahju on harva sama mis riikliku ministeeriumi oma.
- **Sabariski psühholoogia eiramine investeerimisotsustes**: madal aastane tõenäosus muudab turvakulutuste lõputu edasilükkamise lihtsaks, kuni aastani, mil see enam ei õnnestu — ALE arvutuse tundlikkuse testimine ARO vahemiku suhtes, nagu läbitöötatud näites, töötab sellele vastu.
- **Ainult IBM-stiilis lekkekulu, mitte usalduskulu arvestamine**: leke, mis vähendab kodanike valmisolekut digikanaleid kasutada, õõnestab [kanalinihke säästude](../kanalivahetuse-säästud/) argumenti veel aastaid hiljem — kulu, mida lekkekulu hinnangutesse harva arvatakse.

## Allikad

- National Cyber Security Centre, Cyber Assessment Framework. <https://www.ncsc.gov.uk/collection/caf>
- IBM, Cost of a Data Breach Report. <https://www.ibm.com/reports/data-breach>
- GOV.UK Service Manual, service standard, point 9: create a secure service which protects users' privacy. <https://www.gov.uk/service-manual/service-standard/point-9-create-a-secure-service>
