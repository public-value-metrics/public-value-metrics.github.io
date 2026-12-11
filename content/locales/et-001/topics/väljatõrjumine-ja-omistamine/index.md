# Väljatõrjumine ja omistamine

Väljatõrjumine tekib siis, kui programmi näiline kasu saavutatakse tegevuse või kasu äravõtmisega kusagilt mujalt, mitte millegi uue loomisega — teie võit on kellegi teise kaotus. Omistamine on sellega seotud küsimus, kui suure osa täheldatud tulemusest võib teie sekkumine tegelikult enda arvele kirjutada, kui sellesse panustasid ka teised osalised ja tegurid. Mõlemad on Ühendkuningriigi avaliku sektori hindamisjuhistes standardsed korrektsioonid surnud kaalu ja lekke kõrval, ja mõlemad jäetakse rutiinselt vahele mõjuväidetes, mis paistavad palju tugevamad, kui nad on.

## Miks see on oluline

Kohaliku omavalitsuse ettevõtlustoetuse skeem, mis aitab 50 kauplusel kolida taaselustamispiirkonda, võib raporteerida „toetatud 50 ettevõtet, loodud 200 töökohta“ — kuid kui need ettevõtted lihtsalt kolisid naaberkaubandustänavalt, selle asemel et laieneda, siis töökohad tõrjuti välja, mitte ei loodud, ja kogu linnaosa (või piirkonna) netomõju võib olla nullilähedane. HM Treasury Magenta Book ja kauaaegne Additionality Guide käsitlevad väljatõrjumist kohustusliku mahaarvamisena just seepärast, et kohalikud edulood on tavalised ka siis, kui need ei too riiklikku ega piirkondlikku netokasu — väärtus on lihtsalt liikunud, sageli selle piirkonna või osaliste kahjuks, kes selle kaotasid. Struktuurifondide hindamisjuhised (mida kasutati endiste ELi Regionaalarengu Fondi programmide ja nende kodumaiste järglaste, näiteks UK Shared Prosperity Fundi puhul) vormistavad selle kolmel ruumilisel tasandil: kohalik väljatõrjumine (linna sees), piirkondlik väljatõrjumine (piirkonna sees) ja riiklik väljatõrjumine (üle kogu Ühendkuningriigi), sest sekkumine võib olla ühel tasandil täiendav ja laiemal tasandil puhas väljatõrjumine — tööhõiveprogramm, mis tõmbab töötajaid naaberlinnast, on riiklikult neutraalne, isegi kui see paistab kohaliku eduna.

Omistamine on sõsarprobleem partnerlusrohkes tarnes, mis on nüüd sotsiaalsektori ja asutusteülese avaliku teenuse töö norm. Kui kolm organisatsiooni osutavad ühiselt kodutuse ennetamise teenust, võib iga organisatsiooni aastaaruanne iseseisvalt võtta au sama tänaval magamise vähenemise eest — aruannete peale kokku võib väidetav mõju ületada täheldatud tegelikku muutust, mõnikord mitmekordselt. Magenta Booki juhised panuse analüüsi (contribution analysis) kohta on olemas just seepärast, et randomiseeritud omistamine ühele osalisele on mitme asutuse tarnes sageli võimatu, ja aus vastus on sageli „me panustasime sellesse tulemusse“, mitte „me põhjustasime selle tulemuse“.

## Arvutus

Väljatõrjumine standardse netomõju arvutuskäigu osana (vt kogu ahela kohta [täiendavus ja surnud kaal](../täiendavus-ja-surnud-kaal/)):

```
Netolisamõju = brutotulemus − surnud kaal − väljatõrjumine − leke, × mitmikmõju

Väljatõrjumise määr = mujalt ümber suunatud kasu/tegevus
                      / kogu täheldatud brutokasu/-tegevus
```

Omistamist, kui ühte tulemusse panustavad mitu osalist, väljendatakse tavaliselt panuse osakaaluna, mitte täpse protsendina, sest seda ei saa tavaliselt mõõta sama rangusega kui väljatõrjumist:

```
Omistatav osakaal ≈ f(põhjusliku panuse tugevus, teiste osaliste panused,
                      välised ja kontekstuaalsed tegurid)

Väidetav mõju ei tohi kunagi ületada:
  Σ (iga partneri omistatav osakaal) ≤ 100 % kogu täheldatud tulemusest
```

## Läbitöötatud näide

**Taaselustamistoetus**: nõukogu kaubandustänavate toetusskeem teatab, et rahastatud piirkonnas loodi 200 uut jaekaubanduse töökohta. Järeluuring leiab, et 60 neist töökohtadest tulid ettevõtetest, mis kolisid samast linnaosast naabruses asuvalt rahastamata kaubandustänavalt, ja veel 30 tulid riiklikest kettidest, mis avasid filiaale, mis oleks avatud kusagil piirkonnas toetusest olenemata.

