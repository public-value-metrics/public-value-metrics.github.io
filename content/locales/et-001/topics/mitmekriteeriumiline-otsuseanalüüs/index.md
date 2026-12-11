# Mitmekriteeriumiline otsuseanalüüs (MCDA)

MCDA hindab ja kaalub variante korraga mitme eraldi, kaalutud kriteeriumi alusel, andes järjestatud võrdluse, ilma et iga kriteerium tuleks suruda ühele rahalisele või loomuliku ühiku skaalale. See on hindamismeetod otsuste jaoks, kus olulisi tulemusi ei saa tõesti üheks numbriks taandada.

## Miks see on oluline

Green Book lubab MCDA-d selgesõnaliselt (seda käsitlevad otse nii selle 2. kasti juhtumiuuringute lisa kui ka lisa A) hindamistes, kus kasud on „tõeliselt võrreldamatud“ — kus kõige teisendamine rahaks [sotsiaalse kulu-tulu analüüsi](../sotsiaalne-kulu-tulu-analüüs/) kaudu või üheks tulemuseks [kulutõhususe analüüsi](../kulutõhususe-analüüs-valitsuses/) kaudu esitaks otsuse pigem valesti, kui teeks selle selgemaks (<https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>). Näiteks uue vangla asukoha valik kaalub kapitalikulu kogukonnamõju, transpordiühenduste, keskkonnamõju ja töötajate värvatavuse vastu — kriteeriumid, millel puudub ühine ühik ja kus ühise ühiku (tavaliselt raha) pealesurumine smuugeldaks sisse väärtusotsuse näiteks keskkonnamõju ja kulu suhtelise tähtsuse kohta, riietatuna objektiivseks aritmeetikaks.

MCDA ausus on ühtlasi selle peamine nõrkus: kuna kaalud määrab see, kes hindamist läbi viib (või komisjon), on meetod ainult nii legitiimne kui kaalumisprotsess. Green Booki juhised ütlevad selgesõnaliselt, et kriteeriumid ja kaalud tuleb kokku leppida ja avaldada *enne* variantide hindamist, just selleks, et vältida hindaja tagurpidi töötamist eelistatud variandist kaaludeni, mis seda õigustavad.

## Arvutus

```
Iga variandi i ja kriteeriumi j jaoks:
  Skoor_ij   = variandi tulemuslikkus selle kriteeriumi järgi (sageli 0–100
               või 1–10, tõenditest, ekspertarvamusest või huvirühmade hindamisest)
  Kaal_j     = kriteeriumi j suhteline tähtsus, kaalude summa on 1 (või 100)

Variandi i kaalutud skoor = Σ_j (skoor_ij × kaal_j)

Kord:
1. Leppige kriteeriumide kogum ja kaalud kokku ENNE ühegi variandi hindamist
   (levinud väljaselgitamise meetodid on kõikumiskaalumine (swing weighting)
   või paarikaupa võrdlus, nt AHP).
2. Hinnake iga varianti iga kriteeriumi järgi ühisel skaalal, võimaluse
   korral tõendite põhjal.
3. Arvutage kaalutud summad; järjestage variandid.
4. Testige kaalude tundlikkust: kas järjestus peab vastu usutavale
   lahkarvamusele selle kohta, kui palju iga kriteerium peaks loeme?
```

MCDA ei anna kaitstavat absoluutväärtust, nagu annab sotsiaalse kulu-tulu analüüsi nüüdispuhasväärtus — see annab ainult kokkulepitud kaaludest sõltuva järjestuse. See on eelis, kui otsus puudutab tõesti võrreldamatute hüvede vahel valimist, ja puudus, kui seda kasutatakse rahalise väärtustamise raskema töö vältimiseks seal, kus rahaline väärtustamine oli tegelikult võimalik.

## Läbitöötatud näide

**Kohalik omavalitsus**: uue olmejäätmete ringlussevõtukeskuse asukohta valiv nõukogu hindab kolme kohta nelja kriteeriumi järgi, mille kaalud määras osakondadeülene komisjon enne ühtegi kohakülastust:

