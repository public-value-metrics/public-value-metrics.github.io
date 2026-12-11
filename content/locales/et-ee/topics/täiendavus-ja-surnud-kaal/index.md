# Täiendavus ja surnud kaal

Täiendavus küsib, kas sekkumine põhjustas tulemuse, mida muidu ei oleks tekkinud. Surnud kaal on selle peegelpilt: see osa tulemusest, mis oleks saabunud niikuinii, ka ilma programmi, toetuse või subsiidiumita. Peaaegu iga valitsusprogrammi või heategevusorganisatsiooni mõjuväide liialdab oma mõjuga seni, kuni surnud kaal on maha arvatud. Seepärast peavad Ühendkuningriigi hindamisjuhised seda iga pealkirjanumbri esimeseks ja kõige olulisemaks korrektsiooniks.

## Miks see on oluline

„Aitasime 500 ettevõttel kasvada“ kõlab saavutusena. Kui aga 300 neist oleks kasvanud niikuinii — sest kohalik majandus taastus, sest neil olid muud rahastamisvõimalused, sest nad olid kasvuteel juba enne programmi algust —, siis on programmi tegelik täiendav panus 200, mitte 500. HM Treasury Magenta Book ja HM Treasury ning BISi kauaaegne „Additionality Guide“ (koostatud algselt regionaalarengu- ja taaselustamisprogrammide jaoks ning sellest ajast laialt kasutusel kogu Ühendkuningriigi valitsuse hindamistöös) vormistavad surnud kaalu standardse netomõju arvutuskäigu esimese sammuna: brutomõju miinus surnud kaal, miinus väljatõrjumine, miinus leke, korrigeerituna mitmikmõjuga, võrdub netolisamõju. Selle sammu vahelejätmine on kõige levinum viis, kuidas avaliku ja sotsiaalsektori mõjuväiteid paisutatakse, olgu teadlikult või mitte. Toetusprogramm, mis mõõdab ainult osalejate brututulemusi ja millel puudub võrdlusrühm, ei suuda eristada enda mõju sellest, mis oleks juhtunud igal juhul.

Surnud kaal ei ole kindel protsent. See sõltub täielikult konkreetse sihtrühma ja sekkumise kontrafaktuaalist (vt [kontrafaktuaalne analüüs](../kontrafaktuaalne-analüüs/)). Endiste regionaalarenguagentuuride aegsed Inglismaa regionaalarengu hindamised leidsid sõltuvalt ettevõtlustoetuse liigist tavaliselt 20–60 % suuruse surnud kaalu. Seepärast esitavad usaldusväärsed programmihindamised surnud kaalu järgi korrigeeritud vahemiku, mitte ühte eeldatud arvu, ja seepärast nõuavad sellised rahastajad nagu National Lottery Community Fund ja Big Society Capital, et toetuse saajad käsitleksid tulemuste aruandluses surnud kaalu selgesõnaliselt, selle asemel et esitada osalejate brutoarvu.

## Arvutus

Standardne netomõju korrigeerimise järjekord Ühendkuningriigi hindamisjuhistes (Magenta Book; HM Treasury/BIS Additionality Guide; ESIF-i ja struktuurifondide hindamisjuhised):

```
Brutotulemus
  − Surnud kaal       (mis oleks juhtunud niikuinii)
  − Väljatõrjumine    (mujalt ümber paigutatud, mitte loodud tegevus või kasu — vt
                       displacement-and-attribution)
  − Leke              (kasu, mis langeb sihtrühmast või -piirkonnast välja)
  × Mitmikmõju        (täiendav kaudne või tuletatud majandustegevus, kui see on positiivne)
  = Netolisamõju
```

Surnud kaalu määr osakaaluna:

```
Surnud kaalu määr = tulemused, mis oleks saabunud ka ilma sekkumiseta
                    / kõik täheldatud brutotulemused

Netolisatulemused = brutotulemused × (1 − surnud kaalu määr)
```

## Läbitöötatud näide

**Ettevõtlustoetuse programm**: piirkondlik toetusskeem teatab, et 500 toetatud ettevõttel suurenes järgmisel aastal tööhõive keskmiselt 3 töökoha võrra — brutoväide on 1500 töökohta.

Sarnastest toetust mittesaanud ettevõtetest koostatud sobitatud võrdlusrühm (vt [kontrafaktuaalne analüüs](../kontrafaktuaalne-analüüs/)) näitab sama perioodi tulemuste põhjal, et 40 % toetatud ettevõtete tööhõive kasvust oleks tekkinud niikuinii.

```
Surnud kaalu määr = 40 %
Täiendavad töökohad neto = 1500 × (1 − 0,40) = 900 töökohta
```

