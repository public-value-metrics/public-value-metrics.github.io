# AI tootlikkus avalikus sektoris

Mõõdikud selle kohta, mida AI kodeerimisabi inseneride töö tulemusega tegelikult teeb — soovituste vastuvõtmise määr, kontrollitud uuringute kiirendus, PR-ide läbilaskevõime ja koodi püsimine —, toetuvad sisuliselt vastuolulisele tõendusbaasile juba enne, kui avaliku sektori piirangud lisanduvad. Andmete klassifitseerimine piirab, milliseid pärandsüsteemi osi AI tööriist üldse puudutada tohib; hanketsüklite tõttu on hinnatav tööriist sageli ühe mudelipõlvkonna võrra praegusest võimekusest maas; ja julgeolekukontrolli nõuded määravad, kes ja millega seda kasutada võib.

## Miks see on oluline

Kaks enim tsiteeritud kontrollitud uuringut osutavad vastupidistes suundades. Peng jt 2023. aasta GitHub Copiloti randomiseeritud kontrollkatse leidis, et arendajad lahendasid nullist alustatava HTTP-serveri ülesande Copilotiga 55,8 % kiiremini (1 h 11 min vs. 2 h 41 min, n = 95). METRi 2025. aasta randomiseeritud kontrollkatse leidis, et kogenud avatud lähtekoodiga arendajad, kes töötasid *oma küpsetes repositooriumides*, olid 2025. aasta alguse AI tööriistadega 19 % aeglasemad, uskudes samal ajal, et on umbes 20 % kiiremad. Mõlemad uuringud on korralikud; vastuolu ongi tulemus. Nullist alustatava ülesande tõhusus ei kandu üle küpse koodibaasi tulemuslikkusele, ja suur osa valitsuse inseneritööst on küpse koodibaasi töö süsteemides, mis on vanemad ja omapärasemad kui keskmine äriline repositoorium. Central Digital and Data Office'i Generative AI Framework for HMG (2024, <https://www.gov.uk/government/publications/generative-ai-framework-for-hmg>) seab vastutustundliku kasutuselevõtu põhimõtted just seepärast, et seda tõendusbaasi ei saa lihtsalt tarnijate demonstratsioonidest üle võtta; ministeeriumidelt oodatakse, et nad hindaksid tööriistu enne kasutuselevõttu oma andmekäitluse ja turvanõuete järgi.

## Arvutus

```
Vastuvõtumäär     = vastu võetud soovitused / näidatud soovitused
Püsimismäär       = ühendamiseni (merge) jõudnud AI kood / vastu võetud AI kood
Kiirendus         = (t_kontroll − t_AI) / t_kontroll  (AINULT kontrollitud võrdlusest)
Läbilaskevõime muutus = Δ ühendatud PR-id arendaja kohta nädalas

Avaliku sektori katvustegur:
  sobiva koodibaasi osakaal = koodiread süsteemides, mille klassifikatsioon
    (OFFICIAL, OFFICIAL-SENSITIVE, SECRET) lubab tööriista üldse kasutada

Väärtusmudel = arendajad × sobiv katvus × säästetud aeg × täiskulu määr × kasutusaste
             — iga liige vajab kohalikku mõõtmist, ja katvusteguril
             ei ole erasektoris vastet
```

## Läbitöötatud näide

Ministeerium katsetab AI kodeerimisassistenti 300 arendajaga, kuid tööriista tohib kasutada ainult süsteemides klassifikatsiooniga OFFICIAL — 70 % süsteemidest töötajate jaotuse järgi; ülejäänud 30 % (kõrgema klassifikatsiooniga süsteemid) on täielikult välja jäetud.

```
Sobivad arendajad = 300 × 0,70 = 210

Piloodi tulemus: arendajate endi hinnangul säästetud aeg 40 min päevas;
                 ülesande tasemel mõõdetud sääst 12 min päevas (0,2 h)
                 — METRi tajulõhe, korratud päriselus

Väärtustage MÕÕDETUD arv:
  210 × 0,2 h × 220 päeva × £55 tunnis täiskulu × 0,6 kasutusaste
  = 210 × 44 tundi × £55 × 0,6
  = 9240 tundi × £55 × 0,6 ≈ £304 920 aastas võimekust

Kulu: 210 litsentsikohta × £22 kuus × 12 ≈ £55 440 aastas

Neto võimekussuhe ≈ 304 920 / 55 440 ≈ 5,5 : 1
```

