# Voomõõdikud valitsuse tarnes

Voomõõdikud — Little'i seadus, pooleliolevate tööde (WIP) piirangud ja voo tõhusus — kirjeldavad, kui kiiresti töö liigub piiratud võimekusega süsteemis. Sprinditahvel on üks selline süsteem; toetustaotluste järjekord, ehituslubade register või viisamenetluse ootejärjekord on täpselt sama matemaatika teises vormiriietuses.

## Miks see on oluline

Valitsuse menetluskoormused on järjekorrasüsteemid, ja järjekorrasüsteemid alluvad järjekorrateooria seadustele, olenemata sellest, kas keegi neid mõõdab. Seadusjärgsed otsustustähtajad teevad selle selgeks: Inglismaa planeerimisõiguse (Town and Country Planning) alusel on enamikul väiksematel planeerimistaotlustel 8-nädalane seadusjärgne otsustustähtaeg ja suurtel taotlustel 13 nädalat — tsükliaja kohustus, mis on otse seadusesse kirjutatud. Home Office'i varjupaigamenetluse ootejärjekord, mida National Audit Office ja Home Affairs Select Committee on korduvalt uurinud, on hästi dokumenteeritud juhtum avalikust süsteemist, kus pooleliolevate tööde hulk kasvas pikka aega kiiremini kui läbilaskevõime, viies tsükliajad kaugele üle igasuguse seadusjärgse või teenuse ootuse. Voomõõdikud annavad nii inseneridele kui ka menetlusjuhtidele just selle ebaõnnestumise viisi jaoks ühise kvantitatiivse sõnavara, selle asemel et jätta see kvalitatiivseks „ootejärjekorra probleemiks“.

## Arvutus

```
Little'i seadus:  WIP = läbilaskevõime × tsükliaeg
              →   tsükliaeg = WIP / läbilaskevõime

Voo tõhusus = aktiivne (töötlus-) aeg / kogu tsükliaeg   (Vacanti)

WIP-piirangu mõju: püsiva läbilaskevõime juures vähendab WIP-i
poolitamine keskmist tsükliaega ligikaudu poole võrra (Little'i seadus
ümber paigutatuna) — hoob, mis on olemas töötajaid lisamata.
```

Vt [DORA mõõdikud avaliku väärtuse jaoks](../dora-mõõdikud-avaliku-väärtuse-jaoks/) sama matemaatika kohta, mida rakendatakse menetluse asemel tarkvara juurutustorustikele.

## Läbitöötatud näide

**Kohaliku omavalitsuse planeerimisosakond**: igal ajahetkel on avatud 400 taotlust (WIP), meeskond lahendab 50 taotlust nädalas (läbilaskevõime).

```
Tsükliaeg = WIP / läbilaskevõime = 400 / 50 = 8 nädalat
```

See langeb täpselt väiksemate taotluste 8-nädalasele seadusjärgsele tähtajale — ilma igasuguse varuta, mis tähendab, et iga kõikumine sissetulevas nõudluses või konsulteeritavate osapoolte vastamisajas lükkab otsused üle seadusliku tähtaja.

**Voo tõhusus**: neist 8 nädalast (56 kalendripäeva) on taotlusel tavaliselt umbes 6 tundi tegelikku menetleja töötlusaega.

```
Voo tõhusus = 6 tundi / (56 päeva × 8 töötundi päevas)
            = 6 / 448 ≈ 1,3 %
```

Vacanti võrdlusalus tarkvarameeskondadele paneb tüüpilise voo tõhususe 15–20 %-le; valitsuse menetlustöö, kus on mitu seadusjärgsete konsulteeritavate üleandmist ja avaliku arutelu aknad, on sageli suurusjärgu võrra madalam. Just 98,7 % „ooteaeg“ on see, kuhu kaheksa nädalat tegelikult kaovad — mitte menetlejate võimekus.

**WIP-piirangu sekkumine**: avatud taotluste piiramine menetleja kohta 15-ga piiramatu 25 asemel (läbilaskevõimet muutmata) viib 16-liikmelise meeskonna WIP-i 400-lt ligikaudu 240-le:

```
Uus tsükliaeg = 240 / 50 = 4,8 nädalat
```

Peaaegu poole lühem tsükliaeg korralduse muudatusest, mitte töötajate lisamisest — sama hoob, mida DORA-stiilis tarnemeeskonnad tõmbavad, kui nad sprindi WIP-i piiravad.

## Seos tarkvaraarendusega

Voomõõdikud on ühine keel tarnemeeskonna Kanbani tahvli ja selle menetlusosakonna vahel, kellele ta tarkvara ehitab: menetleja järjekord ja tõmbetaotluste järjekord alluvad mõlemad Little'i seadusele ja ületavad oma tsükliaja eesmärgid samal viisil — liiga palju WIP-i võrreldes läbilaskevõimega. See on otseselt oluline teema [viivituse kulu avalikes programmides](../viivituse-kulu-avalikes-programmides/) jaoks: tsükliaeg × CoD on naelad, mis igal hetkel järjekorras seisavad, ja teema [teenusestandardid ja tehingumõõdikud](../teenusestandardid-ja-tehingumõõdikud/) jaoks, kus avaldatud menetlusaja eesmärk on tsükliaja kohustus, mida saab selle täitmata jätmise korral diagnoosida ainult voomõõdikutega. Menetlussüsteemi tarkvara peaks näitama WIP-i ja tsükliaega esmaklassiliste tegevusmõõdikutena, mitte matma neid juhtumihaldussüsteemi, mille poole keegi päringuid ei tee.

## Lõksud

- **WIP-piirangute lisamine tegelikku pudelikaela parandamata**: kui piiranguks on välise seadusjärgse konsulteeritava vastamisaeg, liigutab menetlejate WIP-i piiramine järjekorda lihtsalt ülesvoolu, mitte ei lühenda seda.
- **Voo tõhususe käsitlemine sihtmärgina, millega mängida**: aktiivse aja 1,3 % kiirustamine liigutab tsükliaega vaevu; hoob on peaaegu alati ooteolekutes, mis tähendab tavaliselt protsessi ümberkujundamist, mitte menetlejate kiirust.
- **Varieeruvuse eiramine**: Little'i seadus kirjeldab keskmisi; suure nõudluse kõikumisega menetluskoormus vajab puhvervõimekust, mitte ainult rangemat WIP-piirangut, muidu jäävad seadusjärgsed tähtajad kõikuvas sabas ikkagi täitmata, isegi kui keskmine paraneb.
- **WIP-i ebajärjekindel mõõtmine**: juhtum, mis on registrisüsteemis „avatud“, kuid tegelikult seisab kolmanda osapoole ootel, on endiselt WIP; selle väljajätmine ilustab numbreid, muutmata kodaniku jaoks tegelikkust.

## Allikad

- Vacanti D, *Actionable Agile Metrics for Predictability: An Introduction*, Actionable Agile Press, 2015.
- Reinertsen DG, *The Principles of Product Development Flow*, Celeritas Publishing, 2009.
- Ministry of Housing, Communities and Local Government, planning application statutory timescales. <https://www.gov.uk/guidance/making-an-application>
- National Audit Office, reports on Home Office asylum casework and accommodation. <https://www.nao.org.uk/>
