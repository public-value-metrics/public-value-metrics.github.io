# Efektiivse altruismi kulutõhusus

Efektiivse altruismi (EA) kulutõhususe arutluskäik järjestab heategevuslikke sekkumisi hea koguse järgi — enamasti väljendatuna päästetud eludes või saavutatud tervisekasus kulutatud dollari kohta — ja suunab raha sellesse sekkumisse, mis ostab piiril kõige rohkem head. GiveWell on valdkonna mõjukaim praktik: see avaldab väikese „tippheategevusorganisatsioonide“ nimekirja kohta selgesõnalisi, ajakohastatud hinnanguid kulu kohta päästetud elu ja tulemuse kohta ning soovitab annetajatel anda sellele, kellel on praegu parima määraga ruumi lisarahastuseks.

## Miks see on oluline

GiveWell nimetab oma avaldatud metoodikas kulutõhusust peamiseks kriteeriumiks: see otsib tõenditega toetatud sekkumisi, hindab nende kulutõhusust ühises ühikus ja järjestab sellel ühel teljel täiesti seosetuid eesmärke — malaariavastased voodivõrgud, A-vitamiini lisandid, rahaülekanded, vaktsineerimise stiimulmaksed. See on QALY/DALY-laadse arutluskäigu otsene ülevõtmine tervishoiuökonoomikast filantroopiasse: nii nagu tervishoiusüsteem küsib „mitu QALY-t naela kohta piiril“, küsib GiveWell „mitu elu või eluaastat dollari kohta piiril“ ja käsitleb eesmärke pärast ühisesse ühikusse teisendamist asendatavatena. Vt selle arutlusraamistiku avaliku sektori sugulase kohta [kulutõhususe analüüs valitsuses](../kulutõhususe-analüüs-valitsuses/).

Enim tsiteeritud GiveWelli näitaja puudutab Against Malaria Foundationit (AMF), mis jagab insektitsiidiga töödeldud voodivõrke. GiveWelli avaldatud näites (2020. aasta rahastusandmete põhjal) rahastas ligikaudu $4500 piisavalt võrke ühe surma ärahoidmiseks, arvestades ebatäiuslikku võrkude kasutust, suremust ilma võrkudeta ja korrektsiooni asendatavuse (funging) jaoks — võimalust, et AMF oleks osa sellest rahast saanud teistelt annetajatelt niikuinii. GiveWell ütleb selgesõnaliselt, et see näitaja muutub ajas ja geograafiliselt, kui malaaria levimus, võrkude hind ja rahastuslüngad muutuvad, ning et elu päästmise kulu eeldatakse üldiselt aja jooksul tõusvat, sest kõige odavamad võimalused kasutatakse ära esimesena; see on meetodi näide, mitte fikseeritud hind.

## Arvutus

```
Kulutõhusus = sekkumise kulu / toodetud hea ühikud
              (nt $ päästetud elu kohta, $ ärahoitud DALY kohta, $ QALY kohta)

GiveWelli ahel voodivõrkude programmi puhul, illustratiivselt:
  $ ostetud ja kohale toimetatud võrgu kohta
    ÷ tegelikult kasutatud võrkude osakaal
    ÷ võrgu kohta kaitstud inimesed
    × aastane suremus ilma võrkudeta
    × võrgu kasutamisele omistatav suremuse vähenemine (RCT tõenditest)
    × kaitseaastad võrgu kohta
    ÷ asendatavuse korrektsioon (raha, mis tõrjub välja teiste annetajate rahastuse)
  = $ päästetud elu kohta (kontrafaktuaalse rahastuse mõjust puhastatult)
```

See ahel on oluline, sest iga samm on koht, kus kulutõhususe hinnangud sageli eksivad — vt lõkse allpool —, ja sest see teeb selgeks, et „kulu päästetud elu kohta“ ei ole kunagi toores täheldatud hind; see on modelleeritud hinnang, mis on ehitatud mitmest eraldi ebakindlast sisendist.

## Läbitöötatud näide

Kaks hüpoteetilist sekkumist, mõlemad tõenditega toetatud, konkureerivad samade piiril olevate £100 000 pärast:

