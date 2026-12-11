# Tasumine tulemuste eest ja sotsiaalse mõju võlakirjad (PbR/SIB-id)

Tasumine tulemuste eest (payment by results, PbR) maksab teenusepakkujale saavutatud kontrollitud tulemuste, mitte tehtud tegevuste eest. Sotsiaalse mõju võlakiri (social impact bond, SIB) on konkreetne PbR rahastamisstruktuur, kus era- või filantroopsed investorid rahastavad teenuse osutamist ette ja valitsusest tellija maksab neile — koos tootlusega — tagasi ainult siis, kui sõltumatult mõõdetud tulemused jõuavad kokkulepitud lävendeni, nihutades tarnimisriski maksumaksjalt investorile.

## Miks see on oluline

Maailma esimene SIB käivitati HMP Peterborough vanglas 2010. aasta septembris: Social Finance kogus 17 investorilt £5 miljonit, et rahastada „One Service'it“, mis töötas lühikese karistusega (alla 12 kuu) vangidega korduvkuritegevuse vähendamiseks, kusjuures Ministry of Justice ja Big Lottery Fund nõustusid investoritele tagasi maksma ainult siis, kui korduvsüüdimõistmiste juhtumid vähenevad sobitatud riikliku võrdlusrühmaga võrreldes vähemalt 7,5 %. Peterborough' piloodi viimane rühm registreeris korduvsüüdimõistmiste 9,7 % vähenemise, mis ületas lävendi kindlalt, ja investoritele maksti tagasi koos tootlusega. Mehhanism oli oluline, sest see lahendas konkreetse tellimisprobleemi: valitsus tahtis maksta tulemuste, mitte sisendite eest, kuid ei suutnud kanda sekkumise finantsriski, mis ei pruugi toimida, nii et SIB-struktuur nihutas selle riski investoritele, kes olid valmis seda tagama. Oxfordi Blavatnik School of Governmenti juures tegutsev Government Outcomes Lab (GO Lab) peab nüüd kõige täielikumat avalikku tõendusbaasi PbR-i ja SIB-ide tulemuslikkuse kohta kogu maailmas, jälgides globaalselt tublisti üle 200 mõjuvõlakirja ja avaldades uuringuid selle kohta, millised disainijooned on seotud edu või ebaõnnestumisega. Õppetund, mille juurde tõendusbaas korduvalt naaseb, on see, et *valitud tulemusmõõdik* ja see, kes kannab selle saavutamata jätmise riski, määrab peaaegu kõik muu selle kohta, kuidas PbR-leping praktikas tegelikult käitub.

## Arvutus

```
PbR-makse = baasmakse (kui on) + Σ (saavutatud tulemus × ühiku hind tulemuse kohta)

Sotsiaalse mõju võlakirja investori tootlus:
  Investori väljamakse = ettemakstud kapital, mis rahastab teenuse osutamist
  Tulemusmakse         = tellija maksab ainult siis, kui tulemus ≥ lävend,
                         skaleerituna selle järgi, kui palju tulemus lävendit ületab
  Investori tootlus    = saadud tulemusmaksed − investori väljamakse
                         (tootlusmäär, sageli piiratud, peegeldab võetud riski)

Peamised disainiparameetrid, mis määravad kogu lepingu käitumise:
  Tulemusmõõdik            — peab olema tulemus, mitte väljund (vt outcomes-vs-outputs)
  Võrdlus/kontrafaktuaal   — tavaliselt sobitatud rühm (vt counterfactual-analysis)
  Maksulävend              — minimaalne paranemine enne ühegi makse käivitumist
  Maksekõver               — lineaarne, astmeline või lävendist ülalpool piiratud
  Omistamise/surnud kaalu allahindlus — vt additionality-and-deadweight
```

## Läbitöötatud näide

**Peterborough One Service** (illustratiivsed arvud avaldatud hindamistest):

```
Kogutud investorkapital:            £5 000 000
Rühm:                               ~3000 lühikese karistusega meesvangi kahes rühmas
Lävend:                             ≥7,5 % korduvsüüdimõistmiste vähenemine võrreldes
                                    sobitatud riikliku võrdlusrühmaga, muidu makset pole
1. rühma tulemus:                   8,4 % vähenemine — algsete reeglite järgi alla
                                    selle rühma lepingulise lati üksi võetuna
Koondatud/lõpliku rühma tulemus:    9,7 % vähenemine — üle lävendi
Tulemusmakse:                       valitsus (Ministry of Justice / Big Lottery Fund)
                                    maksab iga lävendit ületava protsendipunkti eest,
                                    rahastades investori tagasimakset koos tootlusega
```

