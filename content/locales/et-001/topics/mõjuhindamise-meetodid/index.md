# Mõjuhindamise meetodid

Mõjuhindamise meetodid on statistilised ja eksperimentaalsed disainid, mida kasutatakse hindamiseks, mida poliitika või programm tegelikult põhjustas, eristatuna sellest, mis oleks juhtunud niikuinii. Ühendkuningriigi avalikus poliitikas on neli enim kasutatavat randomiseeritud kontrollkatsed (RCT), erinevuste erinevus, kalduvusskoori sobitamine (propensity score matching) ja regressiooni katkemise disain. Need on olemas, sest enamikku valitsuse sekkumisi ei saa laboris testida: te ei saa randomiseerida, milline linn saab uue bussiliini, nii nagu saate randomiseerida, milline patsient saab ravimit, ja need meetodid laenavad sama põhjusliku loogika, nõudmata alati juhuslikku määramist.

## Miks see on oluline

HM Treasury Magenta Booki kvaasieksperimentaalsete meetodite lisa A on Ühendkuningriigi valitsuse kanooniline juhend nende disainide vahel valimiseks, ja sellised asutused nagu Education Endowment Foundation ja What Works Centre for Local Economic Growth institutsionaliseerivad nende ümber ehitatud tõendite hierarhia — RCT-d, kus randomiseerimine on teostatav ja eetiline, kvaasieksperimentaalsed disainid, kus see ei ole. Meetodi valik ei ole tehniline järelmõte: see määrab, kas hindamine suudab vastata küsimusele „kas programm põhjustas selle?“ või ainult küsimusele „kas see juhtus pärast programmi algust?“ — sama küsimus, mille esitamiseks enne iga hindamise tellimist [kontrafaktuaalne analüüs](../kontrafaktuaalne-analüüs/) praktikuid sundima on loodud.

## Arvutus

```
RCT:
  Mõju = keskmine(tulemus | sekkumisrühm) − keskmine(tulemus | kontrollrühm)
  (kehtib, sest sekkumisse määramine on juhuslik)

Erinevuste erinevus (DiD):
  Mõju = [tulemus_pärast(sekkumine) − tulemus_enne(sekkumine)]
       − [tulemus_pärast(kontroll) − tulemus_enne(kontroll)]
  (nõuab „paralleelsete trendide“ eeldust: sekkumis- ja kontrollrühm oleks
   ilma sekkumiseta liikunud koos)

Kalduvusskoori sobitamine (PSM):
  1. Hinnake iga üksuse jaoks P(sekkumine = 1 | kovariaadid X) → kalduvusskoor
  2. Sobitage sekkumisüksused sarnase kalduvusskooriga sekkumiseta üksustega
  3. Mõju = keskmine(tulemus | sekkumine) − keskmine(tulemus | sobitatud kontroll)

Regressiooni katkemise disain (RDD):
  Mõju = abikõlblikkuse lävel täheldatud hüpe tulemuses,
         võrreldes üksusi vahetult üle ja vahetult alla läve
```

## Läbitöötatud näide

**Kohalik omavalitsus (erinevuste erinevus raskustes perede programmi puhul)**: tulemuseks on koolikohalolek. Sekkumispiirkonnas tõuseb kohalolek programmi perioodil 84 %-lt 89 %-le (+5 protsendipunkti); võrreldavas, kuid sekkumiseta piirkonnas tõuseb see sama perioodi jooksul 85 %-lt 87 %-le (+2 protsendipunkti). DiD mõjuhinnang: 5 − 2 = +3 protsendipunkti programmile omistatavalt. Rakendatuna sekkumispiirkonna 2000 õpilasele vastab see ligikaudu 60 täiendavale õpilasele (3 % × 2000), kes jõuavad kõrgemasse kohalolekukategooriasse — ekstrapolatsioon, mida tuleks raporteerida koos paralleelsete trendide hoiatusega, mitte täpse peaarvuna.

**Heategevusorganisatsioon (kalduvusskoori sobitamine tööalase konkurentsivõime programmi puhul)**: 300 programmis osalejat sobitatakse suurema haldusandmestiku 300 inimesega, kasutades vanuse, varasema tööhõive ja kvalifikatsioonitaseme põhjal koostatud kalduvusskoore. Kaheteistkümne kuu tööhõivemäär: sobitatud sekkumisrühm 46 %, sobitatud võrdlusrühm 33 %. PSM mõjuhinnang: 46 % − 33 % = +13 protsendipunkti programmile omistatavalt, tingimusel et ükski täheldamata segav tegur (näiteks motivatsioon) ei mõjuta nii osalemist kui ka tulemust.

## Seos tarkvaraarendusega

See, kas mõni neist disainidest on hiljem teostatav, sõltub suuresti varakult tehtud andmeinseneeria otsustest. RDD vajab täpselt salvestatud jaotusmuutujat ja tõeliselt puhast abikõlblikkuse läve; DiD vajab ajas võrreldavaid paneelandmeid nii sekkumis- kui ka võrdluspiirkondade kohta, mis tähendab järjepidevaid ühendusi süsteemide ja aastate vahel; PSM vajab rikkalikke enne sekkumist kogutud lähtekovariaatide andmeid, mitte tagantjärele rekonstrueeritud. Andmemudel, mis on algusest peale kavandatud koos [muutuse teooria](../muutuse-teooria/) ja [loogikamudeliga](../loogikamudel/) — kogudes lähtekovariaate, kuupäevi ja võrdlusrühma jaoks sobivaid kirjeid —, teeb range mõjuhindamise hiljem võimalikuks, selle asemel et nõuda kallist tagantjärele rabelemist. Vt [mõjuhindamine versus protsessihindamine](../mõjuhindamine-versus-protsessihindamine/) täiendava küsimuse kohta, millele need meetodid üksi ei vasta.

## Lõksud

- **RCT pealesurumine seal, kus see on teostamatu või ebaeetiline**, või vastupidi, kvaasieksperimentaalse disaini mitte kunagi kaalumine, kui tõeline võimalus selleks — poliitika lävi, järkjärguline juurutamine — oli olemas ja jäi kasutamata.
- **Paralleelsete trendide eelduse eiramine DiD-s.** Kui võrdluspiirkond lahknes sekkumispiirkonnast juba enne sekkumist, on kahe punkti võrdlus saastunud; kontrollige eeltrende, mitte ainult enne-pärast-seisu.
- **PSM-is ainult täheldatud kovariaatide järgi sobitamine.** Täheldamata valik, näiteks osaleja motivatsioon, võib hinnangut kallutada isegi siis, kui täheldatud kovariaadid on hästi tasakaalus.
- **Jaotusmuutujaga manipuleerimine RDD-s.** Kui inimesed saavad oma skoori mõjutada nii, et see langeb vahetult abikõlblikkuse läve sisse, ei eralda katkemine enam põhjuslikku mõju.

## Allikad

- HM Treasury, Magenta Book (2020), Annex A: Quasi-Experimental Methods. <https://www.gov.uk/government/publications/the-magenta-book>
- What Works Centre for Local Economic Growth, evidence review methodology. <https://whatworksgrowth.org/>
- Education Endowment Foundation, evaluation guidance. <https://educationendowmentfoundation.org.uk/>
