# Ilmnenud eelistuse hindamine

Ilmnenud eelistuse meetodid tuletavad mitteturuhüve väärtuse jälgitavast käitumisest seotud turul, selle asemel et inimestelt otse küsida. Hedooniline hinnastamine ja reisikulu meetod on kaks põhitehnikat: mõlemad lähtuvad päris tehingust ja tuletavad kaudse hinna asjale, mida kunagi otse ei müüdud.

## Miks see on oluline

Kui [väljendatud eelistuse](../väljendatud-eelistuse-hindamine/) meetodid esitavad hüpoteetilise küsimuse, jälgivad ilmnenud eelistuse meetodid seda, mille eest inimesed tegelikult maksid, ja Green Book käsitleb seda muude asjaolude võrdsuse korral üldiselt usaldusväärsema tõendina, sest see ei ole altid hüpoteetilisele kallutatusele — hedoonilise eluasemehinna uuringu vastajad maksid mõõdetava lisatasu või said mõõdetava allahindluse päriselt (<https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>, Annex 2). Hedooniline hinnastamine jaotab turuhinna — tavaliselt eluasemehinnad — kaudseteks hindadeks hüve iga omaduse jaoks, võimaldades analüütikutel isoleerida näiteks lisatasu, mida leibkonnad tegelikult maksavad vaiksemas või parema õhukvaliteediga kohas elamise eest, kontrollides statistiliselt iga muud omadust, mis samuti eluaseme hinda mõjutab (suurus, asukoht, koolipiirkond). Reisikulu meetod teeb analoogset asja sisenemistasuta puhkekohtade puhul: aeg ja raha, mida inimesed kohta reisimiseks kulutavad, paljastab alampiiri selle kohta, kui palju koht neile väärt on, sest keegi ei kanna kulu, mis ületab külastuse väärtuse tema jaoks.

Mõlemal meetodil on ühine struktuurne piirang: nad saavad väärtustada ainult seda, mis on olemasolevasse turutehingusse põimitud. Lennuraja lähedane müra ilmneb eluasemehindades, sest inimesed, kellele müra korda läheb, valivad vaiksemaid eluasemeid; liigi olemasoluväärtus, mida keegi ei külasta ega ela selle lähedal, ei ilmne üheski tehingus, ja just selle lünga täitmiseks on olemas [väljendatud eelistuse](../väljendatud-eelistuse-hindamine/) meetodid.

## Arvutus

```
Hedooniline hinnastamine:
  Eluaseme hind = f(struktuursed omadused, asukoha omadused,
                    huvipakkuv keskkonnaomadus, ...)
  Hinnake regressiooniga; keskkonnaomaduse kordaja (kõike muud
  konstantsena hoides) on selle kaudne hind.

  Omaduse X kaudne hind = ∂(eluaseme hind) / ∂X

Reisikulu meetod:
  Külastusmäär (külastused elaniku kohta tsoonist i) = f(reisikulu tsoonist i,
                    asenduskohad, sotsiaal-majanduslikud kontrollmuutujad)
  Hinnake külastuste nõudluskõver reisikulu funktsioonina.
  Tarbija ülejääk = hinnatud nõudluskõvera alune pindala
                  = koha väärtus külastajatele
```

Mõlemad meetodid nõuavad statistiliselt usaldusväärset kontrollmuutujate kogumit — segava omaduse (hedooniline) või lähedal asuva asenduskoha (reisikulu) väljajätmine kallutab kaudset hinda suunas, mis ei ole alati ette ilmne, mistõttu Green Booki lisa 2 nõuab regressiooni spetsifikatsiooni ja kontrollmuutujate, mitte ainult pealkirjakordaja raporteerimist.

## Läbitöötatud näide

**Riigivalitsus**: Green Booki enda süsiniku varihinna metoodika tugineb osaliselt hedoonilistele tõenditele, kuid lihtsam illustreeriv juhtum on lennukimüra. Hedooniline uuring, mis regresseerib lennutrajektoori piirkonna eluasemete müügihindu kaugusega kaalutud müraga kokkupuute suhtes, kontrollides suurust, vanust ja koolipiirkonda, leiab, et iga 1 detsibelli suurune keskmise müraga kokkupuute kasv on seotud eluaseme hinna 0,5 % langusega. Mõjutatud piirkonna tüüpilise £280 000 maja puhul:

```
Kaudne hind detsibelli kohta = £280 000 × 0,5 % = £1400 leibkonna kohta
Uue lennuraja 3 dB kasvust mõjutatud leibkonnad = 18 000
Müra kasvu koondkulu = £1400 × 3 × 18 000 = £75,6 mln
```

