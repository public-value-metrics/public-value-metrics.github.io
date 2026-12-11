# Annetaja tulu investeeringult

Annetaja tulu investeeringult on see, mida konkreetse annetaja nael tulemustes tegelikult ostab — mitte heategevusorganisatsiooni tegevussuhtarvud ja mitte heategevusorganisatsiooni enda tulu kogu eelarvelt. See raamib ROI organisatsiooni vaatenurgast (kui tõhusalt me tegutseme) ümber annetaja vaatenurka (mida minu piirpanus muudab), ja neid kaht numbrit käsitletakse rutiinselt ja ekslikult ühe ja sama asjana.

## Miks see on oluline

Heategevusorganisatsiooni enda „ROI“, niivõrd kui seda väljendit üldse kasutatakse, kirjeldab tavaliselt midagi sellist nagu [kulu abisaaja kohta](../kulu-abisaaja-kohta/) või [heategevusorganisatsiooni üldkulude suhe](../heategevusorganisatsiooni-üldkulude-suhe/) — organisatsiooni tõhususe mõõdikud. Annetaja ROI on hoopis teine küsimus: arvestades, et sellel heategevusorganisatsioonil on juba muud tulu, mida lisab *selle* annetaja raha piiril? Kui heategevusorganisatsioon tarniks sama programmi konkreetse £10 000 kingitusega või ilma — sest tal on rohkesti reserve või sest mõni teine rahastaja oleks lünga täitnud —, on selle kingituse annetaja ROI nullilähedane, ükskõik kui hea heategevusorganisatsiooni üldine üldkulude suhe või kulu tulemuse kohta ka ei paistaks.

See on sama täiendavuse küsimus, mis on aluseks [raha eest saadava väärtuse](../raha-eest-saadav-väärtus/) hindamisele Ühendkuningriigi avalikes kulutustes ning [täiendavusele ja surnud kaalule](../täiendavus-ja-surnud-kaal/) programmihindamises: loodud väärtust saab rahastaja arvele kirjutada ainult niivõrd, kuivõrd seda poleks muidu juhtunud. Suured annetajate nõustamise platvormid ja efektiivse annetamise organisatsioonid (Giving What We Can, GiveWell) ehitavad oma soovitused selgesõnaliselt selle eristuse ümber, küsides mitte „kas see on hea heategevusorganisatsioon“, vaid „kas sellel heategevusorganisatsioonil on täitmata ruumi lisarahastuseks, nii et minu kingitus on täiendav“.

## Arvutus

```
Annetaja ROI ≠ heategevusorganisatsiooni tegevustõhusus

Annetaja ROI  ≈  (kingitusega saavutatud tulemus) − (tulemus, mis oleks
                  saabunud ilma selleta, st kontrafaktuaal)
                 ─────────────────────────────────────────────────
                                 Kingituse suurus

Peamised sisendid:
  - Ruum lisarahastuseks (kas heategevusorganisatsioon on piiril rahastuspiiratud?)
  - Asendatavus (funging) (kas mõni teine annetaja oleks lünga täitnud?)
  - Piirkulutõhusus konkreetsel rahastustasemel (kulud tõusevad sageli,
    kui sekkumine laieneb kõige kergemini kättesaadavast sihtrühmast kaugemale)
```

Vt [efektiivse altruismi kulutõhusus](../efektiivse-altruismi-kulutõhusus/) selle kohta, kuidas GiveWell küsimust „ruum lisarahastuseks“ praktikas rakendab, ja [kontrafaktuaalne analüüs](../kontrafaktuaalne-analüüs/) üldise meetodi kohta.

## Läbitöötatud näide

Annetaja valib kahe £5000 kingituse vahel:

- **Heategevusorganisatsioon C**: on täielikult rahastatud põhiprogrammiga, £2 miljoni reservidega ja rahastajate ootenimekirjaga; piiril olev £5000 läheb tõenäoliselt reservidesse või madalama prioriteediga tegevusse. Hinnanguline annetajapõhine lisatulemus: minimaalne — raha ei muuda ilmselgelt seda, mis juhtub.
- **Heategevusorganisatsioon D**: väike, tõenditega toetatud programm, mis on avalikult teatanud, et peab järgmises kvartalis ilma täiendava £50 000-ta 200 inimest tagasi saatma, ja on sellest kogunud £42 000. Piiril olev £5000 rahastab väga tõenäoliselt päris lisategevust — näiteks 20 täiendavat teenindatud inimest heategevusorganisatsiooni enda teatatud kuluga £250 abisaaja kohta.

Sama kingituse suurus, sama annetaja, radikaalselt erinev annetaja ROI — mitte seepärast, et heategevusorganisatsioon C oleks halvem organisatsioon (tal võib olla üldiselt parem kulu tulemuse kohta), vaid seepärast, et tema piirrahastuse lünk on juba suletud.

## Seos tarkvaraarendusega

Annetusplatvormid ja annetussoovituste tööriistad näitavad liiga sageli ainult organisatsiooni tasandi tõhususmõõdikuid (üldkulude suhe, kulu abisaaja kohta), sest just neid avaldavad heategevusorganisatsioonid aastaaruannetes ja neid on kõige lihtsam võrdlustabelisse tõmmata. Annetaja ROI korrektne esitamine nõuab teistsugust, raskemini hangitavat andmepunkti: heategevusorganisatsiooni teatatud praegust rahastuslünka ehk „ruumi lisarahastuseks“, mis muutub aasta jooksul ja on harva struktureeritud andmed. Platvormid, mis tahavad toetada tõelist annetaja ROI arutluskäiku, vajavad kas otsest voogu rahastuslünkade avalikustamistest (nagu GiveWell oma soovitatud heategevusorganisatsioonide jaoks käsitsi peab) või selgesõnalist lahtiütlust, et võrdlustabel näitab organisatsiooni tõhusust, mitte annetaja täiendavust. Vt [heategevusorganisatsiooni üldkulude suhe](../heategevusorganisatsiooni-üldkulude-suhe/) mõõdiku kohta, millega annetaja ROI-d kõige sagedamini ja ekslikult segi aetakse.

## Lõksud

- **Heategevusorganisatsiooni tõhususe ja annetaja täiendavuse segiajamine.** Hästi juhitud, madalate üldkuludega heategevusorganisatsioonil võib ikkagi olla nullilähedane annetaja piir-ROI, kui see ei ole rahastuspiiratud.
- **Asendatavuse eiramine.** Kui suur institutsionaalne rahastaja oleks lünga igal juhul katnud, tõrjub üksikannetaja kingitus selle rahastaja raha välja, selle asemel et lisada uut tegevust.
- **Lineaarse kulutõhususe eeldamine mastaabi kasvades.** Kõige odavamalt kättesaadavaid abisaajaid teenindatakse sageli esimesena; piirkulu tulemuse kohta tõuseb programmi laienedes sageli, nii et järgmise naela ROI ei ole sama mis juba kulutatud keskmise naela ROI.
- **Teatamata rahastuslünk.** Heategevusorganisatsioon või platvorm, mis ei oska öelda, mida järgmised £X rahastaksid, ei saa toetada tõelist annetaja ROI väidet, ainult keskmise kulu oma.

## Allikad

- Giving What We Can, on funding gaps and cost-effectiveness in donation decisions. <https://www.givingwhatwecan.org/>
- GiveWell, "Our criteria" (ruum lisarahastuseks kui selgesõnaline kriteerium). <https://www.givewell.org/how-we-work/our-criteria>
- HM Treasury, the Green Book: appraisal and evaluation in central government. <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-governent>
