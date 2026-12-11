# Teenusestandardid ja tehingumõõdikud

GOV.UK teenusestandard (Service Standard) on Ühendkuningriigi valitsuse 14-punktiline kontrollnimekiri avaliku digiteenuse ehitamiseks ja käitamiseks, ja sellega käib kaasas väike kohustuslik kvantitatiivsete tehingumõõdikute kogum — kulu tehingu kohta, lõpetamismäär, digitaalne kasutuselevõtt ja kasutajate rahulolu —, mida meeskonnad peavad iga töös oleva keskvalitsuse teenuse kohta avaldama. Koos on standard ja mõõdikud selle repositooriumi laiemate avaliku väärtuse ja KPI raamistike operatiivne, igapäevane spetsialiseerumine, mis on suunatud otse tarkvara tarnemeeskondadele.

## Miks see on oluline

GOV.UK teenusejuhendis hoitav teenusestandard nõuab, et iga valitsuse digiteenuse ajahetke hindamine (alfa, beeta, töös) näitaks — muu hulgas oma 14 punkti seas —, et meeskond mõistab kasutajate vajadusi, töötab multidistsiplinaarses meeskonnas, itereerib ja parendab sageli ning *hindab tööriistu, süsteeme ja töötavasid*. Ajalooliselt oli selle kõrval avalik Performance Platform, kus iga töös olev teenus avaldas oma tehinguandmed avalikult; see platvorm on vahepeal suletud, kuid aluseks olev kohustus neid nelja põhimõõdikut mõõta ja avaldada püsib teenusejuhendi „edu mõõtmise“ juhiste kaudu. Põhjus, miks see erineb tavalisest tarkvara KPI töölauast, on see, et need mõõdikud kavandati selgesõnaliselt ühe seotud majandusmudelina, mitte nelja sõltumatu skoorina: kogu digitaalse valitsuse säästuargument — Government Digital Service'i Digital Efficiency Report leidis, et võrreldavate kohaliku omavalitsuse teenuste puhul on digitehingud ligikaudu 20 korda odavamad kui telefoni teel ja umbes 50 korda odavamad kui silmast silma — realiseerub ainult siis, kui lõpetamismäär püsib kõrge ja digitaalne kasutuselevõtt tõesti kasvab, selle asemel et lisada lihtsalt odav kanal muutumatu kalli kanali kõrvale.

## Arvutus

```
Kulu tehingu kohta     = teenuse käitamise kogukulu / lõpetatud tehingute arv
Lõpetamismäär          = lõpetatud tehingud / alustatud tehingud × 100
Digitaalne kasutuselevõtt = digikanali tehingud / kõigi kanalite tehingud × 100
Kasutajate rahulolu    = % rahul + väga rahul, teenusesisene 5-palline küsitlus

Kanalinihke sääst = tehingute maht × kasutuselevõtu nihe × (kulu tehingu kohta
                    vanas kanalis − kulu tehingu kohta digitaalselt)

Ebaõnnestumisnõudluse kulu = (1 − lõpetamismäär) × digitaalselt proovitud tehingud ×
                             varukanali kulu, mida need kasutajad seejärel kasutavad
```

## Läbitöötatud näide

**Illustratiivne keskvalitsuse loa uuendamise teenus**, 2 miljonit tehingut aastas, praegu 65 % telefoni teel (£3,00 tehingu kohta) ja 35 % digitaalselt (£0,30 tehingu kohta), lõpetamismäär 80 %. 14-punktilise teenusestandardi järgi tehtud ümberkujundus tõstab digitaalse kasutuselevõtu 60 %-le ja lõpetamismäära 92 %-le:

```
Kasutuselevõtu nihke sääst = 2 000 000 × 0,25 × (3,00 − 0,30) = £1 350 000 aastas

Ebaõnnestumisnõudluse kulu enne:
  2 000 000 × 0,35 × (1 − 0,80) × £3,00 = £420 000 aastas (loobujad lähevad tagasi telefoni)

Ebaõnnestumisnõudluse kulu pärast:
  2 000 000 × 0,60 × (1 − 0,92) × £3,00 = £288 000 aastas

Ebaõnnestumisnõudluse netosääst = £420 000 − £288 000 = £132 000 aastas

Aastane kogusääst ≈ £1 350 000 + £132 000 = £1 482 000 aastas
```