Programmi ausalt raporteeritav saavutus on 900 töökohta, mitte 1500 — 40 % vähem üksnes surnud kaalu korrektsiooni tõttu, enne kui väljatõrjumist või leket on üldse arvesse võetud.

**Heategevusorganisatsiooni tööhõiveprogramm**: heategevusorganisatsioon aitab tööle 200 pikaajalist töötut hinnaga £600 000 (bruto £3000 ühe tööle aitamise kohta). Riiklikud tööturuandmed näitavad, et ilma igasuguse sekkumiseta leiab ligikaudu 15 % võrreldavast pikaajaliste töötute rühmast samal perioodil töö tööturu loomuliku liikumise kaudu.

```
Surnud kaalu määr = 15 %
Täiendavad tööle aitamised neto = 200 × (1 − 0,15) = 170
Tegelik kulu täiendava tööle aitamise kohta = £600 000 / 170 ≈ £3529
```

Brutokulu ühe tööle aitamise kohta (£3000) alahindab heategevusorganisatsiooni täiendava panuse tegelikku kulu ligikaudu 15 % võrra.

## Seos tarkvaraarendusega

Täiendavus ja surnud kaal puudutavad otseselt kõiki, kes ehitavad avalikule või sotsiaalsektorile mõju mõõtmise või toetuste haldamise tarkvara:

- Tulemuste aruandlussüsteemid peaksid juba ülesehituselt koguma andmeid võrdlus- või baasrühma kohta, mitte ainult osalejate tulemusi. Kontrafaktuaali lisamine tagantjärele süsteemile, mis käivitati ilma selleta, on palju raskem kui andmekogumise sisseehitamine algusest peale (vt [kontrafaktuaalne analüüs](../kontrafaktuaalne-analüüs/)).
- Töölauad, mis näitavad ainult osalejate brutoarvu, liialdavad rahastajatele ja järelevalveasutustele mõjuga süstemaatiliselt. Kui surnud kaalu hinnangud on olemas (hindamiskirjandusest või võrdlusrühmast), peaks tarkvara näitama surnud kaalu võrra vähendatud arvu brutoarvu kõrval, mitte selle asemel.
- See haakub otse teemaga [sotsiaalne tulu investeeringult](../sotsiaalne-tulu-investeeringult/): SROI suhe on usaldusväärne alles siis, kui surnud kaal (ja väljatõrjumine) on väidetud brutotulemustest maha arvatud. SROI kalkulaator, mis selle sammu vahele jätab, annab paisutatud suhtarve, mis kontrollile vastu ei pea.

## Lõksud

- **Brutotulemuste esitamine nii, nagu oleksid need kõik täiendavad.** See on toetuste ja programmide aruandluses kõige levinum mõju mõõtmise viga; enne pealkirjanumbri avaldamist küsige alati: „Kas see oleks juhtunud niikuinii?“
- **Eeldus, et üks surnud kaalu protsent kehtib kõikjal.** Surnud kaal erineb sektoriti, sihtrühmiti ja kohalike majandusolude järgi väga palju. Kasutage võrdlusrühma või sektoripõhiseid tõendeid, mitte mõne sootuks teise hindamise arvu.
- **Surnud kaalu ja väljatõrjumise segiajamine.** Surnud kaal puudutab samade osalejate kontrafaktuaalseid tulemusi; väljatõrjumine puudutab mõju teistele inimestele või kohtadele — vt [väljatõrjumine ja omistamine](../väljatõrjumine-ja-omistamine/). Nende kokkusulatamine viib korrektsiooni topeltarvestuse või alaarvestuseni.
- **Osalejate endi hinnang surnud kaalule.** Kui küsida abisaajatelt „Kas see oleks juhtunud ka ilma meie abita?“, tulevad surnud kaalu hinnangud süstemaatiliselt madalad (osalejad kipuvad tunnustama programmi); sõltumatu võrdlusrühm on palju usaldusväärsem.

## Allikad

- HM Treasury, "The Magenta Book: Central Government Guidance on Evaluation" (2020).
  <https://www.gov.uk/government/publications/the-magenta-book>
- HM Treasury / Department for Business, Innovation and Skills, "Additionality Guide: A Standard Approach to Assessing the Additional Impact of Interventions" (3. väljaanne), koostatud algselt koos English Partnershipsi ja Housing Corporationiga.
- Euroopa Komisjon, "Evalsed: The Resource for the Evaluation of Socio-Economic Development" — juhised surnud kaalu, väljatõrjumise ja lekke käsitlemiseks struktuurifondide hindamisel.
- National Lottery Community Fund, "Guidance on Outcomes and Impact Reporting." <https://www.tnlcommunityfund.org.uk/>
