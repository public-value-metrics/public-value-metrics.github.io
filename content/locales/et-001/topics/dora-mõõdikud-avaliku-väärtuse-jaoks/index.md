# DORA mõõdikud avaliku väärtuse jaoks

DORA (DevOps Research and Assessment) mõõdikud — juurutussagedus, muudatuste läbimise aeg, muudatuste nurjumise määr ja teenuse taastamise aeg ning viienda mõõdikuna töökindlus — on tarkvaratööstuse kõige paremini valideeritud tarne tulemuslikkuse võrdlusalused. Avaliku sektori vastutuse keelde tõlgituna on igaüks neist otsene asendusnäitaja sellele, kui kiiresti ja kui ohutult avalik väärtus kodanikuni jõuab.

## Miks see on oluline

DORA kümme aastat kestnud uurimistöö, mida avaldatakse igal aastal aruandena *Accelerate State of DevOps Report* (Forsgreni, Humble'i ja Kimi metoodika, mida nüüd viib läbi Google Cloud), jagab meeskonnad tippude, kõrge, keskmise ja madala tulemuslikkusega rühmadeks. Tippmeeskonnad juurutavad vajaduse järgi, jõuavad sissekandest tootmiseni vähem kui päevaga, nende muudatustest nurjub ligikaudu 5 % ja nad taastuvad vähem kui tunniga; madala tulemuslikkusega meeskonnad juurutavad kord kuus või harvemini, vajavad kuid, nende muudatustest nurjub umbes 40 % ja nad taastuvad nädalatega. Valitsuses ei ole need inseneride edevusmõõdikud: Government Digital Service'i teenusestandard nõuab, et meeskonnad „itereeriksid ja parandaksid sageli“ ning suudaksid kasutajate vajadustele kiiresti reageerida, ja ministeeriumid, mis ei suuda turvaliselt ja sageli juurutada, on struktuurselt võimetud seda standardit täitma, ükskõik mida nende kasutajauuringud ütlevad. Cabinet Office'i enda digitaalse tõhususe töö leidis, et kodaniku tõukamine nurjunud või aeglasest digitaalsest tehingust telefoni- või paberikanalisse on kallis — GDS-i 2012. aasta Digital Efficiency Report hindas, et mõned digitaalsed tehingud maksavad vaid 20 penni, samas kui telefoni- või silmast silma kontaktid maksavad kuni £8,62 —, nii et muudatuse nurjumine avalikkusele suunatud teenuses ei maksa ainult inseneriaega, vaid lükkab päris naelu kõnekeskuse eelarvesse (vt [kanalivahetuse säästud](../kanalivahetuse-säästud/)).

## Arvutus

```
Juurutussagedus             = tootmisjuurutused / aeg
Muudatuste läbimise aeg     = t(juurutus) − t(sissekanne), mediaan
Muudatuste nurjumise määr   = nurjunud muudatused / kõik muudatused × 100
Taastamise aeg (MTTR)       = t(taastatud) − t(tõrge), mediaan
Töökindlus                  = SLO saavutamine (kättesaadavus, latentsus, korrektsus)
```

Avaliku väärtuse tõlked:

```
Läbimise aeg   → nädalad torustikus × CoD, vt cost-of-delay-in-public-programmes
Nurjumismäär   → kodanikele suunatud intsidentide määr: CFR × kulu ümber
                 suunatud kõnekeskuse kõne kohta (või nurjunud seadusjärgse tehingu kohta)
Taastamise aeg → teenusekatkestuse kahju: MTTR × (tunnis blokeeritud
                 taotlused) × hilisem kulu või heaolukadu ühiku kohta
Töökindlus     → kasu diskont: 99 % kättesaadavusega teenus annab
                 ≈ 0,99 oma modelleeritud kasust — tarne vaste
                 kasutuselevõtu või nõuetele vastavuse puudujäägile
```

## Läbitöötatud näide

Kohaliku omavalitsuse toetustaotluste portaali meeskond enne ja pärast tarneinseneeria investeeringut:

```
                    Enne        Pärast
Juurutused          kord kuus   kord nädalas
Läbimise aeg        8 nädalat   5 päeva
CFR                 30 %        10 %
MTTR                3 päeva     4 tundi
```

Meeskond tarnib umbes 25 parandust aastas, keskmise väärtusega £8000 nädalas ([viivituse kulu](../viivituse-kulu-avalikes-programmides/)). Läbimise aja lühendamine ligikaudu 7,3 nädala võrra toob iga parenduse kasuvoo ettepoole: 25 × 7,3 × 8000 ≈ **£1 460 000 aastas** varem tarnitud väärtust. Nurjumismäära poolelt: 25 × (0,30 − 0,10) = 5 nurjunud muudatust aastas vähem; iga nurjunud muudatus avalikus portaalis suunab hinnanguliselt 2000 kodanikku telefonikanalisse hinnaga £8,62 20 penni asemel, netokuluga ligikaudu £8,42 × 2000 ≈ £16 840 intsidendi kohta, nii et 5 intsidendi vältimine säästab ≈ **£84 200 aastas**. Tarneinseneeria investeeringut väärtustatakse samas vääringus nagu mis tahes muud avaliku väärtuse juhtumit.

## Läbitöötatud näide jätkub: töökindlus

Kui portaal töötab 97 % kättesaadavusega sihiks seatud 99,5 % asemel ja iga seisakuprotsendipunkt on modelleeritud kui 2 % loobumise tõttu kaotatud taotlustest, annab teenus ligikaudu 0,975 oma modelleeritud £2 miljoni aastasest kasust — £50 000 aastane kasu diskont, mida puhas tööaja töölaud kunagi esile ei too.

## Seos tarkvaraarendusega

DORA mõõdikud on avaliku teenuse tegevusmõõdikud teistes riietes: läbimise aeg vastab [teenusestandarditele ja tehingumõõdikutele](../teenusestandardid-ja-tehingumõõdikud/); muudatuste nurjumise määr vastab ümbertöö- ja kaebuste määradele; MTTR vastab sellele, kui kaua seadusjärgne teenus taotlejatele kättesaamatu on. Parendusvõtted kanduvad üle mõlemas suunas, sest mõlemad on vastutuspiirangute all olevad järjekorrasüsteemid — vt aluseks oleva järjekorramatemaatika kohta [voomõõdikud valitsuse tarnes](../voomõõdikud-valitsuse-tarnes/). Pange tähele ka DORA 2025. aasta tulemust, et AI kasutuselevõtt on seotud suurema läbilaskevõime, kuid *halvema* stabiilsusega — sekkumine, millel on nii tõhusus kui ka kõrvalmõjud, mis on täpselt see netokasu analüüs, mille selle rühma teema [AI tootlikkus](../ai-tootlikkus-avalikus-sektoris/) läbi teeb.

## Lõksud

- **Mõõdikutega mängimine**: juurutuste arvu paisutamine tühjade väljalasetega või kiirparanduste väljajätmine muudatuste nurjumise arvestusest. Määratlege sündmused sama täpselt, nagu seadusjärgne teenusestandard määratleb „eduka tehingu“.
- **Ministeeriumideülesed edetabelid**: DORA rühmad võrdlevad tarnepraktikaid, mitte erineva riskiprofiiliga teenuseid; „kõrge“ hinnanguga maksude tasumise süsteem võib olla õige hoiak seal, kus „tipp“ oleks kindlustamisnõudeid arvestades hoolimatu.
- **Ainult ühe mõõdiku optimeerimine**: kiirus ilma muudatuste nurjumise määrata on klassikaline läbilaskevõime ja ebastabiilsuse vahetuskaup — raporteerige kõiki nelja koos, mitte ühe skoorina.

## Allikad

- DORA research and the annual *Accelerate State of DevOps Report*. <https://dora.dev/>
- Forsgren N, Humble J, Kim G, *Accelerate: The Science of Lean Software and DevOps*, IT Revolution Press, 2018.
- Cabinet Office, Digital Efficiency Report, 2012.
- DORA, 2025 State of AI-assisted Software Development report. <https://dora.dev/dora-report-2025/>
