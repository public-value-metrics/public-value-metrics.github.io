# Digitaalne kaasatus

Digitaalne kaasatus on distsipliin, mis tagab, et „vaikimisi digitaalne“ ei muutu „ainult digitaalseks“ — et odavaima kanali ümber kujundatud avalikud teenused toimivad ka kodanikele, kes ei saa või ei taha neid ilma abita kasutada. GDS võttis konkreetse tarnemehhanismi, „abistatud digi“ (assisted digital), kasutusele kohustusliku nõudena igale valitsuse digiteenusele, mitte valikulise lisana.

## Miks see on oluline

2012. aasta valitsuse digistrateegia seadis ambitsiooni selgelt: digiteenused tuleb ehitada vaikimisi digitaalseks, kuid strateegia ise tunnistas, et umbes 10 % Ühendkuningriigi täiskasvanutest ei suuda neid ilma abita kasutada, ja kohustas ministeeriume pakkuma abistatud digi tuge — inimese vahendatud teed telefoni teel, kohapeal või vahendaja kaudu — teenuse osana, mitte hiljem külge poldatud eraldi varuvariandina. See kohustus on nüüd [digitaalse teenusestandardi](../digitaalne-teenusestandard/) 5. punkt, „tagage, et kõik saavad teenust kasutada“. Jätkuva tõrjutuse ulatust jälgib Lloyds Banking Groupi iga-aastane UK Consumer Digital Index: 2024. aasta väljaanne leidis, et Ühendkuningriigis on endiselt võrguühenduseta umbes 1,6 miljonit inimest ning et see rühm kaldub tugevalt 70–79-aastaste, alla £35 000 teenivate ning pensionäride või töötute poole — just nende poole, kes kõige tõenäolisemalt sõltuvad ümberkujundatavatest avalikest teenustest. Sama aruanne leidis, et ainult 48 % Ühendkuningriigi tööjõust suudab täita kõik 20 ülesannet raamistikust Essential Digital Skills, mis tähendab, et tõrjutus ei ole kahendne ühenduvus, vaid oskuste, enesekindluse ja usalduse spekter, millest lihtne „lairibaühendus on olemas“ mõõdik täielikult mööda vaatab.

## Arvutus

Digitaalne kaasatus on pigem raamistik ja võrdsuse kontroll kui üks valem, kuid see seostub kvantitatiivse väärtushindamisega [jaotusliku kaalumise](../jaotuslik-kaalumine/) kaudu:

```
Naiivne kanalivahetuse väärtus:
  väärtus = ümber viidud maht × (vana_kulu − digitaalne_kulu)     [vt channel-shift-savings]

Kaasatusega korrigeeritud väärtus:
  väärtus = (ümber viidud maht × kaalumata sääst)
          − (tõrjutud kasutajad × abistatud digi pakkumise kulu)
          − (jaotusliku kaalu korrektsioon kahju eest tõrjutud
             rühmadele, kes kaotavad ligipääsu või saavad halvemat teenust)

Abistatud digi ei ole nurjumise jääkkulu — see on kavandatud
kanal oma [kulu tehingu kohta](../kulu-tehingu-kohta/) näitajaga,
tavaliselt tehingu kohta palju kallim kui digitaalne iseteenindus,
kuid enamasti siiski odavam kui pärandkanal, mida see osaliselt asendab.
```

## Läbitöötatud näide

**Universal Crediti laadne riiklik toetusteenus**: 2,5 miljonit taotlust aastas; valitsuse digistrateegia planeerimiseelduse järgi vajab hinnanguliselt 10 % taotlejatest abistatud digi tuge.

