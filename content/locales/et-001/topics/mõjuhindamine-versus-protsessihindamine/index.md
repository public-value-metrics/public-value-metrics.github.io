# Mõjuhindamine versus protsessihindamine

Mõjuhindamine küsib, kas programm põhjustas oma kavandatud tulemused. Protsessihindamine küsib, kas programm viidi tegelikult ellu nii, nagu kavandatud — kellele, millise doosiga ja milliste takistuste või soodustegurite saatel. Need on erinevad küsimused, mis nõuavad erinevaid meetodeid, ja HM Treasury Magenta Book peab mõlema koos tellimist standardpraktikaks, sest nõrk või null mõjutulemus on üksi tõlgendamatu: see ei ütle, kas programmi aluseks olev teooria oli vale või kas head teooriat lihtsalt kunagi korralikult ellu ei viidud.

## Miks see on oluline

Valitsuse hindamised on korduvalt leidnud, et programmil puudub mõõdetav mõju, ilma et oleks olnud protsessihindamist, mis selgitaks, miks — jättes tellijad võimetuks eristama olukorda „see idee ei tööta“ (teooria ebaõnnestumine) olukorrast „seda ideed ei ole kunagi korralikult proovitud“ (elluviimise ebaõnnestumine). Medical Research Councili juhend keeruliste sekkumiste protsessihindamise kohta, mis avaldati 2015. aastal ajakirjas BMJ ja mida tsiteeritakse laialt koos Magenta Bookiga, vormistas truuduse (fidelity), doosi ja haarde põhiasjadeks, mida protsessihindamine peab mõõtma. Mõjuhindamise tellimine ilma protsessihindamiseta riskib tõeliselt hea programmidisaini hülgamisega, sest see viidi ellu poolele kavandatud sihtrühmast murdosa kavandatud intensiivsusega — viga, mille ärahoidmiseks on süsteemiehitaja heal positsioonil, sest elluviimise truudus on täpselt see, mida tegevusandmete süsteemid suudavad peaaegu reaalajas koguda.

## Arvutus

```
Protsessihindamine küsib:
 - Kas see viidi ellu sihtrühmale kavandatud doosi/intensiivsusega?
 - Kas elluviimine vastas loogikamudeli / muutuse teooria disainile?
 - Millised takistused või soodustegurid elluviimist mõjutasid?
 Meetodid: truuduse kontrollid eelnevalt määratud lävede suhtes, juhtumiuuringud,
           intervjuud, elluviimise haldusandmed.

Mõjuhindamine küsib:
 - Mis muutus ja kui suur osa sellest muutusest on omistatav programmile?
 Meetodid: RCT, DiD, PSM, RDD — vt impact-evaluation-methods — kontrafaktuaali suhtes.

Ühendatud diagnoos:
 Mõju puudub + kõrge truudus   → teooria ebaõnnestumine: mudel ise ei andnud tulemust
 Mõju puudub + madal truudus   → elluviimise ebaõnnestumine: mudelit pole kunagi korralikult testitud
 Mõju leitud + kõrge truudus   → korrake kindlalt
 Mõju leitud + madal truudus   → uurige edasi: mõju võib olla habras või asukohapõhine
```

## Läbitöötatud näide

**Kohalik omavalitsus (vanemlusprogramm)**: erinevuste erinevuse meetodil tehtud mõjuhindamine leiab laste heaolu mõõdikus +2 protsendipunkti muutuse — statistiliselt mitteolulise. Sellega paralleelselt tehtud protsessihindamine leiab, et programm jõudis ainult 210 pereni 500 sihitud perest (42 % haare), ja neist ainult 95 täitsid eelnevalt määratud truuduse läve, milleks oli osalemine vähemalt 75 % sessioonidest — 19 % algselt kavandatud haardest. Järeldus: nõrk mõjutulemus on kooskõlas elluviimise ebaõnnestumisega, mitte tõendiga, et programmi mudel ei tööta; asjakohane vastus on parandada suunamisteed, mis põhjustas 58 % väljalangevuse, mitte hüljata programmi disaini.

**Heategevusorganisatsioon (digioskuste programm)**: mõjuhindamine leiab tugeva mõju (+18 protsendipunkti digitaalse enesekindluse skooris), ja paralleelne protsessihindamine kinnitab 92 % truudust kavandatud õppekavale kõigis 12 elluviimiskohas. Koos võttes saab rahastaja programmi kindlalt laiendada, sest on näidatud, et mõju püsib järjekindlalt, mitte ei ole ühe ebatavaliselt hea asukoha tulemus.

## Seos tarkvaraarendusega

Protsessihindamise andmed on just see, mida elluviimissüsteemid suudavad hästi koguda: kohalolek plaani suhtes, sessioonide doos ja väljalangevus suunamis- või registreerimislehtri igas etapis — sama lehtrianalüütika, mida insenerid juba tootefunktsioonide jaoks ehitavad, rakendatuna hoopis sotsiaalprogrammi elluviimise torustikule. Truuduse ja haarde mõõdikute edastamine programmijuhtidele peaaegu reaalajas, selle asemel et oodata toetusperioodi lõpu hindamist, laseb katkise suunamistee parandada programmi keskel, selle asemel et see avastataks alles pärast rahastusperioodi lõppu. Vt [mõjuhindamise meetodid](../mõjuhindamise-meetodid/) põhjuslike disainide kohta, millega protsessihindamine paaritatakse, [muutuse teooria](../muutuse-teooria/) ja [loogikamudel](../loogikamudel/) disaini kohta, mille suhtes protsessihindamine truudust kontrollib, ning [kasu realiseerimine](../kasu-realiseerimine/) elluviimise jälgimise kohta kuni lubatud tulemusteni.

## Lõksud

- **Ainult mõjuhindamise tellimine.** Siis ei saa nulli või nõrka tulemust tõlgendada teooria või elluviimise ebaõnnestumisena, ja just see eristus on oluline järgmise sammu otsustamisel.
- **Protsessihindamise käsitlemine pehme lisana.** See vajab sama rangust ja eelnevalt määratud truuduse kriteeriume kui mõjudisain, muidu variseb see tulemuste saabudes anekdoodiks kokku.
- **„Õigel ajal ja eelarve piires“ ning „kavandatud viisil ellu viidud“ segiajamine.** Protsessihindamine kontrollib truudust mudelile — doos, sihtrühm, sisu —, mitte projektijuhtimise foori (RAG) olekut.
- **Truuduse lävede eelregistreerimata jätmine.** Kui otsustatakse tagantjärele, mis loetakse „piisavaks doosiks“, paistab iga pettumust valmistava mõjutulemuse selgitus tagantjärele vabandusena.

## Allikad

- HM Treasury, Magenta Book (2020). <https://www.gov.uk/government/publications/the-magenta-book>
- Moore G, et al., "Process evaluation of complex interventions: Medical Research Council guidance." BMJ 2015;350:h1258. <https://www.bmj.com/content/350/bmj.h1258>
- National Audit Office, programme evaluation reports. <https://www.nao.org.uk/>
