# Muutuse teooria

Muutuse teooria on selgesõnaline, tagasisuunas kaardistatud põhjuslik rada pikaajalisest eesmärgist eeltingimuste ja tegevusteni, mis peavad selle saavutamiseks olemas olema, koos eeldustega, mis iga lüli ühendavad. See ehitatakse, alustades soovitud tulemusest ja küsides korduvalt „mis peab olema tõsi vahetult enne seda, et see juhtuks?“, kuni jõuate tegevusteni, mida saate tegelikult ellu viia — mis on [loogikamudeli](../loogikamudel/) suunale vastupidine, ja seepärast täiendavad need kaks teineteist, mitte ei ole omavahel asendatavad.

## Miks see on oluline

Tagasisuunas kaardistamise meetodi vormistasid Center for Theory of Change ja ActKnowledge, tuginedes hindaja Carol Weissi tööle programmi eelduste selgesõnaliseks muutmisel, et neid saaks testida, mitte võtta usu peale. Ühendkuningriigi toetuste hindamine on selle otse omaks võtnud: HM Treasury Magenta Book käsitleb muutuse teooriat iga hindamisdisaini lähtepunktina, ja sellised rahastajad nagu National Lottery Community Fund nõuavad taotlejatelt selle sõnastamist enne ettepaneku rahastamist. Tarkvarainsenerile on see oluline seepärast, et muutuse teooria on dokument, mis peaks määrama, mida teie süsteem peab mõõtma — kui põhjusahel ütleb, et „toetuste kasutuselevõtt sõltub sellest, kas taotlejad saavad isikustatud arvutuse“, on see testitav väide, mille tõendamiseks või ümberlükkamiseks saab teie toodet instrumenteerida.

## Arvutus

Muutuse teooria on pigem struktuurne kui numbriline. Iga lüli peaks kandma nii eeldust kui ka näitajat, mis võiks näidata, et eeldus on väär:

```
Pikaajaline tulemus (eesmärk)
  ↑ eeltingimus + eeldus + näitaja
Vahetulemus N
  ↑ eeltingimus + eeldus + näitaja
  ...
Vahetulemus 1
  ↑ eeltingimus + eeldus + näitaja
Tegevused / sekkumised
  ↑ pühendatud ressursid
Sisendid
```

See struktuur toidab otse [mõjuhindamise meetodeid](../mõjuhindamise-meetodid/), mis on olemas selleks, et testida, kas iga lüli eeldused tegelikult peavad, ja [kontrafaktuaalset analüüsi](../kontrafaktuaalne-analüüs/), mis testib, kas pikaajaline tulemus oleks toimunud niikuinii.

## Läbitöötatud näide

**Kohalik omavalitsus (kodutuse ennetamine)**: pikaajaline tulemus on väljatõstmise ohus olevate leibkondade püsivad üürisuhted 12 kuu möödudes.

- Eeltingimus: leibkondadel on realistlik ja jõukohane võlgnevuste tagasimaksekava.
  Eeldus: juhtumikorraldaja läbiräägitud kavad on jätkusuutlikumad kui kohtu määratud kavad.
  Näitaja: 6 kuu möödudes endiselt kehtivate kavade %.
- Eeltingimus: leibkonnad taotlevad toetusi, millele neil on õigus.
  Eeldus: digitaalne toetuste kalkulaator suurendab korrektseid taotlusi võrreldes paberblankettidega.
  Näitaja: taotluste täpsusmäär, võrreldes enne ja pärast tööriista kasutuselevõttu.
- Tegevused: juhtumikorraldaja triaaž, digitaalne toetuste kalkulaator, võlgnevuste läbirääkimine.

120 leibkonnast koosnevas pilootrühmas pidas toetuste kalkulaatori eeldus paika 102 leibkonna (85 %) puhul, kes seejärel taotlesid korrektselt, mida tõendas järgnev protsessihindamine — andes programmimeeskonnale tõendid just selle lüli kohta, mitte ühe otsast lõpuni väite ennetatud kodutuse kohta.

**Heategevusorganisatsioon (noorte mentorlus)**: pikaajaline tulemus on koolist väljaarvamiste vähenemine. Tagasisuunas kaardistatud eeltingimused: parem emotsioonide reguleerimine → usalduslik üks-ühele suhe mentoriga → järjepidev iganädalane kontakt kahe veerandi jooksul. Teooria teeb selgeks, et „järjepideva iganädalase kontakti“ eeltingimuse puudumine (näiteks mentorite vahetumise tõttu) ennustab, et tulemus ei järgne, mis on testitav ja ümberlükatav väide, mitte lootus.

## Seos tarkvaraarendusega

Muutuse teooria peaks kujundama toote andmemudeli enne, kui ehitatakse ainsatki töölauda: tuvastage, millised lülid vajavad näitajat, ja instrumenteerige just nende jaoks, selle asemel et vaikimisi logida seda, mida on kõige lihtsam logida. See distsiplineerib ka teekaardi arutelusid — funktsioon, mis ei vasta ühelegi ahela lülile, ei ole ilmselgelt ehitamist väärt. Vt [loogikamudel](../loogikamudel/) ettepoole suunatud vastutusahela kohta, mis ehitatakse pärast teooria kokkuleppimist, [sotsiaalne tulu investeeringult](../sotsiaalne-tulu-investeeringult/) meetodi kohta, mis sõltub muutuse teooriast väärtustatavate tulemuste ulatuse määramisel, ja [tulemused versus väljundid](../tulemused-versus-väljundid/) eristuse kohta, millest vahetulemuste lülid sõltuvad.

## Lõksud

- **Selle segiajamine loogikamudeliga.** Muutuse teooria on põhjuslik ja selgitav (miks me usume, et see töötab); loogikamudel on järjestikune ja kirjeldav (mis juhtub millises järjekorras). Ainult ühe koostamine jätab puudu kas „miks“ või vastutusjälje.
- **Eelduste kaudseks jätmine.** Tagasisuunas kaardistamise kogu väärtus on testitavate eelduste esiletoomine; muutuse teooria, mis lihtsalt loetleb kaste ja nooli, nimetamata, mis võiks iga lüli vääraks muuta, on dekoratsioon.
- **Selle ühekordne koostamine ja riiulile panemine.** Rahastustaotluse jaoks kirjutatud ja kunagi üle vaatamata muutuse teooria lakkab olemast kasulik hetkel, mil tõendid hakkavad mõnele lülile vastu rääkima.
- **Huvirühmade sisendi vahelejätmine.** Täielikult tellijate poolt ilma eesliini töötajate või abisaajate sisendita ehitatud muutuse teooria kipub kodeerima eeldusi, mida keegi teenust osutavatest inimestest tegelikult ei usu.

## Allikad

- Center for Theory of Change. <https://www.theoryofchange.org/>
- ActKnowledge. <https://www.actknowledge.org/>
- HM Treasury, Magenta Book (2020), Chapter 3. <https://www.gov.uk/government/publications/the-magenta-book>
- National Lottery Community Fund, theory of change guidance. <https://www.tnlcommunityfund.org.uk/>
