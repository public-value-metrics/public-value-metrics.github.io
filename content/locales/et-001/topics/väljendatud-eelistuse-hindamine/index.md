# Väljendatud eelistuse hindamine

Väljendatud eelistuse meetodid hindavad mitteturuhüve väärtust, küsides inimestelt otse, kui palju nad oleksid valmis selle eest maksma või millist hüvitist nad oleksid valmis sellest loobumise eest vastu võtma, tavaliselt struktureeritud küsitluse kaudu, mis kirjeldab hüpoteetilist stsenaariumi. Tingimuslik hindamine (contingent valuation) on selle perekonna tuntuim tehnika.

## Miks see on oluline

Green Booki lisa 2 (täiendavad juhised mitteturumõjude väärtustamise kohta) toetab väljendatud eelistuse meetodeid hüvede puhul, millel puudub üldse jälgitav turutehing, millest väärtust tuletada — õhukvaliteet, elurikkus, üleujutuskaitse, maastiku olemasoluväärtus, mida keegi ei pruugi kunagi külastada (<https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>). Defra on avaldanud oma väljendatud eelistuse juhised spetsiaalselt keskkonnahindamise jaoks, sest nii suurel osal keskkonnaväärtusest (elupaikade säilitamine, veekvaliteet) puudub üldse asendusturg, erinevalt näiteks mürast, mis vähemalt korreleerub jälgitavate eluasemehindadega (vt [ilmnenud eelistuse hindamine](../ilmnenud-eelistuse-hindamine/)).

Väljendatud eelistuse peamine võlu — see suudab väärtustada sõna otseses mõttes kõike, sealhulgas hüvesid, millega keegi pole kunagi kaubelnud — on ühtlasi selle usaldusväärsusprobleemi allikas. Kuna vastajad ei kuluta tegelikult raha, on tingimusliku hindamise küsitlused altid hüpoteetilisele kallutatusele (inimesed liialdavad maksevalmidusega, kui puudub tegelik eelarvepiirang), põimimisefektidele (sama hüve väärtustatakse erinevalt sõltuvalt sellest, mis veel küsitluses on) ja lähtepunkti kallutatusele pakkumismängu disainides. 1993. aasta NOAA tingimusliku hindamise paneel, mis kutsuti kokku pärast Exxon Valdezi naftareostuse kohtuvaidlust, sätestas disainistandardid — binaarne „kas maksaksite £X, jah/ei“ referendumivorming avatud pakkumise asemel ja kohustuslikud meeldetuletused vastaja tegelikust eelarvepiirangust —, mis on kaitstavate küsitluste võrdlusstandard tänini.

## Arvutus

```
Tingimuslik hindamine (referendumivorming):
  Esitage binaarne valik: „kas maksaksite tulemuse Y eest £X aastas? jah/ei“
  Varieerige X juhuslikult vastajate vahel.
  Sobitage maksevalmidus jah/ei vastuste määra funktsioonina igal X tasemel.

Keskmine WTP = hinnatud nõudluskõvera alune pindala
Koondväärtus = keskmine WTP × mõjutatud elanikkond

Valikueksperimendi (diskreetse valiku modelleerimise) variant:
  Esitage vastajatele korduvaid valikuid omaduste kimpude vahel
  (sealhulgas kuluomadus), hinnake iga mittekuluomaduse kaudsed hinnad
  kompromissidest, mida vastajad ilmutavad.
```

Praeguses Ühendkuningriigi praktikas eelistatakse üldiselt valikueksperimendi varianti ühe küsimusega tingimuslikule hindamisele, sest vastajate sundimine korduvalt mitut omadust kulu vastu kaaluma annab sisemiselt järjepidevamaid ja raskemini manipuleeritavaid hinnanguid kui üks jah/ei-küsimus.

## Läbitöötatud näide

**Riigivalitsus**: Defra tellib tingimusliku hindamise küsitluse jõe veekvaliteedi parandamise programmi väärtustamiseks. 2000 leibkonna referendumivormingus küsitlus leiab, et 62 % maksaks hüpoteetilise veearve lisatasu kaudu £40 aastas, ja hinnatud nõudluskõver annab keskmiseks maksevalmiduseks £28 aastas leibkonna kohta.

