# Mitmemõõtmeline vaesusindeks (MPI)

MPI mõõdab vaesust kui kattuvaid puudusi, mida inimene kogeb korraga — tervises, hariduses ja elatustasemes —, mitte ainult kui sissetuleku langemist alla piiri. Selle töötasid välja Oxford Poverty and Human Development Initiative (OPHI) koos Sabina Alkire ja James Fosteriga, ning alates 2010. aastast on seda avaldatud koos UNDP-ga igas inimarengu aruandes [inimarengu indeksi](../inimarengu-indeks/) kõrval.

## Miks see on oluline

Sissetuleku vaesuspiirid jätavad kahe silma vahele inimesed, kellel on piisavalt rahalist sissetulekut, kuid puudub puhas vesi või koolitee või kes on üle elanud lapse surma — ja nad jätavad kahe silma vahele asjaolu, et puudused kuhjuvad: elektrita leibkonnal on ebaproportsionaalselt suur tõenäosus, et tal puuduvad ka kanalisatsioon ja et tal on alatoidetud laps. Alkire-Fosteri meetod, millele MPI on ehitatud, loendab iga inimese puudused kümnes näitajas, mis on rühmitatud kolme võrdse kaaluga mõõtmesse — tervis, haridus, elatustase —, ja liigitab kellegi „MPI järgi vaeseks“ ainult siis, kui tema kaalutud puuduseskoor ületab fikseeritud läve, tabades kattuvust, mida eraldi ühe näitaja statistikad tabada ei suuda. OPHI avaldab täieliku metoodika ja riikide andmed aadressil <https://ophi.org.uk/multidimensional-poverty-index/>; globaalne MPI, mida see koos UNDP-ga peab, hõlmab nüüd üle 110 riigi. Vaesusevastaste programmide jaoks ehitatud tarkvara jaoks — rahaülekanded, sotsiaalhoolekande triaaž, abi sihtimine — on MPI näitajate kogum sageli lähim asi standardiseeritud puuduseskeemile, mis on juba kümnetes riiklikes statistikaametites valideeritud.

## Arvutus

```
10 näitajat, 3 mõõdet, iga mõõtme kaal 1/3:

Tervis (1/3):          toitumine (1/6), laste suremus (1/6)
Haridus (1/3):         kooliaastate arv (1/6), koolis käimine (1/6)
Elatustase (1/3):      toidu valmistamise kütus, kanalisatsioon, joogivesi,
                       elekter, eluase, vara (igaüks 1/18)

puuduseskoor (c) = nende näitajate kaalude summa, milles inimesel on puudus

inimene on „MPI järgi vaene“, kui c ≥ 1/3 (vaesuspiir, k = 33 %)

H (vaeste osakaal) = MPI järgi vaeste arv / kogu elanikkond
A (intensiivsus)   = keskmine puuduseskoor ainult MPI järgi vaeste seas

MPI = H × A
```

Kuna MPI korrutab vaeste *osakaalu* sellega, *kui* vaesed nad on, võivad kahel sama vaeste osakaaluga piirkonnal olla väga erinevad MPI skoorid, kui ühes on puudused raskemad — sama „mõõtmete vahel ei asendata“ loogika, mis on HDI geomeetrilise keskmise taga.

## Läbitöötatud näide

**1000 inimese riiklik küsitlus**: 350 tuvastatakse mitmemõõtmeliselt vaestena (puuduseskoor ≥ 33 %). Ainult nende 350 vaese inimese seas on keskmine puuduseskoor 45 %.

```
H = 350 / 1000                = 0,350
A = 0,45
MPI = H × A = 0,350 × 0,45    = 0,1575
```

**Kahe võrdse vaeste osakaaluga ringkonna võrdlus**: ringkonnas A on H = 0,30 ja A = 0,40 (palju vaeseid, mõõduka puudusega); ringkonnas B on H = 0,30 ja A = 0,60 (sama arv vaeseid, kuid raskema puudusega — korraga puuduvad elekter *ja* kanalisatsioon *ja* koolis käimine).

```
MPI_A = 0,30 × 0,40 = 0,120
MPI_B = 0,30 × 0,60 = 0,180
```

Sama vaeste osakaal, ringkonnas B 50 % kõrgem MPI — ainult vaeste osakaalul põhinev sihtimissüsteem järjestaks kaks ringkonda ühtemoodi ja jätaks märkamata, et ringkond B vajab sügavamat sekkumist.

## Seos tarkvaraarendusega

- Sotsiaalprogrammide juhtumihaldus- ja abikõlblikkussüsteemid hoiavad sageli juba mitut kümnest näitajast (eluase, koolis käimine, tervisemarkerid) eraldi silodes; Alkire-Fosteri loendusmeetod on valmis skeem nende ühendamiseks üheks puuduseskooriks, selle asemel et ehitada eritellimusel hindamismudel nullist.
- Osakaalu ja intensiivsuse jaotus (H × A) on üldiselt kasulik muster iga töölaua jaoks, mis raporteerib „kui palju on mõjutatud“ koos „kui rängalt“ — mõlema kokkusurumine üheks numbriks, nagu teevad toored levimusstatistikad, peidab just selle juhtumi, mis vajab kõige rohkem ressurssi.
- MPI-laadsed näitajate töölauad sobivad loomulikult kokku [kulu abisaaja kohta](../kulu-abisaaja-kohta/) aruandlusega vaesusevastaste programmide puhul: kulu MPI vähenemise punkti kohta on kaitstav ühik väga erinevate sekkumiste võrdlemiseks (rahaülekanne vs. kanalisatsioonitaristu).

## Lõksud

- **Kümne näitaja käsitlemine universaalsetena** — OPHI globaalse MPI näitajad on kalibreeritud riikidevahelise võrreldavuse jaoks; riiklikud MPI-d (paljud riigid, sealhulgas mitu Lõuna-Aasias ja Aafrikas, avaldavad oma) kohandavad näitajaid ja kaale kohalikule kontekstile, ja need kaks ei ole otse võrreldavad.
- **Ainult H raporteerimine** — vaeste osakaal eirab intensiivsust täielikult; raporteerige või arvutage alati selle kõrval A või MPI ise.
- **Eeldus, et MPI järgi vaesed ja sissetuleku järgi vaesed on sama rühm** — OPHI enda riigiülevaated näitavad tavaliselt kahe rühma vahel ainult osalist kattuvust; ainult sissetuleku järgi vaeseid sihtiv programm jätab süstemaatiliselt märkimisväärse osa mitmemõõtmeliselt vaestest kõrvale.

## Allikad

- Oxford Poverty and Human Development Initiative. "Multidimensional Poverty Index."
  <https://ophi.org.uk/multidimensional-poverty-index/>
- Alkire S, Foster J. "Counting and Multidimensional Poverty Measurement." Journal of Public Economics, 2011.
- UNDP & OPHI. "Global Multidimensional Poverty Index" (aastaaruanne).