Rahastatav ligikaudu kolmandiku ulatuses arendajate endi hinnatud kasust ja ainult pärast klassifikatsiooni lae rakendamist. Kõigi 300 arendaja litsentsimine enesehinnangulise arvu põhjal oleks liialdanud nii sobiva sihtrühma kui ka tegeliku säästuga.

## Seos tarkvaraarendusega

Otse üle kanduvad distsipliinid: korraldage **pragmaatilisi katseid** ministeeriumi enda koodibaasil ja päris tööpiletitel, mitte tarnija demoülesannetel, sest METRi tulemus puudutab just küpset koodibaasi; käsitlege **vastuvõtumäära asendusnäitajana, mitte tulemusena** — kõrge vastuvõtumäär madala püsimismääraga on tarkvaramaailma ülediagnoosimine; siduge iga läbilaskevõime väide **stabiilsuse kontrolliga**, sest DORA 2025. aasta aruanne leidis, et AI kasutuselevõtt tõstab läbilaskevõimet, kuid halvendab muudatuste stabiilsust — just sellise netokasu analüüsi tegemiseks on loodud [DORA mõõdikud avaliku väärtuse jaoks](../dora-mõõdikud-avaliku-väärtuse-jaoks/); ja olge aus, et AI tööriistad võivad [tehnilise võla](../tehniline-võlg-kui-avaliku-väärtuse-kulumine/) koormatud pärandsüsteemides lõhet hoopis suurendada, sest treeningandmetes on valitsuses levinud COBOL, 4GL ja eritellimusel tehtud suurarvutikood alaesindatud, nii et soovituste kvaliteet on sageli nõrgim just süsteemides, mis abi kõige rohkem vajavad. See kuulub laiema küsimuse [AI väärtus valitsuses](../ai-väärtus-valitsuses/) juurde ja peaks alluma samadele [avaliku sektori küberturvalisuse väärtuse](../avaliku-sektori-küberturvalisuse-väärtus/) piirangutele, mis määravad, kus mis tahes kolmanda osapoole tööriist üldse koodi või andmeid näha tohib.

## Lõksud

- **Tarnija uuringu ülekandmine**: nullist alustatava ülesande randomiseeritud katse kiirenduse rakendamine pärandsüsteemide integreerimistööle on täpselt see viga, mille METRi uuring paljastas.
- **Enesehinnang mõõtmise pähe**: 20 protsendipunkti suurune lõhe tajutu ja mõõdetu vahel on selle kirjanduse suurim teadaolev kallutatus, ja see paisutab äriloogikat, mis tugineb ainult arendajate küsitlustele.
- **Klassifikatsiooni lae eiramine**: litsentsi- ja väärtusmudelid, mis põhinevad kogu töötajaskonnal, mitte sobival, klassifikatsiooni järgi lubatud alamhulgal, liialdavad süstemaatiliselt nii kuluefektiivsuse kui ka saavutatava katvusega.
- **Hanketsükli viivitus**: raamlepingupõhine tööriistade hange võib tähendada, et pilootprojekt hindab mudelipõlvkonda, mis on täieliku kasutuselevõtu ajaks 12–18 kuud avalikult saadaolevast maas, nii et algse äriloogika kiirenduse eeldus on enne käivitamist aegunud.

## Allikad

- Peng S, et al., "The Impact of AI on Developer Productivity: Evidence from GitHub Copilot", 2023. <https://arxiv.org/abs/2302.06590>
- METR, "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity", 2025. <https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/>
- DORA, 2025 State of AI-assisted Software Development report. <https://dora.dev/dora-report-2025/>
- Central Digital and Data Office, Generative AI Framework for HMG, 2024. <https://www.gov.uk/government/publications/generative-ai-framework-for-hmg>
