# Viivituse kulu avalikes programmides (CoD)

Viivituse kulu (Cost of Delay, CoD) on avalik väärtus, mis läheb ajaühiku kohta kaotsi, kuni programm, teenus või süsteemimuudatus on *veel* tarnimata. See on selle teemarühma peamine sillamõõdik: see teisendab lause „käivitamine nihkus kuus kuud“ naeltesse nädalas või WELLBY-desse nädalas, nii et viivituse üle saab vaielda samas vääringus nagu äriloogika enda üle.

## Miks see on oluline

Reinertseni reegel — „kui mõõdate ainult üht asja, mõõtke viivituse kulu“ — kandub valitsusse peaaegu muutumatult, sest avalikud programmid on sellele ebatavaliselt avatud: äriloogika kiidetakse heaks prognoositud kasuvoo alusel, kuid voog hakkab voolama alles käivitamisel, ja iga nädal hilinemist on nädal kaotatud väärtust, mida keegi riskiregistris ei hinnasta. National Audit Office'i korduv Universal Crediti juurutamise kontroll (vt aruandeid „Rolling Out Universal Credit“, <https://www.nao.org.uk/>) illustreerib mustrit: ajakava nihkumist jälgiti ja raporteeriti, kuid seda, mitu naela nädalas maksab reformitud süsteemi *veel mitte* tarnimine järgmisele taotlejate rühmale, esitati harva pealkirjanumbrina, kuigi just see number oleks pidanud prioritiseerimist ja eskaleerimist suunama. Ilma CoD-arvuta paistab hilinenud programm tarnenõukogule ajakavaprobleemina; sellega on see väärtuse kulumise probleem aruandekohustuslikule ametnikule (accounting officer).

## Arvutus

```
CoD = tarnimata ajal ajaühiku kohta kaotatud kasu   (£ nädalas või WELLBY-d nädalas)

Viivituse kogukahju = CoD × viivituse kestus

Avalike programmide puhul liidetavad kasuvood:
  raha vabastav sääst         (pettuste ja vigade vähenemine, välditud ajutised kulud)
+ vabanenud mitterahaline võimekus (menetlejate/ametnike tunnid × täiskulu)
+ heaolukasu                  (WELLBY-d × £13 000 WELLBY kohta, HMT Green Booki
                               heaolu täiendavad juhised, 2019. aasta hindades)
```

Kodanikele suunatud teenuste puhul väljendage tulemus nii heaolus kui ka rahas — vt alusühiku kohta [heaoluga kohandatud eluaastad](../heaoluga-korrigeeritud-eluaastad/) ja selle kohta, mida hilinenud nael oleks muidu võinud rahastada, [alternatiivkulu avalikes kulutustes](../alternatiivkulu-avalikes-kulutustes/).

## Läbitöötatud näide

**Kohalik omavalitsus**: eluasemetoetuse süsteemi uuendus vähendab ülemaksete vigu £150 võrra taotluse kohta aastas 20 000 kehtiva taotluse peale.

```
Aastane kasu = 150 × 20 000 = £3 000 000 aastas
CoD = 3 000 000 / 52 ≈ £57 700 nädalas
12-kuuline juurutusviivitus maksab 52 × 57 700 ≈ £3 000 000 välditavate vigade näol.
```

**Keskvalitsuse amet**: puudetoetuse hindamise teenus, mis tarnitakse plaanitust kuus kuud (26 nädalat) hiljem, tähendab, et 200 000 taotlejat aastas ootavad otsust keskmiselt kolm nädalat kauem. Iga lisanädal rahalist ebakindlust on modelleeritud −0,0018 WELLBY (eluga rahulolu punkti) mõjuna:

```
WELLBY-kadu taotleja kohta = 3 × 0,0018 = 0,0054
Aastane WELLBY-kadu = 200 000 × 0,0054 = 1080 WELLBY-d aastas
CoD_heaolu = 1080 / 52 ≈ 20,8 WELLBY-d nädalas
CoD_raha = 20,8 × £13 000 ≈ £270 000 heaoluväärtust nädalas
```

26-nädalane viivitus „maksab“ seega ligikaudu 540 WELLBY-d — Green Booki heaoluväärtuse järgi umbes £7 miljonit —, mis raamib käivitamiskuupäeva möödalaskmise kodanike heaolu sündmuseks, mitte projektijuhtimise joonealuseks märkuseks.

## Seos tarkvaraarendusega

CoD teeb [DORA mõõdikud](../dora-mõõdikud-avaliku-väärtuse-jaoks/) ja [voomõõdikud](../voomõõdikud-valitsuse-tarnes/) rahaliselt loetavaks: torustiku läbimise aeg × CoD on raha (või heaolu), mis põleb järjekordades enne, kui see kodanikuni jõuab. Konkreetselt:

- **Prioritiseerimine**: järjestage tööjärjekord CoD ÷ kestuse järgi, mitte huvirühma staatuse järgi — tarkvaraarenduse vaste Green Booki nõudele hinnata variante väärtuse, mitte küsija järgi.
- **Hanked**: 12–18-kuulisel raamlepingu hanketsüklil on CoD; selle hinnastamine muudab kiirendatud teede kiireloomulisuse argumenti ja toidab otse [ehitada või osta](../ehitada-või-osta-valitsuses/) otsuseid, kus väärtuseni jõudmise aeg on otsustegur.
- **Kasu argument**: iga heakskiidul esitatud CoD-arv peaks uuesti ilmuma [kasu realiseerimisel](../kasu-realiseerimine/) — kui viivituse kulu oli päris, peaks kiirendatud kasu olema pärast käivitamist mõõdetav.

## Lõksud

- **Lineaarse CoD eeldamine**: mõnel avalikul teenusel on tähtajakujuline väärtus (seadusjärgne nõuetele vastavuse kuupäev — pärast kuupäeva hüppab CoD täitemenetluse riski tasemele, enne seda on see nullilähedane), mitte ühtlane nädalamäär. Liigitage kiireloomulisuse profiil enne korrutamist.
- **CoD väljunditele, mida keegi ei vaja**: viivitusel on kulu ainult siis, kui tarnimata asjal on väärtus; süsteemil, mida keegi ei kasuta, on null CoD, ükskõik kui hiljaks see jääb.
- **Viivituse ja diskonteerimise topeltarvestus**: [sotsiaalne diskontomäär](../sotsiaalne-diskontomäär/) hinnastab aega juba mitmeaastastel hindamishorisontidel; CoD on horisondisisene, operatiivne versioon nädalate ja kuude jaoks. Kasutage CoD-d ajakava nihkumise korral ja NPV nihet mitmeaastase ümberajastamise korral.

## Allikad

- Reinertsen DG, *The Principles of Product Development Flow*, Celeritas Publishing, 2009.
- HM Treasury, Green Book supplementary guidance: wellbeing. <https://www.gov.uk/government/publications/green-book-supplementary-guidance-wellbeing>
- National Audit Office, reports on Universal Credit rollout. <https://www.nao.org.uk/>
