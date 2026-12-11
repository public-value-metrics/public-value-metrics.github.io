# Jaotuslik kaalumine

Jaotuslik kaalumine korrigeerib kulu või kasu rahalist väärtust vastavalt sellele, kes selle saab, lähtudes põhimõttest, et lisanael on vaesele leibkonnale rohkem väärt kui rikkale. HM Treasury Green Book pakub selle kaalumise rakendamiseks selge meetodi, mis tugineb sissetuleku kahanevale piirkasulikkusele, nii et hindamised ei käsitleks vaikimisi jõukaima detsiili teenitud naela sama väärtuslikuna kui vaeseima teenitud naela.

## Miks see on oluline

Tavaline kulu-tulu analüüs liidab naelu küsimata, kelle naelad need on, ja eeldab sellega kaudselt, et nael on kõigile sama väärt — eeldus, mida majandusteadlased on ammu teadnud valena. Leibkond, kes teenib £15 000 aastas, kogeb £1000 kasu väga teisiti kui leibkond, kes teenib £150 000 aastas, sest sissetuleku piirkasulikkus langeb sissetuleku kasvades. Kaalumata jättes eelistab tavaline hindamine süstemaatiliselt sekkumisi, mis toovad kasu jõukamatele, niigi paremal järjel olevatele rühmadele, sest nende suurem ostujõud paisutab neile jõudva kasu rahalist väärtust (pargi uuendamine kallite elamute lähedal „näitab“ suuremat kinnisvara väärtuse kasu kui sama uuendus odavate elamute lähedal, puhtalt seepärast, et hinnad on kõrgemad, mitte seepärast, et heaolu kasv oleks suurem).

Green Booki täiendavad juhised jaotusliku analüüsi kohta, mida tugevdati pärast seda, kui Treasury 2020. aasta ülevaade vastas kriitikale, et hindamismetoodika eelistas süstemaatiliselt Londonit ja Kagu-Inglismaad, esitavad formaalse kaalumisviisi, mis põhineb sissetuleku piirkasulikkuse elastsuse eeldusel ligikaudu 1,3 — see tähendab, et sissetuleku kahekordistumine vähendab lisanaela piirväärtust ligikaudu poole võrra (täpsemalt 2^-1,3 ≈ 0,41 korda). See ei ole ümardamise korrektsioon: selle rakendamine võib muuta seda, kumb kahest konkureerivast programmist näitab suuremat nüüdispuhasväärtust, eriti kui võrrelda vähekindlustatud piirkonda koondunud sekkumist kogu elanikkonna peale jaotatud sekkumisega.

## Arvutus

Green Booki jaotuslik kaal kasu naelale, mis langeb sissetulekutasemega y leibkonnale, võrreldes naelaga riikliku keskmise sissetuleku ȳ juures:

```
Kaal(y) = (ȳ / y)^e

kus:
  y  = leibkonna sissetulek (või mõjutatud rühma sissetulek)
  ȳ  = keskmine (võrdlus-) leibkonna sissetulek
  e  = sissetuleku piirkasulikkuse elastsus (Green Book: ligikaudu 1,3)
```

Kaalude rakendamine netokasule:

```
Kaalutud kasu = Σ [kaalumata kasu rühmale i × Kaal(y_i)]
```

Rühm, kes teenib poole riiklikust keskmisest (y = 0,5ȳ), saab kaalu (1/0,5)^1,3 = 2^1,3 ≈ 2,46 — iga sellele rühmale langev kasu nael loeb ligikaudu 2,46 korda nii palju kui nael keskmise sissetulekuga leibkonnale.

## Läbitöötatud näide

**Kaks konkureerivat kohalikku programmi**, kummagi kaalumata netokasu £2 miljonit aastas, konkureerivad sama piirkondliku kasvufondi pärast:

- *Programm A*: ettevõtlustoetuse skeem jõukas linnas, leibkonna keskmine sissetulek £45 000 (umbes 1,3 korda eeldatud riiklik keskmine £35 000).
- *Programm B*: oskuste programm vähekindlustatud linnaosas, leibkonna keskmine sissetulek £18 000 (umbes 0,51 korda riiklik keskmine).

