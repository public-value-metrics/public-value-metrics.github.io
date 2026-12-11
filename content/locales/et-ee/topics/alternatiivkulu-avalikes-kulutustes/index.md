# Alternatiivkulu avalikes kulutustes

Alternatiivkulu on parima loobutud alternatiivi väärtus, kui avalik asutus pühendab raha, töötajate aega või poliitilist kapitali ühele variandile teise asemel. Fikseeritud eelarvega ministeeriumis on iga ühele programmile kulutatud nael nael, mida ei saa kulutada järgmisele parimale programmile — otsuse tegelik kulu ei ole see, mida see kulutab, vaid see, mida see välja tõrjub.

## Miks see on oluline

Avalikud eelarved on kulutuste ülevaatuse perioodi sees rahaliselt piiratud, nii et — erinevalt kasvavast eraettevõttest — ei saa ministeerium hea idee jaoks lihtsalt „rohkem raha leida“; selle rahastamine tähendab millegi muu rahastamisest loobumist. HM Treasury Green Book käsitleb seda alusena: iga hindamine peab võrdlema sekkumist „minimaalse tegevuse“ lähtealusega *ja* sama ressursi realistlike alternatiivsete kasutusviisidega, just seepärast, et Treasury kulumeeskonna tegelik küsimus ei ole kunagi „kas see on hea?“, vaid „kas see on parem kui see, mida selle rahaga veel osta saaks?“ Green Booki keskne hindamispõhimõte — avalikud ressursid peaksid voolama sekkumisse, millel on naela kohta suurim sotsiaalne netoväärtus — on poliitikana sõnastatud alternatiivkulu.

Seda on lihtne öelda ja raske rakendada, sest „järgmine parim alternatiiv“ on ühes äriloogikas harva nähtav. £2 miljoni suurust noorte tööhõive toetusprogrammi võrreldakse äriloogikas mitte millegi tegemisega — kuid aus võrdlusalus on järgmine parim noorte tööhõive sekkumine või tõepoolest järgmine parim £2 miljoni kasutus kõikjal portfellis, sealhulgas tööhõiveväliste kulude seas. Magenta Book (HM Treasury, 2020) hoiatab selgesõnaliselt, et hindamised, mis võrdlevad olukorda „sekkumisega“ olukorraga „sekkumiseta“, alahindavad latti, mille sekkumine peab ületama, sest „ilma selle sekkumiseta“ ei ole sama mis „üldse mitte millegagi“ — vabanenud raha rahastab midagi muud.

## Arvutus

```
A valimise alternatiivkulu = parima loobutud alternatiivi B väärtus

A avalik netoväärtus = väärtus(A) − väärtus(B), mitte väärtus(A) − 0
```

Universaalset valemit ei ole, sest loobutud alternatiiv sõltub kontekstist, kuid distsipliin üldistub: tuvastage sama eelarverea realistlik järgmine parim kasutus (mitte idealiseeritud „mitte midagi teha“), väärtustage see samal alusel (võimaluse korral rahaliselt, [sotsiaalse kulu-tulu analüüsi](../sotsiaalne-kulu-tulu-analüüs/) järgi) ja lahutage.

## Läbitöötatud näide

**Ministeeriumi eelarverida**: £5 miljoni suurune digipöörde fond saab sel eelarveaastal rahastada täpselt ühte kahest ettepanekust.

- *Variant A*: uus juhtumihaldusplatvorm, rahaliselt väärtustatud kasu £7,2 miljonit 5 aasta jooksul (tõhususe sääst pluss kiirem juhtumite lahendamine).
- *Variant B*: kolme ministeeriumi vahel jagatud isikutuvastusteenus, rahaliselt väärtustatud kasu £6,4 miljonit 5 aasta jooksul.