**Kohaliku omavalitsuse PbR-leping (illustratiivne)**: perede sekkumisteenus tellitakse hinnaga £4000 iga suunatud pere kohta (tegevusmakse) pluss £6000 iga pere kohta, kellel ei ole 12 kuud pärast juhtumi sulgemist uut lastekaitse suunamist (tulemusmakse). Suunati 200 peret, suleti 150 juhtumit, 12 kuu möödudes on 96 suunamisvabad:

```
Tegevusmakse      = 200 × £4000 = £800 000
Tulemusmakse      = 96 × £6000  = £576 000
Lepingu kogukulu  = £1 376 000 96 kinnitatud püsiva tulemuse eest
Kulu kinnitatud tulemuse kohta ≈ £14 333 (vt cost-per-outcome)
```

## Seos tarkvaraarendusega

Tasumine tulemuste eest on stiimulite joondamise probleem enne, kui see on andmeprobleem, ja andmesüsteem on see koht, kus see joondus kas peab või murdub. Sõltumatu, võltsimist paljastav tulemuste kontroll on kogu mängu tuum: tellijal ja teenusepakkujal on vastupidised stiimulid selle osas, kuidas mitmetähenduslik juhtum kodeeritakse, nii et tulemusi salvestav süsteem vajab auditijälge, andmejagamislepingut sõltumatu kontrollijaga (sageli teenusepakkujast erinev asutus, mõnikord ametlik statistikaasutus, mis sobitab andmeid politsei- või toetuste registritega) ja tulemuse definitsiooni muutumatut versioonimist — PbR-i vaste lõksule „mõõdiku ümberdefineerimine“ teemas [avaliku sektori KPI-d](../avaliku-sektori-kpi-d/). Omistamisarvutused sõltuvad [kontrafaktuaalse analüüsi](../kontrafaktuaalne-analüüs/) sobitatud rühmade meetoditest, mis vajavad reprodutseeritavat, auditeeritavat koodi, mitte ühekordset arvutustabelit. Ja mõõdik ise peab olema tõeline tulemus, mitte asendustegevus — vt [tulemused versus väljundid](../tulemused-versus-väljundid/) —, sest väljundi eest maksev PbR-leping lihtsalt nimetab tavapärase rahastuse ümber lisatehingukuluga. Kui SIB-i sotsiaalset tulu modelleeritakse ette, laenab see hindamine tavaliselt otse [sotsiaalse tulu investeeringult](../sotsiaalne-tulu-investeeringult/) metoodikast.

## Lõksud

- **Maksmine kergesti manipuleeritava asendustulemuse eest**: „sessioonidel osalemine“ on tulemuseks riietatud tegevus; nõudke mõõdikut, mis peegeldab tegelikku taotletavat muutust (korduvkuritegevus, tööhõive, eluaseme stabiilsus).
- **Usaldusväärse kontrafaktuaali puudumine**: ilma sobitatud võrdlusrühmata võib paranemine olla regressioon keskmisele või laiem suundumus, mitte programmi mõju — vt [kontrafaktuaalne analüüs](../kontrafaktuaalne-analüüs/) ja [täiendavus ja surnud kaal](../täiendavus-ja-surnud-kaal/).
- **Tehingu- ja hindamiskulude alahindamine**: sõltumatu kontroll, andmete linkimine ja lepingute haldamine ulatuvad PbR/SIB-skeemide puhul rutiinselt kahekohalise protsendini lepingu väärtusest — GO Labi tõendusbaas dokumenteerib seda kui korduvat skeemide lõpetamise põhjust.
- **Koorimine või „parkimine“**: tulemuse eest tasu saavatel teenusepakkujatel on otsene stiimul eelistada kliente, kes õnnestuksid niikuinii, ja jätta kõige raskemad juhtumid tagaplaanile — selle vastu tuleb kavandada makseastmed või juhtumite koosseisu kohandus.

## Allikad

- Government Outcomes Lab, University of Oxford, Blavatnik School of Government.
  <https://golab.bsg.ox.ac.uk/>
- Social Finance, "Peterborough Social Impact Bond" evaluation summaries.
  <https://golab.bsg.ox.ac.uk/case-studies/peterborough-social-impact-bond/>
- Ministry of Justice, "Peterborough Social Impact Bond HMP Doncaster: Final Reconviction Results for the Peterborough Social Impact Bond."