- **Voodivõrgud (AMF-i laadne)**: ligikaudu $4500 päästetud elu kohta GiveWelli avaldatud näites 2020. aasta andmete põhjal, st väga ligikaudu 20 päästetud elu £100 000 kohta, sõltuvalt kasutatud vahetuskursist ja aastast.
- **Ussirohu programm**: üldse mitte usutavat suremuskasu, kuid tugevad tõendid lapsepõlves ussirohu andmise pikaajalise sissetulekukasu kohta; GiveWell väärtustab seda sissetulekukasu, mitte päästetud elude kaudu, mistõttu on seda ilma ühise ühikuta raske voodivõrkudega otse võrrelda. GiveWell kasutab selgesõnalist „moraalsete kaalude“ raamistikku, et teisendada mõlemad järjestamiseks üheks sisemiseks ühikuks.

EA meetodi distsipliin seisneb selles, et see sunnib võrdluse avalikuks, selle asemel et rahastada mõlemat, sest mõlemad „kõlavad hästi“. Vt [sotsiaalne tulu investeeringult](../sotsiaalne-tulu-investeeringult/) samaväärse sundmehhanismi kohta, mida kasutavad Ühendkuningriigi sotsiaalsed ettevõtted ja kohalikud teenuste tellijad ning mis esitab sama küsimuse — mis on parim tulu naela kohta — rahaliselt väärtustatud väärtuse, mitte elude/DALY-de keeles.

## Seos tarkvaraarendusega

Insenerid, kes ehitavad EA-suunitlusega rahastajatele (Open Philanthropy, GiveWell ise, efektiivse annetamise platvormid nagu Giving What We Can) annetusplatvorme, toetuste sobitamise tööriistu või mõjutöölaudu, peavad esitama kulutõhususe hinnanguid vahemikena koos nimetatud eeldustega, mitte üksikute numbritena — aluseks oleval mudelil on mitu korrutuslikku ebakindlat sisendit, ja selle kokkusurumine töölaual üheks numbriks esitab valesti kindluse, mida GiveWell ise nimetab. Versioonige iga hinnang avaldamiskuupäeva järgi; GiveWell vaatab oma numbreid uute RCT tõendite või rahastuslünkade andmete saabudes üle, mõnikord oluliselt, ja platvorm, mis hoiab vana numbrit vahemälus, muutub vaikselt valeks.

## Lõksud

- **Kulutõhususe hinnangu käsitlemine fikseeritud hinnana.** See on mudeli väljund mitme ebakindla korrutusliku sisendiga (kasutusmäärad, baassuremus, asendatavuse korrektsioon); nimetage kuupäev ja versioon.
- **Asendatavuse/väljatõrjumise eiramine.** Organisatsiooni rahastamine, mis oleks raha teiselt annetajalt niikuinii saanud, ostab vähem kontrafaktuaalset head, kui pealkiri viitab — vt [täiendavus ja surnud kaal](../täiendavus-ja-surnud-kaal/) ning [väljatõrjumine ja omistamine](../väljatõrjumine-ja-omistamine/).
- **Ühildumatute ühikute võrdlemine ilma teisenduseta.** „Päästetud elud“ ja „sissetulekukasu“ ei ole ilma selgesõnalise moraalsete kaalude raamistikuta otse võrreldavad; nende kõrvuti esitamine nii, nagu oleksid need võrreldavad, on kategooriaviga.
- **Valdkonnatunneli nägemine.** Ainult ühe valdkonna sees järjestamine (nt ainult globaalse tervise heategevusorganisatsioonid) ja võitja nimetamine „kõige kulutõhusamaks heategevusorganisatsiooniks“ liialdab väitega; GiveWelli valdkondadeülene järjestus on teadlikult kitsas (globaalne tervis ja heaolu), mitte universaalne.

## Allikad

- GiveWell, "Our criteria." <https://www.givewell.org/how-we-work/our-criteria>
- GiveWell, "How Much Does It Cost to Save a Life?" (February 2024 version). <https://www.givewell.org/how-much-does-it-cost-to-save-a-life/february-2024-version>
- GiveWell, Against Malaria Foundation review. <https://www.givewell.org/charities/amf>
- Giving What We Can, on cost-effectiveness across causes. <https://www.givingwhatwecan.org/>