```
Keskmine WTP = £28 leibkonna kohta aastas
Leibkonnad valgalal = 340 000
Aastane koondväärtus = £28 × 340 000 = £9,52 mln aastas

20-aastase hindamisperioodi jooksul 3,5 % diskontomääraga (annuiteetkordaja ≈ 14,2):
PV(kasu) ≈ £9,52 mln × 14,2 ≈ £135 mln
```

Seda koondarvu võrreldakse seejärel programmi [sotsiaalse kulu-tulu analüüsi](../sotsiaalne-kulu-tulu-analüüs/) kulupoolega. Green Book nõuab, et sellist väljendatud eelistuse tõendit raporteeritaks koos selle usaldusvahemiku ja küsitlusmetoodikaga, mitte palja punkthinnanguna, just seepärast, et aluseks olev number on hapram kui turuhind.

**Heategevusorganisatsioon**: pärandisihtasutus küsitleb külastajaid ja mittekülastajaid nende maksevalmiduse kohta, et vältida ajaloolise hoone sulgemist, mida kumbki rühm ei pruugi külastada (selle olemasoluväärtus). Kuna mittekülastajad, kes hoonet kunagi ei näe, raporteerivad ikkagi positiivset WTP-d, tabab küsitlus olemasolu- ja pärandväärtust, mille lihtne külastustasude tulu loendus (ilmnenud eelistuse asendaja) täielikult kahe silma vahele jätaks — näidates väljendatud eelistuse tõelist eelist seal, kus väärtuse paljastamiseks ei ole mingit turutehingut.

## Seos tarkvaraarendusega

Väljendatud eelistuse meetodid kehtivad tarkvaraarenduse tööle otse harva, kuid kodanike konsultatsiooniplatvorme, eelarves osalemise tööriistu või avalike küsitluste taristut ehitavad insenerid ehitavad sageli just seda instrumenti, millest majandusanalüüs sõltub. Küsitluse disaini üksikasjade õigesti tegemine — juhuslikustatud pakkumissummad, binaarne referendumiraamistus avatud küsimuste asemel, selgesõnalised eelarvepiirangu meeldetuletused — ei ole kasutajakogemuse peensus, vaid see, mis muudab tuleneva väärtustamise kontrollimisel kaitstavaks; halvasti kujundatud rakendusesisene küsitlus võib muuta kehtetuks kuude kaupa järgnevat majandusanalüüsi. Vt [kodanike rahulolu mõõdikud](../kodanike-rahulolu-mõõdikud/) üldisema distsipliini kohta, kuidas koguda avaliku arvamuse andmeid, mis peavad analüütilist raskust kandma.

## Lõksud

- **Avatud küsimused „kui palju te maksaksite?“.** Need on palju altimad strateegilisele ja ankurdamise kallutatusele kui binaarne referendumiraamistus; NOAA paneeli soovitus kasutada referendumivormingut on olemas just seepärast, et avatud küsitlemine toimib halvasti.
- **Vastaja tegeliku eelarvepiirangu meeldetuletuse puudumine.** Ilma selleta ületab väljendatud WTP rutiinselt seda, mida samad inimesed maksaksid, kui mängus on tegelik eelarvekompromiss — hüpoteetiline kallutatus.
- **Põimimisefektide eiramine.** Sama hüve eraldi väärtustamine versus suurema kimbu osana väärtustamine annab erinevaid WTP hinnanguid; raporteerige, mis muu, kui üldse, küsitluse raamistikus oli.
- **Ühe küsitluse punkthinnangu käsitlemine lõplikuna.** Green Booki praktika ootab vahemikku ja teadaolevate kallutatuste arutelu, mitte paljast numbrit, mis kantakse kulu-tulu tabelisse edasi nagu turuhind.

## Allikad

- HM Treasury. "The Green Book," Annex 2: valuing non-market impacts.
  <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- Defra. "Valuing environmental impacts: practical guidelines" (tingimusliku hindamise ja valikueksperimendi juhised). <https://www.gov.uk/government/collections/valuing-environmental-impacts>
- Arrow K, et al. "Report of the NOAA Panel on Contingent Valuation." Federal Register, 1993.
- Mitchell RC, Carson RT. "Using Surveys to Value Public Goods: The Contingent Valuation Method." Resources for the Future, 1989.