See on ühekordne kapitaliseeritud kulu (põimitud eluaseme hinda), mida hindamine peab hoolikalt vältima topeltarvestamast eraldi hinnatud iga-aastase mürahäiringu kuluvoo suhtes.

**Heategevusorganisatsioon**: keskkonnaalane heategevusorganisatsioon kasutab reisikulu meetodit tasuta sissepääsuga looduskaitseala väärtustamiseks. Külastajate postiindeksite küsitlusandmed annavad keskmiseks edasi-tagasi reisikuluks (aeg väärtustatud Green Booki soovitatud mittetöise aja väärtusega, pluss kütus) £14 külastuse kohta, 40 000 külastusega aastas. Hinnatud nõudluskõver — külastusmäärad langevad, kui reisikulu tsoonist kasvab — viitab tarbija ülejäägile külastuse kohta, lisaks tegelikult kulutatud £14-le, ligikaudu £9.

```
Aastane koguväärtus = 40 000 külastust × (£14 kulutatud + £9 tarbija ülejääk)
                    = 40 000 × £23 ≈ £920 000 aastas
```

See ületab kaugelt kaitseala null sissepääsutulu ja annab heategevusorganisatsiooni usaldusisikutele kaitstava arvu koha puhkeväärtuse kohta, kui nad rahastajatele argumente esitavad.

## Seos tarkvaraarendusega

Ilmnenud eelistuse mõtteviis ilmneb avaliku sektori tooteanalüütikas sagedamini, kui praktikud aru saavad: tasuta valitsuse digiteenuse kasutusandmed on ise ilmnenud eelistuse tõend väärtuse kohta (sagedust, sessiooni pikkust ja — kõige kõnekamalt — korduva ja ühekordse kasutuse mustreid saab analüüsida samamoodi, nagu reisikulu mudel käsitleb külastussagedust kauguse suhtes). Kui teenusel on tõelised asendajad (paberkanal, telefoniliin), saab hinnata „kulu“, mida kodanikud digikanali kasutamiseks selle asemel kannavad (aeg, andmeside, seade), ja võrrelda seda kasutusega, mis kajastab otse reisikulu loogikat. Vt [digitaalne teenusestandard](../digitaalne-teenusestandard/) ja [avaandmete väärtus](../avaandmete-väärtus/), mis seisab silmitsi täpselt selle väärtustamisprobleemiga otsese turuhinnata hüve puhul.

## Lõksud

- **Väljajäetud muutuja kallutatus hedoonilistes mudelites.** Korreleeruva omaduse väljajätmine (kooli kvaliteet, mis korreleerub nii eluaseme hinna kui ka huvipakkuva keskkonnamuutujaga) kallutab kaudse hinna hinnangut; spetsifikatsioon tuleb raporteerida ja seda tuleb kontrollida, mitte ainult tulemust.
- **Asenduskohtade eiramine reisikulu uuringutes.** Külastaja ilmnenud väärtus koha jaoks on alahinnatud, kui on olemas lähem asenduskoht, mida ei kontrollita — nad võivad külastada peamiselt seepärast, et see on tasuta, mitte seepärast, et see on ainulaadselt väärtuslik.
- **Ilmnenud eelistuse rakendamine hüvele, millel turul üldse kaja pole.** Olemasoluväärtus, valikuväärtus ja pärandväärtus ei ilmne üheski tehingus ja neid ei saa hedooniliste ega reisikulu meetoditega taastada — see lünk kuulub [väljendatud eelistuse hindamisele](../väljendatud-eelistuse-hindamine/).
- **Kapitaliseeritud (ühekordse) väärtuse segiajamine aastase vooga.** Hedoonilised eluasemehinna mõjud on tavaliselt ühekordsed kapitaliseeritud väärtused; nende käsitlemine iga-aastase kasuvoona paisutab hindamist.

## Allikad

- HM Treasury. "The Green Book," Annex 2: valuing non-market impacts.
  <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- Department for Transport / Civil Aviation Authority. Lennujaamade hindamisel kasutatud lennukimüra väärtustamise uuringud. <https://www.gov.uk/guidance/aviation-noise>
- Rosen S. "Hedonic Prices and Implicit Markets: Product Differentiation in Pure Competition." Journal of Political Economy, 1974.
- Clawson M, Knetsch JL. "Economics of Outdoor Recreation." Johns Hopkins University Press, 1966 (reisikulu meetodi lähtekoht).
