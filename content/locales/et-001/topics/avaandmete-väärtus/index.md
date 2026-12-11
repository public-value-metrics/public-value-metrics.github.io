# Avaandmete väärtus

Avaandmete väärtus on probleem hinnata, kui palju valitsuse ja avalikud andmed on väärt, kui neil puudub hind: neid ei müüda, nii et puudub tulurida, kuid nende avaldamine (ilmavaatlused, ühistranspordi sõiduplaanid, postiindeksite piirid, äriregistrid) tekitab tõendatavalt hilisemat majandus- ja sotsiaalset tegevust. Selle hea väärtustamine on oluline, sest nii „avaldamine on tasuta“ kui ka „see on väärtusetu“ on valed, ja tarkvarainsener, kes otsustab, kas avada API või andmestik, vajab paremat argumenti kui kumbki neist.

## Miks see on oluline

Enim tsiteeritud ülalt-alla hinnang pärineb McKinsey Global Institute'i 2013. aasta aruandest „Open data: Unlocking innovation and performance with liquid information“, mis hindas avaandmete potentsiaalseks aastaseks väärtuseks seitsmes valdkonnas — haridus, transport, tarbekaubad, elekter, nafta ja gaas, tervishoid ning tarbijarahandus — globaalselt $3–5 triljonit aastas, selliste mehhanismide kaudu nagu suurem läbipaistvus, pakkumise ja nõudluse tõhusam sobitamine ning andmetele ehitatud uute toodete ja teenuste võimaldamine. See arv on stsenaariumihinnang, mitte mõõdetud tulemus, ja seda tsiteeritakse rutiinselt valesti, nagu oleks see tulu, mida valitsus saaks otse kätte saada, kuigi väärtus koguneb peamiselt andmeid kasutavatele kolmandatele osapooltele — ettevõtetele, teadlastele, kodanikele —, mis ongi andmete avamise, mitte müümise mõte. Ühendkuningriigi Open Data Institute, mille asutasid 2012. aastal Sir Tim Berners-Lee ja Sir Nigel Shadbolt, on sestpeale koostanud hulga detailsemaid, alt-üles juhtumiuuringuid — sektori ja andmestiku kaupa —, mis on päris äriloogika jaoks palju kasulikumad kui McKinsey pealkirjanumber, sest need näitavad väärtuse loomise mehhanismi, mitte ainult selle koondsuurust.

## Arvutus

Avaandmetel puudub turuhind, nii et väärtustamismeetodid asendavad seda; korduvad kolm lähenemist, millest ükski ei piisa üksi:

```
1. Välditud kulu / asenduskulu meetod:
   väärtus ≈ see, mida kasutajad oleksid maksnud samaväärsete andmete
   ise tootmise või litsentsimise eest — alampiir, eirab väärtust,
   mille loovad kasutusviisid, mida algne tootja ei osanud oodata

2. Turuanaloogi / hilisema tegevuse meetod:
   väärtus ≈ andmetele ehitatud ettevõtete/teenuste teenitud tulu või
   sääst (nt avatud kaardi- ja liiklusandmetele ehitatud navigatsiooni-
   rakendused) — tabab päris majandustegevust, kuid seda on raske
   puhtalt omistada andmete avaldamisele endale (vt additionality-and-deadweight)

3. Tingimusliku / väljendatud eelistuse meetod:
   väärtus ≈ see, mida kasutajad ütlevad, et maksaksid, või aeg, mida
   see nende sõnul säästab — vt stated-preference-valuation üldise
   meetodi ja selle kallutatuste kohta

Ükski neist ei anna nii puhast arvu kui turuhind; usaldusväärsed
avaandmete äriloogikad trianguleerivad kahe või enama vahel ja
ütlevad selgelt, milline mehhanism tööd teeb.
```

## Läbitöötatud näide

**Illustratiivne riiklike kaardi-/aadressiandmete avaldamine** (metoodika ODI-stiilis juhtumiuuringute järgi, arvud illustreerivad suurusjärku, mida sellised uuringud tavaliselt leiavad):