```
Tõrjutud / abistatud digi rühm = 2 500 000 × 10 % = 250 000 taotlust aastas

Abistatud digi kanali kulu (telefoni- ja kohapealne tugi,
komplekteeritud haavatavuse ja keerukusega toimetulekuks) ≈ £9,50 taotluse kohta
  = 250 000 × £9,50 = £2 375 000 aastas

Digitaalse iseteeninduse kulu ülejäänud 90 % jaoks ≈ £0,40 taotluse kohta
  = 2 250 000 × £0,40 = £900 000 aastas

Segatud kulu tehingu kohta = (2 375 000 + 900 000) / 2 500 000
  = £1,31 taotluse kohta

Disain, mis jätab abistatud digi vahele, et saavutada madalam
pealkirja kulu tehingu kohta (nt £0,40 segatud, eirates 250 000
tõrjutud taotlejat), ei kõrvalda neid £2,375 miljoni kulusid — see
muudab need taotlemata jäänud hüvitisteks, vaieteks ja hilisemaks
kriisiteenuste nõudluseks, mis langeb hoopis teisele eelarvele.
```

## Seos tarkvaraarendusega

Abistatud digi on kavandatud kanal, mis tähendab, et sellel on liidesed, teenustaseme kokkulepped ja mõõtevahendid nagu igal teisel: telefonipõhine menetlejatööriist, vahendajaportaal Citizens Advice'i või kohaliku omavalitsuse jaoks või kohapealse kioski töövoog. Selle käsitlemine järelmõttena — telefoninumber väikeses kirjas, mitte kanal, mida kaalutakse alates avastusetapist — on kõige levinum viis, kuidas teenused hindamisel [digitaalse teenusestandardi](../digitaalne-teenusestandard/) 5. punktis läbi kukuvad. Digitaalne kaasatus on võrdsuse lääts kõigi teiste selle rühma teemade jaoks: see piirab, kui agressiivselt saab [kanalivahetuse säästud](../kanalivahetuse-säästud/) realiseerida, see on rida, mis tuleb ausalt arvestada [kulus tehingu kohta](../kulu-tehingu-kohta/), ja see on [jaotusliku kaalumise](../jaotuslik-kaalumine/) otsene rakendus digiteenuste kontekstis — sääst, mis langeb ebaproportsionaalselt inimestele, kes on juba digitaalselt ja majanduslikult tõrjutud, tuleks kaaluda madalamaks, mitte käsitleda samaväärsena säästuga, mis jaguneb ühtlaselt kogu elanikkonna peale.

## Lõksud

- **„Vaikimisi digitaalne“ loetakse „ainult digitaalseks“**: telefoniliini või leti sulgemine, kui digitaalne kasutus ületab läve, ilma kontrollimata, kas ülejäänud rühmal on tõeliselt kasutatav alternatiiv.
- **Kaasatuse mõõtmine kahendse ühenduvusega**: „lairibaühendus on olemas“ või „omab nutitelefoni“ on halb asendusnäitaja konkreetse tehingu lõpetamise võimele — Essential Digital Skillsi lünk (Lloydsi 2024. aasta andmetel täidab kõik 20 ülesannet ainult 48 % Ühendkuningriigi tööjõust) näitab, et oskused ja enesekindlus on sama olulised kui ligipääs.
- **Abistatud digi kalkuleerimine ümardusveana**: selle eelarvestamine väikese reservireana, mitte korraliku kanalina, millel on oma [kulu tehingu kohta](../kulu-tehingu-kohta/), ja seejärel üllatus, kui see on käivitamisel alarahastatud ja alakomplekteeritud.
- **Ainult edukate digitaalsete lõpetajate küsitlemine**: täielikult teenuse sees tehtav rahulolu- ja kasutatavusuuring jätab välja inimesed, kes nii kaugele ei jõudnudki — just selle rühma, keda digitaalse kaasatuse töö peab kaitsma.

## Allikad

- Cabinet Office, Government Digital Strategy (2012). <https://www.gov.uk/government/publications/government-digital-strategy>
- GOV.UK Service Manual, service standard, point 5: make sure everyone can use the service. <https://www.gov.uk/service-manual/service-standard/point-5-make-sure-everyone-can-use-the-service>
- Lloyds Banking Group, Consumer Digital Index. <https://www.lloydsbank.com/banking-with-us/whats-happening/consumer-digital-index.html>
- Ofcom, digital exclusion review. <https://www.ofcom.org.uk/>
