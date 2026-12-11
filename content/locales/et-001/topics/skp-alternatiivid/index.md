# SKP alternatiivid

SKP alternatiivid on mõõdikud, mis on loodud selle tabamiseks, mida sisemajanduse koguprodukt oma ülesehituselt eirab: tasustamata hoolduskoormus, keskkonna ammendumine, sissetulekute jaotus ja see, kas kasv tegelikult elusid parandab. Tuntuimad on tõelise arengu indikaator (Genuine Progress Indicator, GPI) ja Bhutani rahvusliku õnne koguindeks (Gross National Happiness, GNH); kõige mõjukamalt põhjendas nende tõsiselt võtmise vajadust 2009. aasta Stiglitzi-Seni-Fitoussi komisjon. Valitsuse töölaudu või KPI-süsteeme ehitavate inseneride jaoks on küsimus „milline number loeb arenguks“ disainiotsus, millel on päris tagajärjed selle jaoks, mida rahastatakse.

## Miks see on oluline

Simon Kuznets, kes ehitas 1930. aastatel üles USA rahvamajanduse arvepidamise, hoiatas 1934. aastal Kongressi, et „rahva heaolu saab rahvatulu mõõtmisest vaevalt järeldada“ — hoiatus, millest näitaja kasvas peaaegu kohe välja. SKP loeb naftareostuse koristamise kasvuks ja vanema tasustamata lapsehoiu mitte millekski; see ei erista kulutusi, mis loovad püsivat heaolu, kulutustest, mis üksnes tasakaalustavad juba tehtud kahju. Prantsusmaa president Nicolas Sarkozy kokku kutsutud ning Joseph Stiglitzi, Amartya Seni ja Jean-Paul Fitoussi juhitud komisjon teatas 2009. aastal, et statistikasüsteemid peaksid nihutama rõhku „majandusliku tootmise mõõtmiselt inimeste heaolu mõõtmisele“ ja et jätkusuutlikkust tuleks jälgida praegusest heaolust eraldi, mitte ühte numbrisse kokku sulatatuna. SKP alternatiivid viivad selle soovituse ellu. GPI, mille töötas 1990. aastatel välja mõttekoda Redefining Progress, tuginedes William Nordhausi ja James Tobini 1972. aasta majandusliku heaolu mõõdule (Measure of Economic Welfare), alustab eratarbimisest (nagu SKP) ning liidab seejärel turuvälised kasud, mille SKP välja jätab (kodutöö, vabatahtlik töö), ja lahutab kaitse- ja ammendumiskulud (kuritegevus, saaste, pendelränne, ressursside kahanemine), mida SKP ekslikult positiivseks loeb. Bhutani GNH-indeks, mida haldab GNH Centre Bhutan (<https://www.gnhcentre.bt/>), läheb veelgi kaugemale ja asendab kasvu riigi põhiseadusliku eesmärgina: see koondab 33 näitajat 9 valdkonnast — psühholoogiline heaolu, tervis, haridus, ajakasutus, kultuuriline mitmekesisus, valitsemine, kogukonna elujõud, ökoloogiline mitmekesisus ja elatustase — üheks piisavusel põhinevaks skooriks, mida kasutatakse otse valitsuse poliitikaettepanekute sõelumiseks.

## Arvutus

```
GPI = eratarbimiskulud
      + turuvälised kasud (kodutöö, vabatahtlik töö, kõrgharidus)
      − kaitse- ja sotsiaalsed kulud (kuritegevus, saaste, pendelränne, perede lagunemine)
      − loodus- ja sotsiaalse kapitali ammendumine (ressursside kahanemine, põllumaa kadu)

GNH piisavusskoor valdkonna kaupa:
  inimene on valdkonnas „piisav“, kui ta ületab läve igas selle näitajas
  Õnneindeks = (% elanikkonnast, kes on piisav ≥ 6 valdkonnas 9-st)
               + („veel mitte õnnelike“ vähemuse kaalutud keskmine puudujääk)
```

## Läbitöötatud näide

**Piirkond, GPI**: eratarbimine on $50 mld. Liitke kodutöö ja vabatahtliku töö hinnanguline väärtus $12 mld (asenduskulu palgamäärade järgi — vt [vabatahtliku aja väärtus](../vabatahtliku-aja-väärtus/)). Lahutage pendelrände ummikute ($3 mld), kuritegevuse ($4 mld) ja pikaajalise ressursside ammendumise ($6 mld) hinnangulised aastakulud:

```
GPI = 50 + 12 − 3 − 4 − 6 = 49 ($ mld)
```

Kui SKP kasvas sel aastal $50 miljardilt $55 miljardile (+10 %), kuid kaitse- ja ammendumiskulud kasvasid kiiremini kui tarbimine, võib GPI langeda isegi siis, kui SKP tõuseb — „lävehüpotees“, millele GPI uurijad viitavad kõrge sissetulekuga majanduste puhul alates ligikaudu 1970. aastatest, kui kasv jätkus, kuid GPI jäi platoole.

**Kodanik, GNH**: vastaja ületab piisavuse läve 9 valdkonnast 7-s (tervis, haridus, elatustase, kogukonna elujõud, kultuuriline mitmekesisus, ökoloogiline mitmekesisus, ajakasutus), kuid jääb alla psühholoogilises heaolus ja valitsemises. Kuna 7 ≥ 6, loetakse ta pearvestuses „õnnelikuks“; indeks jälgib eraldi tema kahe puudujäägi sügavust, et napp läbimine ei oleks eristamatu mugavast.

## Seos tarkvaraarendusega

- KPI-töölaud, mis on modelleeritud ainult läbilaskevõime või kulutuste järgi (SKP muster), jätab süstemaatiliselt tähelepanuta selle läbilaskevõime tekitamisel tehtud kahju — tugipiletite mahu käsitlemine „kaasatusena“, mitte „kasutaja hädana“, on tarkvaratarne versioon naftareostuse kasvuks lugemisest.
- GPI-laadne arvestus on kasulik auditimuster iga [avaliku sektori KPI](../avaliku-sektori-kpi-d/) komplekti jaoks: küsige iga pealkirja väljundmõõdiku kohta, millist kaitsekulu see vaikselt tekitab (ümbertöö, intsidentidele reageerimine, läbipõlemine), ja arvestage see maha, nagu GPI arvestab kaitsekulutused tarbimisest maha.
- GNH valdkonnapõhise piisavuse meetod — läbis/ei läbinud iga mõõtme kohta, seejärel koondamine — on struktuurilt sama tehnika mis [mitmekriteeriumiline otsuseanalüüs](../mitmekriteeriumiline-otsuseanalüüs/) ja seda tasub taaskasutada kõikjal, kus üks skalaarne skoor peidaks kriitiliselt läbikukkuva mõõtme.

## Lõksud

- **GPI käsitlemine täpse rahvamajanduse arvepidamisena** — erinevalt SKP-st puudub GPI-l üks standardiseeritud metoodika; eri uuringud kaaluvad pendelrände kulusid, vabatahtlikku aega või ressursside ammendumist erinevalt, nii et uuringutevahelised GPI võrdlused on palju vähem usaldusväärsed kui riikidevahelised SKP võrdlused.
- **GNH tervikuna ülevõtmine teise poliitikakultuuri** — selle valdkondade kaalud ja piisavuse läved määrati Bhutani konsultatsioonide kaudu; numbri kopeerimine ilma aluseks oleva konsultatsiooniprotsessita annab õõnsa mõõdiku, mida keegi ei usalda.
- **Eeldus, et SKP alternatiiv asendab kulu-tulu hindamise** — need on diagnostilised, kogu majandust hõlmavad näitajad, mitte üksiku programmi otsustusvahendid; selleks kasutage hoopis [sotsiaalset kulu-tulu analüüsi](../sotsiaalne-kulu-tulu-analüüs/).

## Allikad

- Stiglitz JE, Sen A, Fitoussi J-P. "Report by the Commission on the Measurement of Economic Performance and Social Progress." (2009) <https://ec.europa.eu/eurostat/documents/118025/118123/Fitoussi+Commission+report>
- GNH Centre Bhutan. <https://www.gnhcentre.bt/>
- Redefining Progress. "The Genuine Progress Indicator: A Tool for Sustainable Development."
- Nordhaus WD, Tobin J. "Is Growth Obsolete?" (1972), NBER.
