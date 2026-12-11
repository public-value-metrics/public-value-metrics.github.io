# Sotsiaalse kapitali mõõdikud

Sotsiaalse kapitali mõõdikud kvantifitseerivad võrgustikke, usaldust ja kodanikuosalust, mis võimaldavad kogukondadel ja institutsioonidel tõhusalt toimida — „sidekude“, millel pole üheski bilansis rida, kuid mis olemasolu korral kulusid ja hõõrdumist nähtavalt vähendab ning puudumisel nähtavalt suurendab. Kaasaegne raamistus pärineb Robert Putnami raamatust „Bowling Alone“ (2000), mis eristas siduvat kapitali (sidemed sarnase rühma sees) ühendavast kapitalist (sidemed erinevate rühmade vahel); Ühendkuningriigi Office for National Statistics on sestpeale loonud alalise näitajate kogumi selle riiklikuks jälgimiseks.

## Miks see on oluline

Putnami keskne empiiriline väide — dokumenteeritud USA kodanikuühenduste liikmeskonna, kirikus käimise ja ametiühingutes osalemise vähenemisega kahekümnenda sajandi lõpul — oli, et sotsiaalne kapital ennustab tulemusi, mida tavapärane majandusteadus vaevalt seletab: väiksem kuritegevus, parem laste heaolu, tõhusam kohalik omavalitsus, kiirem majanduslik taastumine pärast šokke. Siduv kapital (tugevad sidemed tihedalt seotud rühma sees) on hea vastastikuseks toeks, kuid võib kivistuda sissepoole pöördumiseks; ühendav kapital (nõrgemad sidemed erinevate rühmade vahel) on see, mis tavaliselt korreleerub juurdepääsuga võimalustele, teabevooga ja institutsionaalse usaldusega. ONS võttis seda piisavalt tõsiselt, et ehitada riiklik näitajate raamistik — tema sari „Social Capital in the UK“ (<https://www.ons.gov.uk/peoplepopulationandcommunity/wellbeing/bulletins/socialcapitalintheuk/latest>) jälgib nelja sammast: isiklikud suhted, sotsiaalse võrgustiku tugi, kodanikuosalus ning usaldus ja koostöönormid, millest igaüks on ehitatud väljakujunenud küsitlusküsimustest (Community Life Survey, Understanding Society). Avaliku sektori digiteenuste jaoks on sotsiaalne kapital kahekordselt asjakohane: see on nii tulemus, mida mõned programmid püüavad üles ehitada (kogukonna vastupanuvõime rahastus, sotsiaalne retsept), kui ka sisend, mis määrab, kui hästi teenus tegelikult kasutusele võetakse — kõrge usalduse ja hea võrgustikuga kogukonnas käivitatud teenus levib suust suhu viisil, mida identne teenus madala usaldusega piirkonnas ei tee.

## Arvutus

```
ONS-i nelja samba raamistik (näitajad, illustratiivsed):

Isiklikud suhted:             % kellel on kriisis keegi, kellele toetuda
Sotsiaalse võrgustiku tugi:   % kes saaksid vajadusel sõpradelt/perelt raha laenata
Kodanikuosalus:               % kes tegid viimase 12 kuu jooksul vabatahtlikku tööd või kodanikutegevust
Usaldus ja koostöönormid:     % kes nõustuvad, et „enamikku inimesi võib usaldada“

ONS ei avalda ühtegi koondskoori — sambaid raporteeritakse teadlikult
eraldi, sest nende koondamine üheks indeksiks peidaks, milline konkreetne
sammas on nõrk.

Putnami siduva/ühendava jaotus (raamistik, mitte valem):
  siduv kapital ≈ sidemete tihedus homogeense rühma sees
  ühendav kapital ≈ sidemete sagedus/tugevus erinevate rühmade vahel
```

## Läbitöötatud näide

**Naabruskonna sotsiaalse kapitali hetkeülevaade**: Community Life Survey stiilis kohaliku piirkonna küsitlus leiab, et 78 %-l on kriisis keegi, kellele toetuda (isiklikud suhted), 61 % saaks vajadusel raha laenata (võrgustiku tugi), 24 % tegi möödunud aastal vabatahtlikku tööd (kodanikuosalus) ja 41 % nõustub, et „enamikku inimesi võib usaldada“ (usaldus ja normid) — võrreldes riiklike keskmistega vastavalt ligikaudu 85 %, 70 %, 30 % ja 45 % (illustratiivne, kalibreerige kehtiva ONS-i bülletääni järgi). Piirkond jääb alla igas sambas, kuid kõige teravamalt usalduses (41 % vs. 45 % riiklikult, 4-punktine lõhe) ja kodanikuosaluses (24 % vs. 30 %, 6-punktine lõhe) — tuues esile kodanikuosaluse, mitte usalduse, kui suurima suhtelise puudujäägi, mis väärib sihitud investeeringut (näiteks kogukonnatoetuste programm), mitte üldist „usalduse loomise“ algatust.

**Siduv vs. ühendav, teenuse disain**: tööhõiveprogramm tihedalt seotud kogukonnas leiab, et suunamised levivad kogukonna sees kiiresti (kõrge siduv kapital: sõna levib päevadega), kuid programm ei jõua hästi selle võrgustiku väliste elanikeni (madal ühendav kapital: kasutuselevõtt väljaspool põhikogukonda on kuude möödudes nullilähedane). Sellest tulenev lahendus ei ole „rohkem turundust“, vaid teadlikult ühendavate sidemete ehitamine — partnerlus organisatsioonidega, mis asuvad olemasolevast võrgustikust *väljaspool*, sest siduv kapital üksi ei suuda ühendava kapitali probleemi lahendada.

## Seos tarkvaraarendusega

- Digiplatvormid, mis vahendavad vastastikust abi, vabatahtlikku tööd või kogukonnatoetusi (näiteks „kohaliku ühendaja“ teenus), ehitavad sõna otseses mõttes ühendava kapitali taristut; nende edumõõdik peaks olema loodud ühenduste võrgustiku mitmekesisus, mitte ainult tehingute arv — vt [valitsus kui platvorm](../valitsus-kui-platvorm/) laiema mustri kohta taristust, millele teised väärtust ehitavad.
- Kui programmi muutuse teooria sihib sotsiaalset kapitali selgesõnaliselt tulemusena (kogukonna vastupanuvõime fond, sotsiaalse retsepti teenus), peaksid tema [muutuse teooria](../muutuse-teooria/) ja [loogikamudel](../loogikamudel/) nimetama konkreetse samba (usaldus, kodanikuosalus, võrgustiku tugi), mida see loodab liigutada, mitte eristamata „kogukonna ehitamise“ tulemust, mida ei saa ONS-i lähtetaseme suhtes mõõta.
- Sotsiaalse kapitali näitajad on kasulik võrdsuse lääts [mitmekordse puuduse indeksi](../mitmekordse-puuduse-indeks/) kõrval: piirkond võib olla sissetuleku poolest puudust kannatav, kuid sotsiaalselt rikas, või vastupidi, ja need kaks osutavad väga erinevatele sekkumistele.

## Lõksud

- **ONS-i nelja samba kokkusurumine üheks koondskooriks** — ONS teadlikult seda ei tee; üks number peidab, milline konkreetne sammas madalat tulemust põhjustab, ja keskmistamine varjab kogukonda, mis on kõrge usaldusega, kuid kodanikuna passiivne, võrreldes vastupidisega.
- **Eeldus, et sotsiaalne kapital on alati hea** — tihe siduv kapital sissepoole pöördunud rühmas võib aktiivselt vastu seista välistele institutsioonidele (sealhulgas valitsuse teenustele); Putnami enda analüüs käsitleb siduvat ja ühendavat kapitali erinevate hüvedena, millel on erinevad, mõnikord vastuolulised mõjud.
- **Küsitluspõhiste sotsiaalse kapitali mõõdikute kasutamine reaalajas operatiivmõõdikuna** — aluseks olevad küsitlused (Community Life Survey, Understanding Society) toimuvad kord aastas või harvemini; käsitlege sotsiaalse kapitali andmeid aeglaselt liikuva kontekstinäitajana, mitte millegi sellisena, mida teenuse töölaud saab iga nädal uuendada.

## Allikad

- Putnam RD. "Bowling Alone: The Collapse and Revival of American Community." Simon & Schuster, 2000.
- ONS. "Social capital in the UK: bulletins."
  <https://www.ons.gov.uk/peoplepopulationandcommunity/wellbeing/bulletins/socialcapitalintheuk/latest>
- Department for Digital, Culture, Media & Sport. "Community Life Survey" (annual).
