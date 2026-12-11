# Sotsiaalne diskontomäär

Sotsiaalne diskontomäär teisendab tulevased kulud ja kasud tänasteks väärtusteks, et programme, mille tasuvus jaguneb aastakümnete peale, saaks võrrelda ühisel alusel. HM Treasury Green Book kehtestab langeva ajakava, mis algab esimese 30 aasta jooksul 3,5 %-st ja põhineb Ramsey valemil — konkreetne, tsiteeritav number, millest on saanud elav poliitiline ja eetiline vaidlus alati, kui seda rakendatakse pika horisondiga kohustustele, nagu kliimapoliitika või taristu.

## Miks see on oluline

30 aasta pärast saadud nael kasu ei ole väärt sama palju kui täna saadud nael kasu, põhjustel, mis on osaliselt seotud puhta ajaeelistusega (inimesed ja ühiskonnad eelistavad häid asju varem) ja osaliselt kasvuga (tulevane ühiskond on eeldatavasti rikkam, nii et nael on talle piirmääras vähem oluline). Green Booki lisa 6 tuletab Ühendkuningriigi standardse diskontomäära Ramsey valemist, kombineerides puhta ajaeelistuse määra tarbimise oodatava kasvumäära ja tarbimise piirkasulikkuse elastsusega, mis annab avaldatud määraks 3,5 % aastas aastatel 0–30, langedes avaldatud ajakava järgi aastatel 31 ja edasi (kuni 1 %-ni aastatel 301+). See ajakava on olemas just seepärast, et sajandi jooksul liitintressina arvestatud konstantne 3,5 % muudaks praktiliselt iga pika horisondiga kasu — 80 aasta pärast elusid päästev üleujutuskaitse, 100 aasta pärast kahju ärahoidev süsinikuheite vähendamine — nüüdisväärtuses tühiseks, mida Treasury pidas tõeliselt pikaealiste taristu- ja keskkonnaotsuste puhul ebausutavaks eetiliseks järelduseks.

Diskontomäär on vaieldav just seepärast, et valik ei ole neutraalne tehniline parameeter: see kodeerib otsuse selle kohta, kui palju peaks ühiskond täna ohverdama veel sündimata inimeste nimel. Stern Review on the Economics of Climate Change (2006) kasutas nullilähedast diskontomäära (puhas ajaeelistus ligikaudu 0,1 %), väites, et tulevaste põlvkondade heaolu diskonteerimine millegi turumäärade sarnasega on eetiliselt kaitsmatu, kui kahju (katastroofiline kliimamuutus) on pöördumatu. Kriitikud — eelkõige William Nordhaus — väitsid, et Sterni nullilähedane määr liialdas viivitamatute kliimakulutuste vajadusega, muutes peaaegu iga praeguse kulu õigustatuks vaevu diskonteeritud tulevase kasu vastu. Lahkarvamus ei puudutanud matemaatikat; see puudutas seda, kelle eetiline raamistik peaks määra seadma, ja see on endiselt standardne näide sellest, miks diskontomäär on poliitiline valik, mitte lihtsalt aktuaarne sisend.

## Arvutus

Green Booki määra aluseks olev Ramsey valem:

```
r = ρ + η·g

kus:
  r = sotsiaalne diskontomäär
  ρ = puhta ajaeelistuse määr (kannatamatus + katastroofirisk)
  η = tarbimise piirkasulikkuse elastsus
  g = elaniku kohta tarbimise oodatav aastane kasvumäär
```

Green Booki langev ajakava (lisa 6, illustratiivne — täpse avaldatud tabeli leiate kehtivast väljaandest):

```
Aastad 0–30:    3,5 %
Aastad 31–75:   3,0 %
Aastad 76–125:  2,5 %
Aastad 126–200: 2,0 %
Aastad 201–300: 1,5 %
Aastad 301+:    1,0 %
```

Tulevase summa nüüdisväärtus:

```
PV = FV / (1 + r)^t
```

## Läbitöötatud näide

**Üleujutuskaitse projekt**: projekt toob 40. aastal £10 miljonit välditud üleujutuskahju.

Ühtlase 3,5 % määraga: PV = 10 000 000 / (1,035)^40 ≈ £2,52 miljonit — kasu paistab väike.

Green Booki langeva ajakavaga (3,5 % aastatel 0–30, seejärel 3,0 %) arvestatakse liitintressi esimesed 30 aastat 3,5 % ja aastatel 31–40 3,0 % juures:

```
PV = 10 000 000 / [(1,035)^30 × (1,03)^10]
   = 10 000 000 / [2,807 × 1,344]
   ≈ 10 000 000 / 3,773
   ≈ £2,65 miljonit
```