Aritmeetika näitab selgelt, miks lõpetamismäär ei ole teisejärguline mõõdik: ilma paranemiseta 80 %-lt 92 %-le nõuaks ebaõnnestumisnõudlus osa kasutuselevõtu nihke säästust tagasi, suunates pettunud digikasutajad otse tagasi kallisse telefonikanalisse.

## Seos tarkvaraarendusega

Need neli mõõdikut on töötav näide kulu-tagajärje töölauast: üks kulumõõdik hoitakse lahus kolmest tulemus-/kvaliteedimõõdikust ja neid ei suruta teadlikult kunagi kokku üheks skooriks — sama distsipliin, mida kaitstakse teemas [avaliku sektori KPI-d](../avaliku-sektori-kpi-d/). Inseneride jaoks jaguneb see konkreetseks, omatavaks tööks: lõpetamismäär on lehtri instrumenteerimise probleem ja iga loobumiskoht teekonnal on põhimõtteliselt leitav ja parandatav; kulu tehingu kohta nõuab tõelist ühikukulu arvestust, sealhulgas töötajate abiga ja paberkanali kulusid, mitte ainult pilvemajutuse kulusid (vt [kulu tehingu kohta](../kulu-tehingu-kohta/) ja [omamise kogukulu valitsuse IT-s](../omamise-kogukulu-valitsuse-it-s/)); ja digitaalne kasutuselevõtt on tõhususe kostüümi riietatud võrdsusmõõdik — kodanikud, kes ei saa või ei taha kanalit vahetada, on ebaproportsionaalselt sageli vanemad, puudega või digitaalselt tõrjutud, nii et agressiivne kanalite sulgemine muudab „säästu“ ligipääsukahjuks (vt [digitaalne kaasatus](../digitaalne-kaasatus/) ja [kanalinihke säästud](../kanalivahetuse-säästud/)). 14-punktiline standard ise on nende numbrite taga olev protsessispetsifikatsioon — vt [digitaalne teenusestandard](../digitaalne-teenusestandard/) standardi täieliku kirjelduse kohta ja [kodanike rahulolu mõõdikud](../kodanike-rahulolu-mõõdikud/) selle kohta, kuidas siinne rahulolunäitaja seostub laiema usalduse mõõtmisega.

## Lõksud

- **Alternatiivse kanali sulgemisega saavutatud kasutuselevõtt**: telefoniliini sulgemine tõstab digitaalse kasutuselevõtu protsenti aritmeetiliselt, kallates samal ajal ebaõnnestumisnõudluse ükskõik millisele allesjäänud kanalile (sageli kallimale abistatud digi või silmast silma teele); mõõtke alati kogu süsteemi kulu, mitte ainult suhtarvu.
- **Lõpetamismäära mõõtmine lehtri teisest sammust**: „alustatud“ loenduse alustamine pärast esimest tõelist loobumiskohta meelitab lõpetamismäära ja peidab suurima parandatava kao.
- **Kulu tehingu kohta ilma abistatud digi toeta**: ainult digitaalne ühikukulu, mis eirab töötajate aega, mis kulub kasutajate aitamisele, kes ise hakkama ei saa, alahindab kanali tegelikku kulu.
- **Mõõdikute avaldamine ilma teenuste vahel jagatud definitsioonita**: „tehing“ ja „lõpetatud“ tähendavad eri teenusemeeskondades erinevaid asju, kui definitsioonid ei ole standardiseeritud ja versioonitud, mis muudab teenustevahelise võrdluse ebausaldusväärseks.

## Allikad

- GOV.UK Service Manual, "The Service Standard." <https://www.gov.uk/service-manual/service-standard>
- GOV.UK Service Manual, "Measuring Success — Data You Must Publish."
  <https://www.gov.uk/service-manual/measuring-success/data-you-must-publish>
- GOV.UK, "Digital Efficiency Report."
  <https://www.gov.uk/government/publications/digital-efficiency-report/digital-efficiency-report>
