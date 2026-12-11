# Valitsus kui platvorm (GaaP)

Valitsus kui platvorm (Government as a Platform) on strateegia ehitada jagatud, taaskasutatavad komponendid — teavitusteenus, makseteenus, isikutuvastusteenus — üks kord ja keskselt, nii et sajad üksikud valitsusteenused kasutavad neid, selle asemel et igaüks ehitaks oma. See raamib avaliku digitaristu ümber platvormiökonoomika probleemiks: väärtus ei ole üheski üksikus integratsioonis, vaid selles, et *järgmise* kasutusele võtva meeskonna piirkulu läheneb nullile.

## Miks see on oluline

GDS esitas strateegia ametlikult oma 2015. aasta väljaandes „Government as a Platform“, väites, et valitsus oli ehitanud samu võimekusi — maksete vastuvõtmine, kasutajate teavitamine, isikusamasuse kontroll, aadressiotsing — teenuse kaupa eraldi, igaühel oma hange, turvahindamine ja jooksev tugikoormus. Alternatiiv oli väike arv jagatud platvorme, mis ehitatakse kõrgel tasemel üks kord ja mida taaskasutatakse kõikjal: GOV.UK Notify e-kirjade, tekstisõnumite ja kirjade saatmiseks, GOV.UK Pay veebimaksete vastuvõtmiseks ja GOV.UK One Login (varasema GOV.UK Verify isikutuvastusprogrammi järglane) isikusamasuse kontrolliks. Ulatus, milleni need platvormid on jõudnud, on selgeim tõend strateegia toimimise kohta: GOV.UK Pay on töödelnud üle £10 miljardi tehinguid umbes 1800 üksikus teenuses — ja kui esimese £1 miljardi töötlemiseks kulus umbes neli aastat, töötleb see nüüd sama palju umbes viie kuuga —, samas kui GOV.UK Notify on saatnud üle 1500 valitsusorganisatsiooni nimel üle 9 miljardi sõnumi. Iga kasutusele võtnud teenus vältis oma maksevärava või sõnumitorustiku ehitamist, turvamist ja hooldamist.

## Arvutus

```
Ehituskulu teenuse kohta (platvormita) = N teenust × ühe makse-/teavitus-/
  isikutuvastussüsteemi ehitamise, turvahindamise ja käitamise kulu

Platvormi kulu = fikseeritud platvormi ehituskulu
               + piirkulu iga kasutusele võtva teenuse kohta (integratsioon,
                 seadistamine, platvormimeeskonna jooksev tugi)

Taaskasutus tasub end ära, kui:
  platvormi ehituskulu < N × (teenuse kohta ehituskulu − integratsiooni
  piirkulu)

Küpse platvormi puhul läheneb iga lisakasutaja piirkulu üksnes
tehingu-/sõnumitasule — fikseeritud kulu amortiseeritakse kogu
valitsuse peale, mitte ühe ministeeriumi eelarvesse, ja seepärast
rahastatakse GaaP komponente tavaliselt keskselt, selle asemel et
nõuda varajastelt kasutajatelt täielikku kulude katmist.
```

## Läbitöötatud näide

**Kohalik omavalitsus võtab maksevärava ehitamise asemel kasutusele GOV.UK Pay**:

```
Oma lahenduse hinnang:
  PCI-DSS vastavustöö + integratsioon + jooksev hooldus
  ≈ £85 000 ehitus + £22 000 aastas hooldus

GOV.UK Pay kasutuselevõtt:
  Integratsioonitöö ≈ £12 000 (arendaja aeg)
  Tehingutasud: valitsuselt kodanikule kaardimaksete eest küsitakse
  tavaliselt väikest protsenti + fikseeritud tasu tehingu kohta, ilma
  et nõukogu kannaks eraldi PCI-DSS koormust
  ≈ £12 000 ühekordselt, jooksev kulu muutub koos mahuga, ei ole fikseeritud

Esimese aasta sääst ≈ £85 000 − £12 000 = £73 000, arvestamata
välditud £22 000 aastast hooldust ja välditud vastavusriski hoida
kaardiandmeid üldse nõukogu käitatavas süsteemis — see teine
kategooria on turvaväärtus, mida käsitleb
public-sector-cybersecurity-value.
```

Kui skaleerida need £73 000 ligikaudu 1800 teenusele, mis nüüd GOV.UK Payd kasutavad, ulatub kogu valitsuse välditud ehituskulu sadadesse miljonitesse — strateegia väärtus asub platvormiökonoomikas, mitte üheski üksikus integratsioonis.

## Seos tarkvaraarendusega

Valitsus kui platvorm on otsene argument teemas [ehitada või osta valitsuses](../ehitada-või-osta-valitsuses/): kui jagatud, hinnatud ja hästi käitatud komponent on olemas, on eritellimusel samaväärse ehitamine väga harva parem [raha eest saadava väärtuse](../raha-eest-saadav-väärtus/) valik, ja see kukub peaaegu definitsiooni järgi läbi [digitaalse teenusestandardi](../digitaalne-teenusestandard/) 13. punktis („kasutage avatud standardeid, ühiseid komponente ja mustreid ning panustage neisse“). See muudab ka [omamise kogukulu valitsuse IT-s](../omamise-kogukulu-valitsuse-it-s/) kuju: platvormi kasutuselevõtt vahetab suure kapitali- ja hoolderea väiksema, kasutusega seotud tegevuskulu vastu, mida on lihtsam prognoosida ja lihtsam rahastamisest maha võtta, kui teenus suletakse. Komponentide avatud taaskasutusel on sugulane teemas [avaandmete väärtus](../avaandmete-väärtus/) — mõlemad on strateegiad käsitleda midagi, mida valitsus toodab üks kord, jagatud taristuna, mitte ministeeriumi varana.

## Lõksud

- **Varjuehitamine**: meeskonnad ehitavad vaikselt oma makse- või teavitusintegratsiooni, sest platvormi liitumisprotsess on aeglasem kui ise tegemine — juhtimise hõõrdumise, mitte tehnoloogia probleem, mis kulutab vaikselt taaskasutuse ökonoomikat, millele kogu strateegia toetub.
- **Platvormimeeskonna alarahastamine võrreldes väärtusega, mida see loob**: väärtus koguneb kasutavatele ministeeriumidele, kulu aga platvormimeeskonnale, mis tekitab kroonilise alainvesteerimise riski, kui rahastamine ei ole tsentraliseeritud ja kaitstud — ühisvara tragöödia versioon.
- **Platvormi edu mõõtmine ainult kasutuse järgi**: kasutuselevõtu numbrid (liitunud teenused, saadetud sõnumid) on juhtiv näitaja, mitte väärtuse tõend; tegelik test on ülaltoodud välditud ehituskulu ja välditud riski aritmeetika.
- **„Platvormi“ käsitlemine „monoliidi“ sünonüümina**: GaaP komponendid õnnestuvad, sest igaüks teeb üht asja hästi kitsa ja stabiilse liidesega — seosetute võimekuste koondamine ühte „platvormi“ taastoodab eritellimusel ehitamise probleemi teises mastaabis.

## Allikad

- Government Digital Service, Government as a Platform. <https://www.gov.uk/government/publications/government-as-a-platform>
- GOV.UK Notify. <https://www.notifications.service.gov.uk/>
- Government Digital Service blog, "GOV.UK Pay at 10: how it started and how it's going". <https://gds.blog.gov.uk/2026/09/02/gov-uk-pay-at-10-how-it-started-and-how-its-going/>
