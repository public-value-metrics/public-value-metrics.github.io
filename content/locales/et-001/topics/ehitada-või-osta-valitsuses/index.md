# Ehitada või osta valitsuses

Ehitamise ja ostmise võrdlus on struktureeritud, riskiga korrigeeritud võrdlus eritellimusel arenduse ning kommertsliku või standardlahenduse soetamise vahel, diskonteeritud [omamise kogukulu](../omamise-kogukulu-valitsuse-it-s/), väärtuseni jõudmise aja ja riski alusel. Valitsus on oma ülesehituselt ostev sektor — Technology Code of Practice eeldab vaikimisi standard- ja pilvelahendusi —, kuid ministeeriumide inseneride meeskonnad eelistavad ikka ehitada, samadel põhjustel nagu ehitajad kõikjal.

## Miks see on oluline

Government Digital Service'i Technology Code of Practice (<https://www.gov.uk/guidance/the-technology-code-of-practice>) ja sellega kaasnevad Service Manuali juhised ehitamise või ostmise otsustamiseks suunavad ministeeriume põhjendama eritellimusel arendust eelduse vastu, et standardvõimekus tuleb osta, mitte ehitada, ning et ainult tõeliselt uudne ja missiooni eristav võimekus õigustab eritellimusel koodi. HM Treasury Green Booki täiendavad juhised optimismikallutatuse kohta, mis tuginevad Mott MacDonaldi 2002. aasta ülevaatele suurtest avalikest hangetest, annavad IT-projektidele kõigist hinnatud kategooriatest kõige laiema tõstevahemiku: kapitalikulude hinnanguid soovitatakse enne hindamises kasutamist tõsta madalamas otsas 10 % ja kõrgemas otsas kuni 200 %, mis peegeldab seda, kui halvasti on tarkvaraarendusi avalikes hangetes ajalooliselt alahinnatud. Ehitamise ja ostmise analüüs on olemas just selleks, et see riskikorrektsioon jõuaks lauale enne heakskiitu, mitte ei ilmuks hiljem aasta sees lisaraha taotlusena.

## Arvutus

```
Võrrelge sama 3–5-aastase horisondi jooksul, diskonteerituna Green Booki
sotsiaalse diskontomääraga (vt social-discount-rate.md):

NPV_variant = PV(kasud, nihutatud väärtuseni jõudmise aja võrra) − PV(TCO)

Riskikorrektsioonid (Green Booki optimismikallutatuse muster):
  ehitamise kulu × 1,1–3,0            (IT-projektide tõstevahemik, Mott MacDonald)
  ehitamise väärtuseni jõudmise aeg + 40–60 % (eelnev juurutusviivitus)
  ostmine: lisage selle asemel integratsiooni tegelikkuse kontroll ja lepingust väljumise kulud

Otsustegurid selles järjekorras, milles need tavaliselt otsustavad:
  1. eristumine — kas see võimekus on missioon või torustik?
  2. väärtuseni jõudmise aeg × viivituse kulu (vt cost-of-delay-in-public-programmes.md)
  3. riskiga korrigeeritud omamise kogukulu
```

## Läbitöötatud näide

Kohalik omavalitsus vajab täiskasvanute sotsiaalhoolekande juhtumihaldussüsteemi. Ostmine: SaaS hinnaga £180 000 aastas, kasutusel 4 kuu pärast. Ehitamine: hinnanguliselt £900 000 pluss £150 000 aastas hoolduseks, kasutusel 14 kuu pärast.

```
Riskiga korrigeeritud ehituskulu = 900 000 × 1,4 = £1 260 000
5 aasta TCO:
  ostmine  = 180 000 × 5 = £900 000
  ehitamine = 1 260 000 + 150 000 × 5 = £2 010 000

Viivituse liige: süsteem väldib £40 000 kuus dubleeritud hindamistes;
ehitatud süsteem saabub 10 kuud hiljem kui ostetud.
CoD = 10 × 40 000 = £400 000

Tegelik võrdlus: £900 000 (ostmine) vs. £2 010 000 + £400 000 = £2 410 000 (ehitamine)
```

Ostmine võidab viie aasta jooksul ligikaudu £1,5 miljoniga, ja suurim üksik rida pärast ehitushinnangut ennast on viivituse kulu, mida puhas kapitalikulude võrdlus poleks kunagi esile toonud.

## Seos tarkvaraarendusega

Distsipliinid, mis kanduvad sellest analüüsist otse tarnepraktikasse: **eelteadmisel põhinev riskikorrektsioon** — Mott MacDonaldi tõste on tarkvara vaste mehaaniliselt rakendatud Green Booki optimismikallutatusele, nii et meeskonnad peaksid argumenteerima erandi poolt, mitte eeldama, et nende hinnang ongi erand; **võrdlusaluse ausus** — ehitamise alternatiiv on parim saadaolev ostuvariant, mitte „mitte midagi“, mis seob selle otse teemaga [alternatiivkulu avalikes kulutustes](../alternatiivkulu-avalikes-kulutustes/); ja **aus TCO võrdlus** — iga ehitusettepanekut tuleks võrrelda ostuvariandi täieliku [omamise kogukuluga](../omamise-kogukulu-valitsuse-it-s/), mitte selle hinnakirja hinnaga. Kui ehitamine tõesti võidab, tuleks täiendava ehitusaja [viivituse kulu](../viivituse-kulu-avalikes-programmides/) äriloogikas selgesõnaliselt hinnastada, mitte jätta välja ütlemata eeldusena, et aeg ei loe.

## Lõksud

- **Tarnija hinnakirja hinna võrdlemine riskiga korrigeerimata ehitushinnanguga**: see meelitab ehitamist kahekordselt, kord kulu ja kord ajakava pealt.
- **Nullhinnaga sisemine tööjõud**: riigiteenistuse inseneride aega peetakse „tasuta“ olevaks, sest see on juba ministeeriumi töötajate eelarves, mis peidab selle tegeliku alternatiivkulu võrreldes muu tööga, mida meeskond võiks teha.
- **Hinnastamata lukustumine mõlemas suunas**: tarnijast väljumise ja andmete ülekantavuse kulud on päris, kuid sama päris on eritellimusel arenduse „bussifaktor“ ja selle sõltuvus väikesest, raskesti asendatavast sisemisest meeskonnast kogu eluea jooksul.
- **Missiooni eristavust väidetakse torustiku kohta**: „see on meie jaoks põhiline“ väidetakse integratsiooni vahevara või dokumendihoidla kohta — kontrollige seda küsimusega, kas kodanik või menetleja märkaks kunagi, milline neist all töötab.

## Allikad

- Central Digital and Data Office, Technology Code of Practice. <https://www.gov.uk/guidance/the-technology-code-of-practice>
- GOV.UK Service Manual, deciding whether to build or buy technology. <https://www.gov.uk/service-manual>
- HM Treasury, Green Book supplementary guidance on optimism bias. <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government/the-green-book-2020>