```
Kaal(A) = (35 000 / 45 000)^1,3 = (0,778)^1,3 ≈ 0,72
Kaal(B) = (35 000 / 18 000)^1,3 = (1,944)^1,3 ≈ 2,53

Kaalutud kasu A = £2 000 000 × 0,72 = £1,44 miljonit
Kaalutud kasu B = £2 000 000 × 2,53 = £5,06 miljonit
```

Kaalumata on kaks programmi viigis. Jaotusliku mõju järgi kaalutuna on programmi B kasu üle kolme korra suurem — tulemus, mis pöörab rahastamissoovituse ümber ja peegeldab Green Booki selget eesmärki nõuda kaalumise näitamist, mitte ainult kaalumata kasu-kulu suhet.

**Heategevusliku toetuse jaotamine**: rahastaja, kes võrdleb £500 000 toetust, mis jõuab 1000 madala sissetulekuga leibkonnani (kaal ≈ 2,0, kaalutud väärtus £1 miljoni ekvivalent), sama £500 000-ga, mis jõuab 1000 keskmise sissetulekuga leibkonnani (kaal ≈ 1,0, kaalutud väärtus £500 000 ekvivalent), peaks näitama jaotuslikku argumenti oma juhatuse dokumendis selgesõnaliselt, mitte jätma seda järeldada.

## Seos tarkvaraarendusega

Jaotuslik kaalumine ilmub tarkvara tarnemõõdikutes harva otse, kuid see peaks kujundama, kuidas inseneri- ja andmemeskonnad mõõtmist ja sihtimist kavandavad:

- Mõjutöölaua või kasukalkulaatori ehitamisel näidake mõjutatute sissetuleku- või puuduseprofiili, mitte ainult koondkasu — koondnäitajad ilma jaotusliku liigenduseta peidavad just ülal näidatud ümberpöördumise.
- Siduge teenusedisaini sihtimisloogika samade puuduseandmetega, mida kasutab Green Book — vt [mitmekordse puuduse indeks](../mitmekordse-puuduse-indeks/) —, et digiteenuse haaret saaks hinnata nii õigluse kui ka tõhususe järgi (vaieldav neljas E teemas [raha eest saadav väärtus](../raha-eest-saadav-väärtus/)).
- Kui algoritm jaotab nappi ressurssi (vastuvõtuajad, menetlejate aeg, toetus), taastoodab kaalumata eesmärgifunktsioon „maksimeeri kogukasu“ oma ülesehituselt täpselt sama kallutatuse, mille parandamiseks Green Booki kaalumine olemas on — märkige see poliitika omanikele enne optimeerimist selgesõnaliselt ära.

## Lõksud

- **Jaotuslike kaalude ebajärjekindel rakendamine portfellis.** Ühe programmi kasude kaalumine ilma selle võrdlusaluse kaalumiseta annab kallutatud, mitte õiglasema võrdluse; Green Book nõuab võrdset kohtlemist.
- **Kinnisvara- või turuväärtuste kasutamine heaolu asendusnäitajana ilma korrektsioonita.** Turuhinnad on ise moonutatud olemasolevast sissetulekute ebavõrdsusest, mida jaotuslik kaalumine just parandada püüab — korrigeerimata turuväärtuste kasutamine võib kallutatust topelt arvestada.
- **Rühmasisese varieeruvuse eiramine.** Kaalumine piirkonna keskmise sissetuleku järgi (nt mitmekordse puuduse indeksi detsiil) võib valesti esitada üksikisikuid, kes ei vasta oma piirkonna keskmisele; kasutage kõige peenemat mõistlikult kättesaadavat sissetulekuandmestikku.
- **Elastsuse 1,3 käsitlemine universaalse konstandina.** Green Book ise märgib, et see on hinnang usutava vahemikuga; testige suuri otsuseid alternatiivsete elastsustega, selle asemel et pidada 1,3 täpseks.

## Allikad

- HM Treasury, "The Green Book: Central Government Guidance on Appraisal and Evaluation", ja täiendavad juhised jaotusliku mõju kohta (2022. aasta väljaanne).
  <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- HM Treasury, "Green Book Review 2020: Findings and Response" (vastus piirkondliku kallutatuse kriitikale).
  <https://www.gov.uk/government/publications/green-book-review-2020-findings-and-response>
- Fujiwara D, Campbell R. "Valuation Techniques for Social Cost-Benefit Analysis." HM Treasury/DWP, 2011 (taust sissetuleku piirkasulikkuse elastsuse hinnangute kohta).