```
Välditud kulu hinnang:
  Ettevõtted, kes litsentsiksid muidu samaväärseid aadressisobitusandmeid
  kommertslikult, hinnangulise keskmise litsentsikuluga £4000 aastas,
  hinnanguliselt 15 000 VKE peale, kes kasutavad nüüd tasuta avaandmestikku
  = 15 000 × £4000 = £60 000 000 aastas ainuüksi välditud litsentsikulu

Hilisema tegevuse hinnang (spekulatiivsem, vajab kontrafaktuaali):
  Uued kättetoimetamise marsruutimise ja logistikatooted, mis on ehitatud
  avaandmetele ja mida ilma nendeta ei oleks või mis oleksid oluliselt
  halvemad — nõuab võrdlust kontrafaktuaaliga, kus andmed jäävad suletuks
  või kommertslikult litsentsituks (counterfactual-analysis), sest osa
  sellest tegevusest toimuks niikuinii tasulistel andmetel kõrgema hinnaga,
  mis on „avamisega loodud väärtuse“ mõttes surnud kaal

Kaitstav äriloogika raporteerib välditud kulu arvu kindla alampiirina
ja käsitleb hilisema tegevuse arvu ülempiiri stsenaariumina, mitte
faktina.
```

## Seos tarkvaraarendusega

Inseneride jaoks on praktiline avaandmete väärtuse küsimus tavaliselt kitsam kui riiklikud pealkirjanumbrid: kas selle konkreetse API või andmestiku avamine (selle asemel, et hoida seda partnerluslepingu taga) suurendab taaskasutust piisavalt, et õigustada selle avaliku liidesena dokumenteerimise, versioonimise ja toetamise jooksvat kulu? See hoolduskulu on päris ja on vaste [valitsus kui platvorm](../valitsus-kui-platvorm/) teema „ehita üks kord, taaskasuta sageli“ ökonoomikale — need kaks teemat on lähedased sugulased, üks jagatud koodi ja taristu, teine jagatud andmete kohta. Iga avaandmete väärtuse väidet tuleks enne äriloogikasse panemist kontrollida teema [täiendavus ja surnud kaal](../täiendavus-ja-surnud-kaal/) järgi: tegevus, mis oleks toimunud niikuinii kommertslikult litsentsitud andmetel, ei ole väärtus, mille lõi *avamine*.

## Lõksud

- **McKinsey $3–5 triljoni arvu tsiteerimine Ühendkuningriigi-spetsiifilisena või selle andmestiku osana**: see on 2013. aasta globaalne seitsme sektori stsenaariumihinnang — selle kasutamine täpse kordajana ühe riikliku andmestiku jaoks esitab arvu olemust valesti.
- **Kontrafaktuaali puudumine**: au võtmine kogu avaandmetele ehitatud hilisema majandustegevuse eest, küsimata, kui suur osa sellest oleks toimunud niikuinii tasulistel või litsentsitud andmetel kõrgema hinnaga (vt [täiendavus ja surnud kaal](../täiendavus-ja-surnud-kaal/) ja [kontrafaktuaalne analüüs](../kontrafaktuaalne-analüüs/)).
- **Tootmiskulu ja loodud väärtuse segiajamine**: andmestik, mille kogumine oli kallis, ei ole avaldamiseks automaatselt väärtuslik, ja odav ei ole automaatselt madala väärtusega — väärtus järgib hilisemat kasutust, mitte varasemat kulu.
- **„Avatuse“ jooksva hoolduskulu eiramine**: ühekordse CSV-väljavõtte avaldamine ei ole sama kohustus kui dokumenteeritud, versioonitud ja toetatud avatud API käitamine — viimase alarahastamine pärast käivitamisteadet on levinud ebaõnnestumise viis.

## Allikad

- McKinsey Global Institute, "Open data: Unlocking innovation and performance with liquid information" (2013). <https://www.mckinsey.com/business-functions/mckinsey-digital/our-insights/open-data-unlocking-innovation-and-performance-with-liquid-information>
- Open Data Institute. <https://theodi.org/>
