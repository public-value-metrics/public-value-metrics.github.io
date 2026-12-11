# Põlvkondadevaheline õiglus ja jätkusuutlik diskonteerimine

Tulevaste kulude ja kasude diskonteerimine nüüdisväärtusesse on avalikus hindamises standardpraktika — vt [sotsiaalne diskontomäär](../sotsiaalne-diskontomäär/) —, kuid iga positiivne diskontomäär, mis aastakümnete või sajandite jooksul liitub, kahandab kauge tuleviku tänastes mõistetes nulli suunas. Otsuste puhul, mille tagajärjed ulatuvad sajandi või rohkem ette — kliimamuutus, tuumajäätmed, elurikkuse kadu, pensionide jätkusuutlikkus —, muutub see matemaatiline fakt eetiliseks: tavaline diskonteerimine võib panna katastroofilise kahju tulevastele põlvkondadele nüüdisväärtuses paistma vaevalt vältimist väärivana.

## Miks see on oluline

Ramsey võrrand, mille tuletas Frank Ramsey 1928. aastal, jagab diskontomäära kaheks komponendiks: puhas ajaeelistus (δ, kui palju me lihtsalt eelistame praegust hilisemale, jõukusest sõltumata) ja jõukuse kasvu mõju (η × g, kui palju me diskonteerime, sest tulevased põlvkonnad on eeldatavasti rikkamad, nii et lisanael on neile vähem oluline). Ühendkuningriigi Green Booki standardne pikaajaline diskontomäär on ehitatud sellele võrrandile ja järgib *kahanevat* skaalat, mitte ühtlast määra — disain, mis tugineb Martin Weitzmani tööle „gammadiskonteerimisest“, mis näitab, et kui tulevane diskontomäär ise on ebakindel, kahaneb matemaatiliselt kindluse ekvivalendi määr, mida peaksite rakendama, ajas, sest mida kaugemale vaadata, seda rohkem domineerivad madala määraga stsenaariumid. Sir Nicholas Sterni juhitud Stern Review on the Economics of Climate Change (2006) viis eetilise arutelu kaugemale: Stern väitis, et puhas ajaeelistus tuleks seada nulli lähedale (ta kasutas δ ≈ 0,1 %, mis peegeldab ainult tsivilisatsiooni lõpetava katastroofi väikest tõenäosust, mitte tõelist oleviku eelistamist tulevikule), andes tavapärasest Green Booki praktikast palju madalama efektiivse diskontomäära ja vastavalt palju suurema tänase põhjenduse kliimameetmeteks. Kriitikud (eelkõige William Nordhaus) väitsid, et Sterni nullilähedane määr on eetiliselt kaitstav, kuid vastuolus tegelikult täheldatud säästmis- ja investeerimiskäitumisega. Lahkarvamus ei ole tehniline joonealune märkus — see on üksik suurim põhjus, miks kaks võrdselt ranget majandusteadlast võivad jõuda väga erinevatele järeldustele selle kohta, kui palju peaks praegune põlvkond tuleviku nimel ohverdama, ja see on põhjus, miks pika horisondiga avalike investeeringute hindamist toetav tarkvara peab oma diskonteerimise eeldused avalikustama, mitte matma neid arvutustabeli vaikeväärtusse.

## Arvutus

```
Ramsey võrrand:   r = δ + η × g

  r = sotsiaalne diskontomäär
  δ = puhas ajaeelistus (kannatamatuse määr, jõukusest sõltumatu)
  η = tarbimise piirkasulikkuse elastsus (lisatarbimise kahanev
      väärtus inimeste rikastudes)
  g = elaniku kohta tarbimise oodatav kasvumäär

Green Booki kahanev pikaajaline skaala (ligikaudne, praegu avaldatud vahemikud):
  Aastad 0–30:    3,5 %
  Aastad 31–75:   3,0 %
  Aastad 76–125:  2,5 %
  Aastad 126–200: 2,0 %
  Aastad 201–300: 1,5 %
  Aastad 301+:    1,0 %

Stern Review parameetrid: δ ≈ 0,1 %, η = 1, g ≈ 1,3 %  → r ≈ 1,4 %
```

## Läbitöötatud näide

**100 aasta pärast välditud £1 kahju väärtus täna** kolme diskonteerimisrežiimi korral:

```
Green Booki ühtlane lühiajaline määr (3,5 %, püsiv 100 aastat):
  PV = 1 / (1,035)^100 ≈ 1 / 31,19 ≈ £0,032   (3,2 penni)

Green Booki kahanev skaala (3,5 % aastatel 1–30, 3,0 % aastatel 31–75,
2,5 % aastatel 76–100):
  tegur(1–30)  = 1,035^30  ≈ 2,807
  tegur(31–75) = 1,03^45   ≈ 3,782
  tegur(76–100)= 1,025^25  ≈ 1,854
  kogutegur ≈ 2,807 × 3,782 × 1,854 ≈ 19,68
  PV = 1 / 19,68 ≈ £0,051   (5,1 penni)

Sterni-laadne nullilähedane puhas ajaeelistus (r ≈ 1,4 % ühtlaselt):
  PV = 1 / (1,014)^100 ≈ 1 / 3,997 ≈ £0,250   (25,0 penni)
```

Sama sajandi pärast välditud £1 kahju on täna väärt 3,2, 5,1 või 25 penni, sõltuvalt puhtalt sellest, millist diskonteerimistava kasutatakse — peaaegu kaheksakordne vahemik, mis otsustab, kas kõrge alginvesteeringu ja sajandi pärast saabuva tasuvusega kliimamõju leevendamise projekt ületab üldse positiivse NPV lati. See on teema keskse hoiatuse mehhanism: iga sisuliselt positiivse ühtlase määra juures kustutatakse piisavalt kauge tulevikukahju hindamisest aritmeetiliselt, olenemata selle tegelikust raskusest.

## Seos tarkvaraarendusega

- Iga pika horisondiga hindamis- või äriloogikatööriist (taristu, kliimaga kohanemine, pensionide modelleerimine) peaks rakendama Green Booki *kahanevat* skaalat, mitte ühte ühtlast määra — ühtlase määra vaikeväärtus sisaldab vaikselt palju tugevamat tulevikuvastast kallutatust, kui Ühendkuningriigi valitsuse praegused juhised ette näevad.
- Diskontomäär ja horisont peaksid hindamistarkvaras alati olema nähtavad ja auditeeritavad parameetrid, koos arvutuse tundlikkusega nende suhtes selgesõnaliselt näidatuna (nagu ülaltoodud näites) — määra matmine konfiguratsioonifaili kutsub esile just selle „varjatud eetilise valiku“, mille eest Sterni-Nordhausi arutelu hoiatab; see haakub läbipaistvuse punktiga teemas [looduskapitali arvestus](../looduskapitali-arvestus/) ja on üldiselt teema [sotsiaalne diskontomäär](../sotsiaalne-diskontomäär/) aluseks.
- Kui programmi kasud on selgesõnaliselt põlvkondadevahelised (üleujutuskaitse, looduskapitali taastamine, pikaajaline digitaristu), peaks [sotsiaalne kulu-tulu analüüs](../sotsiaalne-kulu-tulu-analüüs/) raporteerima tulemused vähemalt kahe diskonteerimiseelduse korral (Green Booki standard ja madala määra tundlikkusjuhtum), mitte ühe punkthinnanguna, et otsustajad näeksid, kuidas ainuüksi diskontomäära valik vastust liigutab.

## Lõksud

- **Ühe diskonteeritud NPV esitamine ilma tundlikkusvahemikuta** — arvestades, kui palju ainuüksi diskontomäär pika horisondiga projektide vastust muudab, liialdab ühe määraga NPV olulisel määral täpsusega; raporteerige alati vahemik, mis hõlmab vähemalt Green Booki standardit ja madala määra stsenaariumi.
- **Lühiajalise ühtlase määra (3,5 %) rakendamine mitme sajandi hindamisele** — Green Booki enda juhised sätestavad kahaneva skaala just seepärast, et ühtlast määra peeti üle umbes 30 aasta sobimatuks; selle kasutamine ikkagi alahindab pikaajalisi kulusid.
- **δ (puhta ajaeelistuse) käsitlemine puhtalt tehnilise parameetrina** — Sterni nullilähedane väärtus ja Green Booki kõrgem kaudne väärtus on mõlemad kaitstavad ainult eetiliste seisukohtadena selle kohta, kui palju kaalu olevik tulevikule võlgneb, mitte empiiriliselt „õigete“ või „valede“ numbritena; tarkvara peaks eelduse nähtavaks tegema, selle asemel et esitada üht arvu objektiivselt õigena.

## Allikad

- Stern N. "The Economics of Climate Change: The Stern Review." Cambridge University Press, 2006.
- Ramsey FP. "A Mathematical Theory of Saving." The Economic Journal, 1928.
- Weitzman ML. "Gamma Discounting." American Economic Review, 2001.
- HM Treasury. "The Green Book: Central Government Guidance on Appraisal and Evaluation" (lisa 6, diskontomäärade skaala).
- Nordhaus WD. "A Review of the Stern Review on the Economics of Climate Change." Journal of Economic Literature, 2007.