```
Kriteeriumid (kaal):       Kapitalikulu (30 %)  Transpordiühendus (25 %)
                           Kogukonnamõju (25 %)  Keskkonnamõju (20 %)

Kohtade skoorid (0–100, suurem = parem):
Koht A: kulu 80, ühendus 60, kogukond 40, keskkond 70
Koht B: kulu 60, ühendus 90, kogukond 70, keskkond 50
Koht C: kulu 90, ühendus 50, kogukond 80, keskkond 60

Kaalutud summad:
Koht A = 80(0,30) + 60(0,25) + 40(0,25) + 70(0,20) = 24 + 15 + 10 + 14 = 63
Koht B = 60(0,30) + 90(0,25) + 70(0,25) + 50(0,20) = 18 + 22,5 + 17,5 + 10 = 68
Koht C = 90(0,30) + 50(0,25) + 80(0,25) + 60(0,20) = 27 + 12,5 + 20 + 12 = 71,5
```

Koht C on järjestuses kõrgeim. Tundlikkusarvutus, mis nihutab kogukonnamõju kaalu 25 %-lt 35 %-le (võttes 10 punkti kapitalikulult), muudab koha C summaks 71,5 − 3 + 8 = 76,5 ja koha B summaks 68 − 6 + 7 = 69 — koht C on endiselt eespool, nii et järjestus peab vastu sellele usutavale lahkarvamusele kaalumises, ja just sellise kontrolli raporteerimist Green Book ootab.

**Heategevusorganisatsioon**: toetusi jagav sihtasutus, mis valib võlanõustamisteenuse, toidupankade võrgustiku ja finantskirjaoskuse programmi rahastamise vahel, kasutab SROI asemel MCDA-d (vt [sotsiaalne tulu investeeringult](../sotsiaalne-tulu-investeeringult/)) just seepärast, et usaldusisikud on heas usus eri meelt selles, kas kriisiabi või ennetus peaks rohkem kaaluma — MCDA laseb neil kokku leppida lahkarvamuse *kujus* (kaalude vahemik), selle asemel et teeselda, et üks SROI suhtarv selle lahendab.

## Seos tarkvaraarendusega

MCDA on loomulik tööriist tarnija ja arhitektuuri valikuks, kui kriteeriumid on tõeliselt vastuolus — pilves ja kohapeal majutatud juhtumihaldussüsteemi vahel valimine kaalub kulu, andmesuveräänsuse riski, ligipääsetavust ja tarnekiirust viisil, mida ei saa taandada üheks numbriks. Inseneride juhid peaksid nõudma, et kaalumine toimuks enne variantide hindamist, täpselt nagu Green Book nõuab, sest pärast lühinimekirja nägemist tehtud kaalumisharjutus triivib usaldusväärselt selle variandi poole, mida ruum juba eelistas. Vt [ehitada või osta valitsuses](../ehitada-või-osta-valitsuses/) levinud MCDA rakenduse kohta ja [avaliku väärtuse tulemuskaart](../avaliku-väärtuse-tulemuskaart/) seotud struktureeritud hindamistööriista kohta, mida kasutatakse pärast otsust, mitte enne seda.

## Lõksud

- **Kaalude määramine pärast variantide nägemist.** See on MCDA-ga manipuleerimise kõige levinum viis, olgu tahtlikult või mitte; avaldage kaalud enne hindamist ja salvestage, kes need määras.
- **Kaalutud summa käsitlemine kõva numbrina.** Skoor 71,5 versus 68 ei ole statistiliselt tähenduslik vahe, kui tundlikkusanalüüs ei kinnita järjestuse stabiilsust; raporteerige vahemikke, mitte näilist täpsust.
- **MCDA kasutamine rahalise väärtustamise vältimiseks, mis oli tegelikult teostatav.** Kui enamikku kriteeriume saaks usaldusväärselt hinnastada, heidab vaikimisi MCDA valimine [sotsiaalse kulu-tulu analüüsi](../sotsiaalne-kulu-tulu-analüüs/) asemel kõrvale teabe, mida hindamine oleks saanud kasutada.
- **Ühe domineeriva huvirühma lubamine määrata kõik kaalud üksi.** Green Booki hea tava ootab, et kaalud selgitataks välja esindusliku komisjoni, mitte toetava direktori käest, et hindamine ei tuletaks lihtsalt uuesti seda, mida see inimene juba tahtis.

## Allikad

- HM Treasury. "The Green Book: appraisal and evaluation in central government." 2022, Annex A (multi-criteria decision analysis) and Box 2 case studies.
  <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- Department for Communities and Local Government. "Multi-criteria analysis: a manual." 2009.
  <https://www.gov.uk/government/publications/multi-criteria-analysis-a-manual>
- Belton V, Stewart TJ. "Multiple Criteria Decision Analysis: An Integrated Approach." Kluwer, 2002.