```
Väidetud bruto töökohad = 200
Kohalik väljatõrjumine = 60 (kolisid linnaosa sees)
Piirkondlik väljatõrjumine = 30 (oleks piirkonnas avatud niikuinii)

Täiendavad töökohad neto (linnaosa tasandil) = 200 − 60 = 140
Täiendavad töökohad neto (piirkonna tasandil) = 200 − 60 − 30 = 110
```

Aus pealkirjanumber sõltub geograafilisest mõõtkavast, mis rahastajale korda läheb — riiklikul või piirkondlikul tasandil hinnatud Treasury äriloogika peaks kasutama 110, mitte linnaosa tasandi 140, ja kindlasti mitte toorest 200.

**Mitme asutuse kodutuseteenus**: kolm partnerorganisatsiooni (nõukogu, eluaseme heategevusorganisatsioon ja tervishoiuasutus) osutavad ühiselt tänaval magamise vähendamise teenust. Tänaval magajate arv piirkonnas vähenes aasta jooksul 30 inimese võrra. Iga organisatsiooni enda aastaaruanne väidab: „Me vähendasime tänaval magamist 30 võrra“ — kokku liidetuna väidavad kolm aruannet 90 aidatud inimest, kolm korda rohkem kui tegelik vähenemine. Panuse analüüs, mis määrab igale partnerile osakaalu (näiteks 40 % nõukogu, 35 % heategevusorganisatsioon, 25 % tervishoiuasutus, dokumenteeritud rolli ja sõltumatu hinnangu põhjal), raporteeriks vastavalt 12, 10,5 ja 7,5, mis annavad kokku õigesti täheldatud 30.

## Seos tarkvaraarendusega

Väljatõrjumine ja omistamine kujundavad seda, kuidas mitme asukoha või mitme partneriga tarne mõju jälgimise ja tulemuste aruandluse süsteemid peaksid olema üles ehitatud:

- Geograafiline ja organisatsiooniline ulatus peaksid olema igas mõjutöölauas selged esmaklassilised väljad — „linnaosa kohta“ ja „piirkonna kohta“ raporteeritud sama näitaja on erinevad numbrid, ja süsteem, mis need kokku sulatab, toodab numbreid, mida ei saa portfelli tasandil ühitada.
- Kui mitu partnerit tarnivad ühiselt, peaks tulemuste süsteem salvestama panuse osakaalud (või vähemalt märkima ühise omistamise), selle asemel et lasta iga partneri aruandlusmoodulil iseseisvalt väita 100 % jagatud tulemusest — muidu liialdavad portfelli koondaruanded kogumõjuga, mõnikord tugevalt.
- See seostub teemadega [sotsiaalne tulu investeeringult](../sotsiaalne-tulu-investeeringult/) ja [toetuste tulemuste aruandlus](../toetuste-tulemuste-aruandlus/): SROI või IRIS+ arvutus, mis eirab väljatõrjumist või omistab jagatud tulemusi üle, annab paisutatud suhtarvu, mis auditile või kordamisele vastu ei pea.

## Lõksud

- **Kohaliku edu raporteerimine laiemat väljatõrjumist kontrollimata.** Programm võib kõige väiksemal aruandlustasandil paista väga edukas ja olla laiemal tasandil neutraalne või isegi negatiivne; nimetage alati geograafiline mõõtkava, mille kohta netoarv kehtib.
- **Ühistarne iga partneri lubamine täit au võtma.** Kui panuse osakaalud pole kokku lepitud ja dokumenteeritud, liialdab partnerite koondaruandlus kogumõjuga — kontrollige, et partnerite väited ei annaks kokku rohkem kui täheldatud kogutulemus.
- **Omistamise käsitlemine täpse protsendina, kuigi see on tegelikult hinnang.** Panuse analüüs annab erinevalt randomiseeritud kontrafaktuaalist kaitstava hinnangu, mitte mõõdetud fakti; esitage see asjakohase määramatusega, mitte näilise täpsusega.
- **Väljatõrjumise eiramine turule suunatud sekkumistes.** Ettevõtlustoetus, tööhõiveskeemid ja kohapõhine taaselustamine on klassikalised suure väljatõrjumisega kategooriad; käsitlege väljatõrjumise kontrolli nende puhul kohustuslikuna, mitte valikulisena.

## Allikad

- HM Treasury, "The Magenta Book: Central Government Guidance on Evaluation" (2020), sh juhised panuse analüüsi kohta. <https://www.gov.uk/government/publications/the-magenta-book>
- HM Treasury / Department for Business, Innovation and Skills, "Additionality Guide: A Standard Approach to Assessing the Additional Impact of Interventions" (3. väljaanne).
- Euroopa Komisjon, "Evalsed: The Resource for the Evaluation of Socio-Economic Development" — juhised kohaliku, piirkondliku ja riikliku väljatõrjumise tasandite kohta.
- Mayne J. "Contribution Analysis: An Approach to Exploring Cause and Effect." ILAC Brief No. 16, 2008.
