# Loogikamudel

Loogikamudel on lineaarne skeem, mis ühendab programmi sisendid, tegevused, väljundid, tulemused ja mõju ning mida loetakse vasakult paremale vastutusahelana: ressursid lähevad sisse, tegevused toimuvad, väljundid toodetakse, abisaajate olukord muutub ja mõju koguneb laiemal või pikemal ajaskaalal. See on standardne struktuur, mille alusel rahastajad ja audiitorid ootavad programmilt aruandlust, ning tagasisuunas kaardistatud [muutuse teooria](../muutuse-teooria/) ettepoole suunatud vaste.

## Miks see on oluline

HM Treasury Magenta Book nimetab loogikamudelit programmihindamise disaini kohustuslikuks osaks, ja sellised rahastajad nagu National Lottery Community Fund ehitavad oma taotlus- ja aruandlusvormid just selle viieveerulise ahela ümber. Selle väärtus seisneb selles, et see sunnib programmi ühel skeemil välja ütlema, mida see kulutab, mida sellega teeb, mida toodab ja — mis kõige olulisem — mis peaks selle tulemusel muutuma, sellise täpsusega, mida proosalõik kipub varjama. Loogikamudel, millel on täidetud sisendite ja tegevuste veerg, kuid tühi või ebamäärane tulemuste veerg, on esimese pilguga diagnoositav, ja just seepärast rahastajad seda küsivad.

## Arvutus

Loogikamudel on pigem struktuurne ahel kui valem:

```
Sisendid         Tegevused         Väljundid           Tulemused             Mõju
(rakendatud      (mida nendega     (otsesed,           (muutus               (pikaajaline,
 ressursid)       tehakse)          loendatavad         abisaajatele)         elanikkonna tasandi
                                    tooted)                                   või süsteemne muutus)
```

Iga veerg peaks olema eelmisest täpsem: sisendid on see, mida kulutate, tegevused on see, mida teete, väljundid on see, mis tarnitakse olenemata mõjust, tulemused on see, mis selle tulemusel muutub — eristus, mida käsitleb täielikult teema [tulemused versus väljundid](../tulemused-versus-väljundid/) —, ja mõju on püsiv, sageli ainult osaliselt omistatav pikaajaline muutus.

## Läbitöötatud näide

**Kohalik omavalitsus (digitaalne võlanõustamisteenus)**:

- Sisendid: £180 000 aastaeelarve, 4,0 täistööajaga nõustajat, juhtumihaldussüsteem.
- Tegevused: teavitussessioonid, individuaalsed võlanõustamise kohtumised.
- Väljundid: 900 läbiviidud kohtumist; 750 väljastatud võla- ja toetuskava.
- Tulemused: 6 kuu järelkontrollini jõudnud klientidest 60 % (750-st 450) teatavad võlgnevuste vähenemisest, keskmiselt £1200 kliendi kohta — kokku £540 000 võlgnevuste vähenemist.
- Mõju: kahe aasta jooksul teenuse kliendibaasist tulevate kodutuse taotluste mõõdetav vähenemine, mis on sellele teenusele omistatav ainult osaliselt koos muude sekkumistega (vt [kontrafaktuaalne analüüs](../kontrafaktuaalne-analüüs/)).

**Heategevusorganisatsioon (toidupanga suunamispartnerlus)**:

- Sisendid: £45 000, 1,5 täistööajaga koordinaatorit, partnerluslepingud 12 suunava asutusega.
- Tegevused: suunamiste triaaž, pakkide pakkimine ja jagamine.
- Väljundid: 5000 toidupakki jagatud 1100 leibkonnale.
- Tulemused: 68 % küsitletud leibkondadest (1100-st 748) teatavad 4 nädala järelkõnes paranenud toiduga kindlustatusest.
- Mõju: panus kohaliku kriisiteenuste nõudluse vähenemisse, tõendatud ainult piirkonna koondstatistikas, mitte omistatav ainult sellele heategevusorganisatsioonile.

## Seos tarkvaraarendusega

Loogikamudel on peaaegu sõna-sõnaline andmemudel tulemuste süsteemile: sisendid ja tegevused on tegevusandmed, mis teil juba on (kulud, töötajad, sessioonide logid); väljundeid on lihtne mõõta, sest need loendatakse osutamise hetkel; tulemused nõuavad teadlikult kavandatud järelandmete kogumist (küsitlused, haldusandmete linkimine), mida ei teki, kui keegi seda ei ehita; mõju nõuab tavaliselt lingitud, pikiuuringu- või elanikkonna tasandi andmeid väljaspool ühe programmi süsteeme. Aruandlustööriistu ehitavad insenerid peaksid suunama tellijaid määratlema tulemus- ja mõjunäitajad disainietapis, selle asemel et vaikimisi piirduda ainult väljundite töölauaga, sest seda toetavad tehinguandmed juba niigi. Vt [sotsiaalne tulu investeeringult](../sotsiaalne-tulu-investeeringult/) meetodi kohta, mis väärtustab just tulemuste ja mõju veerge, ning [kasu realiseerimine](../kasu-realiseerimine/) selle jälgimise kohta, kas mõjuveerg tegelikult saavutati.

## Lõksud

- **Väljunditel peatumine.** Töölaud, mis raporteerib läbiviidud kohtumisi või jagatud pakke ja vihjab kasule, raporteerib tegevust, mitte tulemusi — vt [tulemused versus väljundid](../tulemused-versus-väljundid/).
- **Veergude vahel puudub sõnastatud põhjuslik seos.** Loogikamudel nimetab ahela, kuid mitte seda, miks tegevused peaksid tootma väljundeid, mis omakorda peaksid tootma tulemusi; see arutluskäik kuulub [muutuse teooriasse](../muutuse-teooria/), ja loogikamudel, mille taga seda pole, on testimata.
- **Selle käsitlemine ühekordse taotlusdokumendina.** Loogikamudelid, mis koostatakse ainult rahastustaotluse rahuldamiseks ja mida kunagi ei uuendata, lakkavad peegeldamast seda, mida programm tegelikult teeb.
- **Omistamise roomamine mõjuveerus.** Elanikkonna tasandi muutuse väitmine üksnes ühe programmi põhjustatuna, ilma kontrafaktuaalita, liialdab sellega, mida tõendid toetavad.

## Allikad

- HM Treasury, Magenta Book (2020), Chapter 3. <https://www.gov.uk/government/publications/the-magenta-book>
- National Lottery Community Fund, logic model guidance. <https://www.tnlcommunityfund.org.uk/>
- W.K. Kellogg Foundation, "Logic Model Development Guide" (2004). <https://www.wkkf.org/resource-directory/resources/2004/01/logic-model-development-guide>
