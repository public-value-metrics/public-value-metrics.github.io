# Omamise kogukulu (TCO) valitsuse IT-s

Omamise kogukulu on süsteemi kogu elutsükli kulu — soetamine pluss iga selle käitamise aasta —, mis on diskonteeritud ühisele kuupäevale. Valitsuse IT-s on kõige usaldusväärsem prognoosiviga tarnijate või variantide võrdlemine ainult soetushinna põhjal, kui käitamine ja hooldus moodustavad tavaliselt poolest neljaviiendikuni kogu eluea arvest.

## Miks see on oluline

HM Treasury Green Book nõuab, et iga viie juhtumi mudeli äriloogika finantsjuhtum hõlmaks kogu eluea kulusid, mitte ainult kapitalikulutusi — ometi on National Audit Office korduvalt leidnud, et ministeeriumid kinnitavad IT-investeeringuid puuduliku või optimistliku käituskulu prognoosi alusel, avastades tegeliku käituskulu alles siis, kui süsteem on töös ja kapitalieelarve rida suletud. Government Digital Service'i ja Central Digital and Data Office'i tehnoloogia tegevusjuhend (Technology Code of Practice, <https://www.gov.uk/guidance/the-technology-code-of-practice>) suunab ministeeriume pilve- ja standardmajutuse poole osaliselt seepärast, et see muudab jooksva kulu nähtavaks ja võrreldavaks, selle asemel et matta see ühe kapitalihanke arvu sisse, mis kinnitamise ajal paistab ahvatlevalt madal ja kolm aastat hiljem kallilt vale.

## Arvutus

```
TCO = soetuskulu + Σ(t=1..N) aastane käituskulu_t / (1+r)^t
      − jääkväärtus (diskonteeritud)

r = HM Treasury Green Booki standardne sotsiaalne diskontomäär, 3,5 % aastas
    (langev määrade ajakava üle 30-aastaste horisontide puhul)

Käituskulu komponendid: majutus/litsentsid, tugi ja hooldus,
turvapaikamine ja nõuetele vastavus, töötajate aeg, kavandatud
uuendamine/migratsioon
```

Vt [sotsiaalne diskontomäär](../sotsiaalne-diskontomäär/) selle kohta, miks diskonteerimistegur on tüüpilise 5–10-aastase süsteemi eluea jooksul oluline, ja [ehitada või osta valitsuses](../ehitada-või-osta-valitsuses/) selle kohta, kuidas TCO toidab ehitamise/ostmise otsust.

## Läbitöötatud näide

Ministeerium võrdleb kahte juhtumihaldussüsteemi 5-aastase horisondi jooksul Green Booki 3,5 % diskontomääraga.

```
Süsteem A: kapitalikulu £3 500 000, käituskulu £250 000 aastas
Süsteem B: kapitalikulu £1 800 000 (paistab odavam), käituskulu £650 000 aastas
           (raskem tarnija toe ja integratsiooni koormus)

Naiivne võrdlus ainult kapitalikulu järgi: B võidab, £1,8 mln < £3,5 mln.

Diskonteerimistegurite summa, 5 aastat 3,5 % juures: 0,966+0,934+0,902+0,871+0,842 ≈ 4,515

TCO_A = 3 500 000 + 250 000 × 4,515 = 3 500 000 + 1 128 750 = £4 628 750
TCO_B = 1 800 000 + 650 000 × 4,515 = 1 800 000 + 2 934 750 = £4 734 750
```

TCO pöörab naiivse otsuse ümber: süsteem B on viie aasta jooksul veidi kallim, kui käituskulu diskonteeritakse ja summeeritakse, sest selle käituskulu osa eluea kulust on 62 % (2 934 750 / 4 734 750) võrreldes süsteemi A 24 %-ga — konkreetne näide järeldusest „hooldus moodustab suurema osa arvest“, mille hinnasiltide võrdlemine täielikult peidab.

## Seos tarkvaraarendusega

TCO on number, mis peaks distsiplineerima iga [ehitada või osta](../ehitada-või-osta-valitsuses/) otsust ja iga [tehnilise võla](../tehniline-võlg-kui-avaliku-väärtuse-kulumine/) tasumise argumenti, sest võla intress ja edasilükatud hooldus on mõlemad käituskulu read, mis kuuluvad samasse diskonteeritud kogusummasse, olenemata sellest, kas keegi on neid jälginud. Platvormi või tarnija valikut pakkuvad insenerid peaksid esitama täieliku TCO tabeli, mitte hankehinna, sest hankehind on täpselt see number, millele üksi tuginemisest ministeeriumide võõrutamiseks Green Booki finantsjuhtum loodi. TCO on ka aus nimetaja [raha eest saadava väärtuse](../raha-eest-saadav-väärtus/) otsustele — VFM võrdleb kasu kuluga, ja alahinnatud kulurida paisutab äriloogika iga VFM-suhtarvu.

## Lõksud

- **Ainult kapitalikulu võrdlus**: kõige levinum hankeviga — tarnijate hinnakirjade võrdlemine ilma iga variandi jaoks sobitatud käituskulu prognoosita.
- **Väljumis- ja migratsioonikulude välistamine**: lepingu lõpu andmete eksportimine, ümberplatvormimine ja tarnijalukustuse trahvid on päris TCO read, mis algses äriloogikas harva ilmuvad.
- **Turva- ja vastavuskulude välistamine**: paikamise sagedus, akrediteeringu uuendamine ja auditikulu kasvavad koos süsteemi vanuse ja keerukusega — vt [avaliku sektori küberturvalisuse väärtus](../avaliku-sektori-küberturvalisuse-väärtus/) — ja jäetakse käituskulu prognoosist rutiinselt välja.
- **Diskonteerimata võrdlus erineva kuluprofiiliga variantide vahel**: kapitalikulukeskse variandi võrdlemine käituskulukesksega ilma diskonteerimata soosib süstemaatiliselt seda varianti, mis juhtub rohkem kulu hilisematele aastatele lükkama.

## Allikad

- HM Treasury, *The Green Book: Central Government Guidance on Appraisal and Evaluation*, 2022. <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government/the-green-book-2020>
- Central Digital and Data Office, Technology Code of Practice. <https://www.gov.uk/guidance/the-technology-code-of-practice>
- National Audit Office, *Digital Transformation in Government*. <https://www.nao.org.uk/>
