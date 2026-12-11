# Heaolu väärtustamine (WELLBY)

Heaolu väärtustamine hinnastab poliitika mõju otse eluga rahulolu mõistes, kasutades ühikuna WELLBY-d (heaoluga korrigeeritud eluaasta) — üks WELLBY võrdub ühepunktise muutusega 0–10 eluga rahulolu skaalal, mis püsib ühe aasta. See on HM Treasury ametlikult heaks kiidetud alternatiiv iga kasu rahaks arvestamisele maksevalmiduse kaudu.

## Miks see on oluline

HM Treasury „Wellbeing guidance for appraisal: supplementary Green Book guidance“ (2021, <https://www.gov.uk/government/publications/green-book-supplementary-guidance-wellbeing>) tõi subjektiivse heaolu andmed ametlikult keskvalitsuse hindamisse, andes analüütikutele tee väärtustada tulemusi — sotsiaalne side, vaimne tervis, turvalisus, kodanikuosalus —, mida [väljendatud eelistuse](../väljendatud-eelistuse-hindamine/) ja [ilmnenud eelistuse](../ilmnenud-eelistuse-hindamine/) meetoditel on raske veenvalt hinnastada, sest inimesed ennustavad sageli halvasti, kui palju mingi hüve nende eluga rahulolu tegelikult mõjutab. Koos What Works Centre for Wellbeing'iga välja töötatud juhend seab WELLBY kohta soovitusliku rahalise väärtuse — £13 000 (2021. aasta hindades, perioodiliselt üle vaadatud) —, mis on tuletatud suurtes heaoluküsitlustes (peamiselt ONS-i Annual Population Survey, mis on alates 2011. aastast esitanud nelja ONS4 heaoluküsimust) täheldatud seosest sissetuleku ja eluga rahulolu vahel, andes analüütikutele teisenduskursi tagasi naeltesse, kui on vaja rahalist võrdlust teiste Green Booki hindamistega.

Meetod on oluline, sest see pöörab tavapärase väärtustamisloogika ümber: selle asemel et küsida, mida inimesed tulemuse eest maksaksid (väljendatud eelistus), või tuletada väärtus seotud turutehingust (ilmnenud eelistus), mõõdab see tulemuse mõju raporteeritud eluga rahulolule otse, vältides lõhet selle vahel, mida inimesed ütlevad, et tahavad, ja selle vahel, mis neid tegelikult paremaks teeb. See on ühtlasi selle keskne piirang — enda raporteeritud eluga rahulolu mõjutavad kohanemis- ja raamistusefektid, mida hoolikas praktik peab kontrollima.

## Arvutus

```
WELLBY = 1 eluga rahulolu punkt (0–10 skaala), mis püsib 1 inimesel 1 aasta

Poliitikast tulenevad WELLBY-d kokku =
  Σ (eluga rahulolu skoori muutus) × (mõjutatud inimeste arv)
    × (kestus aastates, diskonteeritud sotsiaalse diskontomääraga)

Rahaks arvestatud väärtus = WELLBY-d kokku × väärtus WELLBY kohta
  (HM Treasury soovitatud väärtus: £13 000 WELLBY kohta, 2021. aasta hindades,
   perioodiliselt üle vaadatud — kontrollige enne kasutamist kehtivaid juhiseid)
```

See erineb tervishoiuökonoomika [heaoluga korrigeeritud eluaastast](../heaoluga-korrigeeritud-eluaastad/), mis on tavaliselt ankurdatud tervisega seotud elukvaliteedi skaaladele (EQ-5D jms), mitte üldisele eluga rahulolule; need kaks on seotud, kuid mitte omavahel asendatavad, ja Green Booki hindamised peaksid selgelt ütlema, milline skaala ja küsitlemismeetod on raporteeritud WELLBY arvu aluseks.

## Läbitöötatud näide

**Kohalik omavalitsus**: nõukogu korraldab isoleeritud eakatele elanikele kogukonna sõbrateenust, mis teenindab 400 inimest. ONS4 eluga rahulolu küsimust kasutav enne-pärast heaoluküsitlus näitab, et osalejate keskmine skoor tõuseb 5,8-lt 6,5-le — 0,7-punktine kasv —, mis püsib programmi 2-aastase rahastatud kestuse jooksul.

```
Loodud WELLBY-d = 400 inimest × 0,7 punkti × 2 aastat = 560 WELLBY-d
Rahaks arvestatud väärtus = 560 × £13 000 = £7,28 mln
Programmi kulu = £450 000 2 aasta jooksul

Kasu-kulu suhe ≈ £7,28 mln / £0,45 mln ≈ 16 : 1
```

Nii kõrge suhtarv peaks ajendama kontrolli, mitte tähistamist — Green Booki heaolujuhend hoiatab selgesõnaliselt väikese valimi enda raporteeritud kasvude nimiväärtuses võtmise eest ilma valikuefektide kontrollimiseta (kas skeemiga liitusid ainult kõige seltskondlikumad, kõige tõenäolisemalt paranevad elanikud?) ja ilma võrdlusrühmata; hästi kavandatud hindamine lahutaks mitteosalejatel täheldatud kontrafaktuaalse muutuse, vt [kontrafaktuaalne analüüs](../kontrafaktuaalne-analüüs/).

**Riigivalitsus**: kahe tööhõiveprogrammi võrdlemine WELLBY-de, mitte ainult sissetulekute abil tabab seda, et töötusel on heaolukulu, mis ulatub kaugemale kaotatud sissetulekust — Ühendkuningriigi heaolu-uuringud leiavad järjekindlalt, et töötus vähendab eluga rahulolu rohkem, kui ainuüksi sissetuleku kaotus ennustaks, struktuuri, eesmärgi ja sotsiaalse kontakti kaotamise mitterahaliste mõjude tõttu. Ainult sissetuleku kasvu järgi hinnatud programm alahindaks oma väärtust võrreldes programmiga, mida hinnatakse lisaks ka WELLBY-de järgi.

## Seos tarkvaraarendusega

Heaolu väärtustamine jõuab inseneride meeskondadeni otse harva, kuid see kujundab, mida sotsiaalsektori ja avalike teenuste toodete puhul „eduks“ defineeritakse — digitaalne sõbrateenuse platvorm, vaimse tervise triaažitööriist või isoleeritud elanike kogukonnaplatvorm peaks ootama, et selle mõju mõõdetakse lõpuks just nii, mis tähendab, et tooteanalüütika peab tabama, *kelleni* jõutakse ja *kui kauaks*, mitte ainult kasutuskordi. Ehitage heaoluküsitluse instrumenteerimine (ONS4 või valideeritud samaväärsed) teenuse hindamisse algusest peale, selle asemel et lisada see tagantjärele; heaolu lähtetaseme tagantjärele lisamine pärast teenuse käivitamist kaotab enne-pärast-võrdluse täielikult. Vt [tulemused versus väljundid](../tulemused-versus-väljundid/) ja [mõjuhindamise meetodid](../mõjuhindamise-meetodid/).

## Lõksud

- **Kontrafaktuaali või võrdlusrühma puudumine.** Enne-pärast heaolu kasv ilma kontrollita selle suhtes, mis oleks niikuinii juhtunud, liialdab programmi mõjuga; vt [kontrafaktuaalne analüüs](../kontrafaktuaalne-analüüs/) ja [täiendavus ja surnud kaal](../täiendavus-ja-surnud-kaal/).
- **Väikesed, ise valitud valimid.** Programmiga ise liitunud osalejate heaoluküsitlused on altid valikukallutatusele — inimesed, kes liitusid ja jäid, olid usutavalt juba niigi tõusvas trendis.
- **£ WELLBY kohta teisenduse käsitlemine täpsena.** Rahaks arvestatud väärtus on sissetuleku ja heaolu regressioonidest tuletatud poliitiline kokkulepe, mitte turuhind; kasutage seda Green Booki hindamiste vahelise võrreldavuse jaoks, mitte väitena selle kohta, mida heaolu „väärt on“.
- **WELLBY-de segiajamine tervisega seotud QALY-dega.** Need kaks mõõdavad erinevaid konstrukte erinevatel skaaladel; vt [heaoluga korrigeeritud eluaastad](../heaoluga-korrigeeritud-eluaastad/) tervishoiuökonoomika variandi kohta ja ärge keskmistage neid kahte kokku.

## Allikad

- HM Treasury. "Wellbeing guidance for appraisal: supplementary Green Book guidance." 2021.
  <https://www.gov.uk/government/publications/green-book-supplementary-guidance-wellbeing>
- What Works Centre for Wellbeing. <https://whatworkswellbeing.org/>
- Office for National Statistics. "Personal well-being in the UK" (ONS4 measures).
  <https://www.ons.gov.uk/peoplepopulationandcommunity/wellbeing>
- Fujiwara D, et al. "Wellbeing Valuation: A Nascent Field?" LSE / Simetrica research summaries.
