# Heaoluga korrigeeritud eluaastad (WELLBY)

WELLBY on üks täiendav eluga rahulolu punkt standardsel 0–10 heaolu skaalal ühe inimese kohta ühe aasta jooksul. See on tervishoiuökonoomikas kasutatava QALY struktuurne analoog — üks ühik, mis võimaldab võrrelda sekkumisi, mille tulemustel pole muud ühist —, kuid ehitatud subjektiivsele heaolule, mitte kliinilistele terviseseisunditele, ja esitatud HM Treasury juhendis „Wellbeing guidance for appraisal: supplementary Green Book guidance“ (2021).

## Miks see on oluline

Kulu-tulu hindamine vajab ühist ühikut, et võrrelda noorteklubi toetust liiklusohutusprojekti ja vaimse tervise teenusega, millest ühelgi pole ühist tulemusmõõdikut. Tervishoiuökonoomika lahendas selle kliiniliste sekkumiste jaoks QALY-ga: kvaliteediga korrigeeritud eluaasta, kaalutud 0-st (surnud) 1-ni (täielik tervis). HM Treasury heaolujuhend laiendab sama loogikat mittetervishoiu avalikele kulutustele, kasutades terviseseisundi indeksi asemel tulemusredelina ONS-i ühtlustatud eluga rahulolu küsimust („Kui rahul olete üldiselt oma eluga praegu?“, vastus 0–10). WELLBY väärtusega 1 tähendab ühe inimese eluga rahulolu tõusu ühe täispunkti võrra ühe aasta jooksul (või samaväärselt kümne inimese rahulolu tõusu igaühe 0,1 punkti võrra aasta jooksul — WELLBY-d summeeruvad elanikkonna lõikes samamoodi nagu QALY-d). HM Treasury juhend seab WELLBY kohta illustratiivse rahalise väärtuse (umbes £13 000, 2019/20. aasta hindades), mis on tuletatud subjektiivse heaolu andmete ühildamisel teiste eluaasta väärtuse lähenemistega, andes hindajatele viisi rahaks arvestada tulemusi — üksilduse vähenemine, kogukonna sidusus, ligipääs rohealadele —, mida [heaolu väärtustamise](../heaolu-väärtustamine/) tehnikad said varem ainult kirjeldada, mitte võrrelda ühisel alusel tervise- või ohutuskulutustega.

## Arvutus

```
WELLBY = Δ eluga rahulolu (0–10 skaala) × aastate arv, mille jooksul muutus püsib
         (summeeritud kõigi mõjutatud inimeste lõikes)

Rahaks arvestatud heaolukasu = loodud WELLBY-d × väärtus WELLBY kohta (HMT võrdlusväärtus)

vrd QALY = Δ terviseseisundi kasulikkus (0–1 skaala) × selles seisundis elatud aastad
```

0–10 rahulolu skaala ja 0–1 QALY kasulikkuse skaala ei ole ilma teisendussammuta omavahel asendatavad; HM Treasury juhend arutleb nende kahe ühildamise üle, et näiteks QALY-des hinnatud tervisesekkumist ja WELLBY-des hinnatud sotsiaalset sekkumist ei arvestataks sama [Green Booki hindamise](../green-booki-hindamine/) sees vaikselt topelt ega jäetaks võrreldamatuks.

## Läbitöötatud näide

**Kohaliku omavalitsuse üksilduse teenus**: sõbrateenus teenindab 400 isoleeritud eakat elanikku. Järelküsitlused näitavad, et keskmine eluga rahulolu tõuseb 5,2-lt 6,0-le (0,8 punkti kasv), ja mõju püsib hinnanguliselt 2 aastat, enne kui hääbub.

```
WELLBY-d = 400 inimest × 0,8 punkti × 2 aastat = 640 WELLBY-d

Rahaks arvestatud väärtus = 640 × £13 000 = £8 320 000
```

Võrreldes programmi aastakuluga £300 000 (£600 000 2 aasta jooksul) on kasu-kulu suhe ligikaudu 8 320 000 / 600 000 ≈ **13,9 : 1** — arv, mis saab nüüd olla samas hindamistabelis tervishoiuprojekti välditud QALY kohta kuluga või transpordiprojekti sõiduaja säästuga.

**Heategevusorganisatsioon, väiksemas mahus**: kogukonna kunstiprogramm jõuab 50 osalejani, mõõdetud rahulolu kasv on 0,3 punkti, mis kestab 1 aasta.

```
WELLBY-d = 50 × 0,3 × 1 = 15 WELLBY-d
Rahaks arvestatud väärtus = 15 × £13 000 = £195 000
```

## Seos tarkvaraarendusega

- Iga kodanikele suunatud teenus, mis juba kogub eluga rahulolu või heaolu küsitlusküsimust (paljud kohalike omavalitsuste ning tervishoiu- ja hoolekandeplatvormid teevad seda, järgides ONS-i nelja standardset heaoluküsimust), saab arvutada WELLBY-sid otse olemasolevatest andmetorudest, selle asemel et tellida iga teenusemuudatuse jaoks eritellimusel majandushindamist.
- WELLBY-d annavad [sotsiaalse väärtuse seaduse](../sotsiaalse-väärtuse-seadus/) aruandluse või [sotsiaalse tulu investeeringult](../sotsiaalne-tulu-investeeringult/) jaoks ehitavatele inseneride meeskondadele riiklikult standardiseeritud, HM Treasury poolt heaks kiidetud nimetaja, vältides eritellimusel „mõjuskooride“ vohamist, mida ei saa lepingute või tarnijate vahel võrrelda.
- Kuna WELLBY-d on inimeste ja aja lõikes liidetavad, sobivad need puhtalt sellisesse elanikkonna tasandi tulemuste jälgimisse, mida kasutatakse [tulemuspõhise vastutuse](../tulemuspõhine-vastutus/) süsteemides — teenuse töölaud saab raporteerida kvartalis loodud kumulatiivseid WELLBY-sid samamoodi, nagu tervishoiusüsteem raporteerib saavutatud QALY-sid.

## Lõksud

- **Eeldus, et enda raporteeritud rahulolu kasv on täielikult sekkumisele omistatav** — ilma kontrafaktuaalita (võrdlusrühm või kontrollidega enne-pärast-disain) ei saa WELLBY kasvu üldistest suundumustest eraldada; vt [kontrafaktuaalne analüüs](../kontrafaktuaalne-analüüs/).
- **WELLBY-de ja QALY-de segamine ühte kogusummasse ilma ühildamiseta** — HM Treasury juhend ütleb selgesõnaliselt, et need kaks kasutavad erinevaid skaalasid ja erinevaid aluseks olevaid väärtusteooriaid; nende naiivne summeerimine arvestab kattuvat heaolu topelt.
- **Võrdlusväärtuse kriitikavaba kasutamine** — £ WELLBY kohta arv on riiklik keskmine hinnang tõeliste ebakindlusvahemikega; HM Treasury juhend soovitab tundlikkusanalüüsi, mitte selle käsitlemist fikseeritud vahetuskursina.

## Allikad

- HM Treasury. "Wellbeing guidance for appraisal: supplementary Green Book guidance." (2021)
  <https://www.gov.uk/government/publications/wellbeing-guidance-for-appraisal-supplementary-green-book-guidance>
- ONS. "Personal well-being user guidance" (neli standardset heaoluküsimust).
  <https://www.ons.gov.uk/peoplepopulationandcommunity/wellbeing>
- HM Treasury. "The Green Book: Central Government Guidance on Appraisal and Evaluation."