Langev ajakava tõstab pika horisondiga kasude nüüdisväärtust mõõdukalt võrreldes ühtlase kõrge määraga — ajakava selgesõnaline eesmärk, sest ühtlane 3,5 % sajandi jooksul diskonteeriks 100. aasta £100 miljoni suuruse kasu alla £3,3 miljoni.

**Digitaristu**: valitsuse pilvemigratsioon, mis maksab praegu £4 miljonit, väldib eeldatavasti 15 aasta jooksul £500 000 aastas pärandsüsteemide hoolduskulusid. 3,5 % juures on selle annuiteedi nüüdisväärtus ligikaudu £500 000 × 11,52 (15 aasta annuiteetkordaja 3,5 % juures) ≈ £5,76 miljonit — ületab kindlalt £4 miljoni kulu, positiivse nüüdispuhasväärtusega juhtum, mis näeks naiivselt valitud kõrgema määra juures märgatavalt nõrgem välja (7 % juures langeb sama annuiteetkordaja umbes 9,11-le, andes £4,56 miljonit, endiselt positiivne, kuid palju õhema varuga).

## Seos tarkvaraarendusega

Enamik tarkvara äriloogikaid ulatub 3–5 aastale, tublisti ühtlase 3,5 % vahemiku sisse, nii et langev ajakava hammustab otse harva — kuid aluseks olev distsipliin on oluline iga pika varaeaga valitsuse tehnoloogiainvesteeringu puhul (riiklik platvorm, andmetaristu programm, mitme aastakümne leping):

- Kasutage Green Booki avaldatud määra, mitte erafinantsist laenatud sisemist „tõkkemäära“; audiitorid ja Treasury ülevaatajad ootavad standardset ajakava.
- Paljude aastate pärast realiseeruvate kasude puhul (platvormi pikaajalised hoolduskulude säästud, avaandmete ökosüsteemi kumulatiivne väärtus — vt [avaandmete väärtus](../avaandmete-väärtus/)) võib diskonteerimise valik pöörata äriloogika positiivsest negatiivseks; tehke määr ja horisont selgesõnalisteks eeldusteks, mitte maetud vaikeväärtusteks.
- See toidab otse [Green Booki hindamist](../green-booki-hindamine/), viie juhtumi mudelit, mis nõuab ametlikult diskonteeritud rahavoogu, ja [heaolu väärtustamist](../heaolu-väärtustamine/), kus sama diskonteerimisküsimus tekib mitterahaliste heaolukasude puhul.
- Vt ka [põlvkondadevaheline õiglus ja jätkusuutlik diskonteerimine](../põlvkondadevaheline-õiglus-ja-jätkusuutlik-diskonteerimine/) Sterni ja Nordhausi vaidluse kohta, mida rakendatakse konkreetselt keskkonna- ja kliimatehnoloogia investeeringutele.

## Lõksud

- **Ühtlase määra kasutamine väga pikkade horisontide puhul.** Green Booki langev ajakava on olemas just seepärast, et konstantne määr alahindab tõeliselt pikaealisi kasusid; kontrollige, milline vahemik kehtib, selle asemel et kasutada vaikimisi kogu aja 3,5 %.
- **Diskontomäära käsitlemine eetiliselt neutraalsena.** Sterni ja Nordhausi vaidlus näitab, et määr kodeerib väärtusotsuse tulevaste põlvkondade kohta; selle muutmine muudab seda, millised programmid paistavad õigustatud, nii et see tuleks välja öelda ja seda kaitsta, mitte peita arvutustabeli vaikeväärtusse.
- **Sotsiaalse diskontomäära segiajamine erasektori kapitali hinnaga.** Valitsuse laenukulud ja erasektori tõkkemäärad on Ramsey valemist tuletatud sotsiaalsest määrast erinevad mõisted, ja ühe asendamine teisega avalikus hindamises moonutab tulemust tavaliselt lühiajalist tulu soosivas suunas.
- **Reaal- ja nominaalsete rahavoogude ebaühtlane diskonteerimine.** Green Booki määr on reaalne (inflatsiooniga korrigeeritud) määr; nominaalsete rahavoogude diskonteerimine sellega alahindab nüüdisväärtusi oluliselt.

## Allikad

- HM Treasury, "The Green Book: Central Government Guidance on Appraisal and Evaluation", Annex 6 (2022). <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- Stern N. "The Economics of Climate Change: The Stern Review." HM Treasury, 2006.
- Nordhaus WD. "A Review of the Stern Review on the Economics of Climate Change." Journal of Economic Literature, 2007;45(3):686–702.
- Ramsey FP. "A Mathematical Theory of Saving." Economic Journal, 1928;38(152):543–559.
