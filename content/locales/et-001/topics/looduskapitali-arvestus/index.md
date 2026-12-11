# Looduskapitali arvestus

Looduskapitali arvestus seab keskkonna samale alusele mis tahes muu riigi või organisatsiooni varaga: see mõõdab loodusvarade (metsad, mullad, jõed, märgalad, atmosfäär) varu ja nende pakutavate teenuste (süsiniku sidumine, üleujutuskaitse, puhkus, toit) voogu nii füüsilistes kui ka rahalistes ühikutes, nii et keskkonna kahanemine paistab otsustamises samamoodi välja nagu finantskapitali kulumine. Ühendkuningriik on selle süsteemse tegemise poolest üks kaugemale jõudnud valitsusi, ajendatuna 25-aastasest keskkonnakavast (2018) ja ellu viiduna ONS-i Ühendkuningriigi looduskapitali arvepidamise ning HM Treasury Green Booki täiendavate juhiste kaudu.

## Miks see on oluline

Tavapärane arvestus — nii ettevõtete kui ka valitsuste oma — käsitleb metsa väärtusetuna seni, kuni see raiutakse ja müüakse puiduna, ning siis saab sellest SKP. Looduskapitali arvestus on olemas selle lõhe sulgemiseks: Ühendkuningriigi 25-aastane keskkonnakava kohustas valitsust juurutama looduskapitali mõtteviisi kogu poliitikas, sõnastades selgesõnaliselt ambitsiooni olla „esimene põlvkond, kes jätab keskkonna paremasse seisu, kui ta selle leidis“. ONS on sestpeale avaldanud igal aastal Ühendkuningriigi looduskapitali arvepidamist (<https://www.ons.gov.uk/economy/environmentalaccounts/bulletins/uknaturalcapitalaccounts/latest>), mis hindab ökosüsteemiteenuste rahalist väärtust — metsades puhkamisest linnahaljastuse tervisekasude ja turbaalade süsinikuvaruni —, kasutades sama rahvamajanduse arvepidamise raamistikku, mida kasutatakse toodetud kapitali puhul, nii et looduskapital saab lõpuks olla samas bilansis teede, hoonete ja seadmetega. HM Treasury looduskapitali lähenemise juhend (Enabling a Natural Capital Approach, ENCA), mis täiendab Green Booki (<https://www.gov.uk/government/publications/enabling-a-natural-capital-approach-enca-guidance>), kirjeldab, kuidas hindajad peaksid äriloogikates keskkonnakulusid ja -kasusid väärtustama, nii et teeprojekti, mis hävitab põlismetsa, ja üleujutusprojekti, mis taastab märgala, saab võrrelda järjepidevates rahalistes mõistetes, selle asemel et ühel oleks number ja teisel lõik reservatsioone.

## Arvutus

```
Ökosüsteemiteenuse vara väärtus = vara pakutavate teenuste voo NPV

Vara väärtus = Σ (t = 1 kuni T) [aastase teenusevoo väärtus_t / (1 + r)^t]

kus:
  teenusevoo väärtus_t = teenuse kogus aastal t × ühiku väärtus
                         (nt puhkekülastused × väärtus külastuse kohta;
                          seotud süsiniku tonnid × süsiniku hind)
  r = diskontomäär (Green Booki sotsiaalne diskontomäär — vt
      [sotsiaalne diskontomäär](../sotsiaalne-diskontomäär/))
  T = ajahorisont, mille jooksul vara eeldatavasti teenust pakub
```

See on identne nüüdispuhasväärtuse struktuur, mida kasutatakse toodetud kapitali väärtustamiseks või mis tahes avaliku investeeringu hindamiseks [Green Booki hindamise](../green-booki-hindamine/) alusel — looduskapitali arvestuse panus on usaldusväärsete füüsiliste koguste ja ühikuväärtuste pakkumine teenustele, mis olid varem hinnastatud nulliga.

## Läbitöötatud näide

**Linnamets, puhkeväärtus**: 50-hektarisel metsal on hinnanguliselt 80 000 puhkekülastust aastas, igaüks väärtusega £3 külastuse kohta (reisikulu või väljendatud eelistuse meetodil — vt [ilmnenud eelistuse hindamine](../ilmnenud-eelistuse-hindamine/) ja [väljendatud eelistuse hindamine](../väljendatud-eelistuse-hindamine/)). Mets pakub seda teenust eeldatavasti 50 aastat, hinnatuna 3,5 % diskontomääraga.

```
Aastane puhkeväärtus = 80 000 × £3 = £240 000 aastas

NPV 50 aasta jooksul 3,5 % juures ≈ £240 000 × annuiteetkordaja(3,5 %, 50 aastat)
annuiteetkordaja(3,5 %, 50) ≈ 21,4

Vara väärtus ≈ £240 000 × 21,4 ≈ £5 136 000
```

**Süsinikuvaru lisamine**: sama mets seob hinnanguliselt 400 tonni CO2 aastas, väärtustatuna valitsuse mittekaubeldava süsiniku hinnaga ligikaudu £75 tonni kohta (illustratiivne — tegelikus hindamises kasutage BEIS-i/DESNZ-i avaldatud kehtivaid süsinikuväärtusi).

```
Aastane süsinikuväärtus = 400 × £75 = £30 000 aastas
NPV 50 aasta jooksul 3,5 % juures ≈ £30 000 × 21,4 ≈ £642 000

Metsa vara koguväärtus (puhkus + süsinik) ≈ £5 136 000 + £642 000
                                           ≈ £5 778 000
```

See on enne üleujutuste leevendamise, elurikkuse või õhukvaliteedi teenuste lisamist, mida ENCA juhend samuti palub hindajatel arvestada — kogusumma on teadlikult alampiir, mitte ülempiir.

## Seos tarkvaraarendusega

- Kohalike omavalitsuste ja ametite keskkonna- ja varahaldussüsteemid (pargid, maanteed, veekogud) saavad lisada oma füüsilise vararegistri kõrvale looduskapitali registri, kasutades sama teenusevoog-korda-ühikuväärtus mustrit nagu iga teine organisatsiooni peetav [ühikukulude andmebaas](../ühikukulude-andmebaasid/).
- Kuna looduskapitali NPV on diskontomäära suhtes tundlik (vt näite annuiteetkordajat), peaks iga seda arvutav tööriist näitama määra ja horisonti nähtavate sisenditena, mitte neid matma — sama läbipaistvuse põhimõte, mida käsitleb teema [põlvkondadevaheline õiglus ja jätkusuutlik diskonteerimine](../põlvkondadevaheline-õiglus-ja-jätkusuutlik-diskonteerimine/).
- Looduskapitali arvepidamine on üha sagedamini nõutav sisend [Green Booki hindamise](../green-booki-hindamine/) äriloogika keskkonnamõju osades; äriloogika tööriistu ehitav tarnemeeskond peaks käsitlema ONS-i arvepidamist ja ENCA ühikuväärtusi integreeritavate võrdlusandmetena, mitte millegi sellisena, mida hindajad iga kord nullist ümber arvutavad.

## Lõksud

- **Kattuvate ökosüsteemiteenuste topeltarvestus** — sama koha puhkeväärtus ja elurikkuse väärtus võivad jagada aluseks olevaid maksevalmiduse andmeid; ENCA juhend hoiatab selgesõnaliselt kattuvate küsitlusinstrumentide põhjal saadud väärtuste liitmise eest.
- **Looduskapitali vara väärtuse käsitlemine staatilisena** — teenusevood muutuvad koos kliima, majandamise ja maakasutuse survega; metsa selle kümnendi süsiniku- ja üleujutuste leevendamise väärtus ei ole koha püsiv omadus.
- **Riiklike keskmiste ühikuväärtuste kasutamine väga kohaliku otsuse jaoks** — hektar ligipääsetavat linnametsa ja hektar kauget mägismaad on väga erineva puhkeväärtusega; ENCA juhend soovitab kasutada võimaluse korral kohalikke või kohapõhiseid väärtusi, mitte vaikimisi riiklikke keskmisi.

## Allikad

- ONS. "UK natural capital accounts."
  <https://www.ons.gov.uk/economy/environmentalaccounts/bulletins/uknaturalcapitalaccounts/latest>
- HM Government. "A Green Future: Our 25 Year Plan to Improve the Environment." (2018)
- HM Treasury / Defra. "Enabling a Natural Capital Approach (ENCA): guidance."
  <https://www.gov.uk/government/publications/enabling-a-natural-capital-approach-enca-guidance>