Naiivne äriloogika A jaoks võrdleb £7,2 miljonit kasu £5 miljoni kuluga ja raporteerib kasu-kulu suhteks 1,44 : 1 — näiliselt tugev. Kuid kuna A ja B konkureerivad samade £5 miljoni pärast, on A valimise alternatiivkulu B loobutud £6,4 miljoni suurune kasu. A *neto*argument realistliku alternatiivi suhtes on ainult £7,2 mln − £6,4 mln = £0,8 miljonit, mitte kogu £7,2 miljoni suurune pealkirjanumber. Kui kolmas variant C pakuks samade £5 miljoni eest £7,5 miljonit kasu, hävitaks A rahastamine C asemel £0,3 miljonit avalikku väärtust, kuigi A enda äriloogika paistab eraldi võetuna täielikult põhjendatud.

**Kohaliku omavalitsuse töötajate aeg**: nõukogu kolmeliikmeline andmemeskond saab ehitada kas eluasemejärjekorra töölaua (hinnanguliselt säästab 400 ametnikutundi aastas, väärtusega £28 tunnis = £11 200 aastas) või toetuspettuste triaažitööriista (hinnanguliselt ennetab £85 000 aastas ebaõigeid makseid). Töölaua ehitamise alternatiivkulu on £85 000 aastas loobutud kasu, mitte ainult andmemeskonna palgakulu — „tasuta“ sisemise arenduse tegelik kulu on palju suurem kasu, mida meeskond oleks võinud mujal toota.

## Seos tarkvaraarendusega

Inseneride võimekus avalikus asutuses on ise piiratud eelarve — sprindi maht, mitte naelad — ja sama distsipliin kehtib otse:

- Nimetage alati võrdlusalus: funktsiooni äriloogika peaks ütlema, mida sama meeskonna nädalad veel tarnida võiksid, mitte ainult selle enda tulu.
- Käsitlege lauset „meil on vaba inseneri võimekust“ alternatiivkulu analüüsi alguse, mitte lõpuna — vabal võimekusel on ikkagi parim alternatiivne kasutus, isegi kui see kasutus on tehnilise võla tasumine (vt [tehniline võlg kui avaliku väärtuse kulumine](../tehniline-võlg-kui-avaliku-väärtuse-kulumine/)).
- Siduge see otse teemaga [raha eest saadav väärtus](../raha-eest-saadav-väärtus/): VFM-i „säästlikkuse“ test on ilma ausa alternatiivkulu võrdlusaluseta mõttetu; ja teemaga [viivituse kulu avalikes programmides](../viivituse-kulu-avalikes-programmides/), mis hinnastab sama loobutud alternatiivi loogika ajamõõdet.

## Lõksud

- **Võrdlemine „mitte midagi tegemisega“ järgmise parima alternatiivi asemel.** Green Book nõuab „minimaalse tegevuse“ lähtealust just seepärast, et tegelik alternatiivkulu on harva null; äriloogika, mis ületab ainult „mitte midagi tegemise“ lati, ei ole näidanud, et see ületab realistliku alternatiivi.
- **Ministeeriumidevahelise konkurentsi eiramine sama raha pärast.** Eelarveread, mis paistavad ühe direktoraadi sees sihtotstarbelised, konkureerivad sageli kõrgemal tasandil (kulutuste ülevaatus, kapitaliprogramm), kus tegelik alternatiivkulu realiseerub.
- **Eeldus, et vabanenud töötajate ajal pole edasist väärtust.** „Säästetud“ aeg loob väärtust ainult siis, kui see suunatakse millegi väärtusliku juurde; kui alternatiivset kasutust ei ole, on sääst teoreetiline.

## Allikad

- HM Treasury, "The Green Book: Central Government Guidance on Appraisal and Evaluation" (2022).
  <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- HM Treasury, "The Magenta Book: Central Government Guidance on Evaluation" (2020).
  <https://www.gov.uk/government/publications/the-magenta-book>
- Claxton K, et al. "Methods for the estimation of the NICE cost-effectiveness threshold." Health Technology Assessment, 2015;19(14) — kanooniline empiiriline näide alternatiivkulust kui siduvast piirangust fikseeritud avalikus eelarves. <https://www.journalslibrary.nihr.ac.uk/hta/hta19140/>
