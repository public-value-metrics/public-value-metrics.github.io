# Tehniline võlg kui avaliku väärtuse kulumine

Tehniline võlg on Ward Cunninghami 1992. aasta metafoor varasemate kiirete kodeerimisotsuste kaudse tulevase kulu kohta: **põhiosa** (võlgnetav parandustöö) ja **intress** (pidev pidurdus, mida see tarnimisele avaldab). Valitsuse pärand-IT-süsteemides makstakse see intress otse avalikust väärtusest — aeglasem seadusmuudatuste tarnimine, suurem tõrgete määr kodanikele suunatud teenustes ja kahanev hulk inimesi, kes saavad süsteemi üldse ohutult puudutada.

## Miks see on oluline

Ühendkuningriigi valitsusasutuste pärandsuurarvuti- ja COBOL-ajastu süsteemid — HMRC ja DWP kõige sagedamini tsiteeritute seas — kannavad hästi dokumenteeritud ja kasvavat riski, millele National Audit Office on korduvalt tähelepanu juhtinud, sealhulgas oma aruandes *Digital Transformation in Government* (<https://www.nao.org.uk/>): vananevad platvormid, mida on kallis muuta, mida on üha raskem turvata ja mis sõltuvad spetsialistidest tööjõust, mis jääb pensionile kiiremini, kui seda asendatakse. Erinevalt erasektori tööjärjekorrast asub see võlg otse kodanike ja nende seadusjärgsete õiguste vahel — toetuste arvutusmootor, mida ei saa ohutult muuta, on poliitika elluviimise piirang, mitte lihtsalt inseneriebamugavus. Universal Crediti IT-programmi 2013. aasta taaskäivitamine, kui National Audit Office leidis, et algne arendus ei too raha eest saadavat väärtust ja märkimisväärne osa tarkvaravarast tuli maha kanda, on kanooniline näide hinnastamata tehnilisest võlast, mis jõuab järele elavale, ministritele nähtavale avalikule programmile.

## Arvutus

```
SQALE põhiosa = Σ rikkumiste lõikes (parandusaeg) × arendaja kulumäär
Tehnilise võla suhe (TDR) = parandamiskulu / ümberarenduskulu × 100
                    (SonarQube hinded: A ≤5%, B ≤10%, C ≤20%, D ≤50%)

Intress (number, mis õigustab tasumist):
  intress/aasta = Δ tarnekiirus × väärtus kiirusühiku kohta
                + Δ kodanikele suunatud intsidentide määr × kulu intsidendi kohta
                + spetsialistioskuste lisatasu × mõjutatud töötajate arv
Tasumise argument = PV(horisondi jooksul välditud intress) − parandamiskulu
                    (diskonteeritud Green Booki sotsiaalse diskontomääraga, vt
                    social-discount-rate.md)
```

Põhiosa väljendab kohustust; intress on see, mis esitab investeerimisargumendi avaliku raha komisjonile.

## Läbitöötatud näide

250 000-realine taotluste menetlemise mootor, mis on kirjutatud pärand-4GL-is. Kasutades CAST Appmarqi võrdlusalust, mis on ligikaudu $3,61 tehnilise võla põhiosa koodirea kohta (≈£2,85 tavapärase vahetuskursiga):

```
Põhiosa ≈ 250 000 × £2,85 ≈ £712 500
TDR ≈ 16 % (hinne C)
```

Mõõdetud intress: ministeerium hoiab kolme spetsialistist lepingupartnerit 40 % päevatasu lisatasuga tavaliste vaneminseneride määrade suhtes, sest majasisesed oskused on hääbunud — kuueliikmelise meeskonna puhul lisaks £180 000 aastas. Süsteem põhjustab ka neli suurt menetluskatkestust aastas, millest igaüks peatab otsused umbes 5000 taotleja jaoks ja suunab nad kontaktkeskusesse hinnaga ligikaudu £25 kõne kohta:

```
Intress ≈ £180 000 (oskuste lisatasu)
        + 4 × 5000 × £25 = £500 000 (ümbersuunatud kontaktide kulu)
        ≈ £680 000 aastas
```

Halvimate moodulite sihitud parandamine maksab £1 200 000 ja modelleeringu järgi vähendab see intressi 70 %:

```
Intressi vähenemine = 0,70 × 680 000 = £476 000 aastas
Tasuvusaeg ≈ 1 200 000 / 476 000 ≈ 2,5 aastat
```

Sihtimine on oluline: harva puudutatava koodi parandamine ei anna midagi, sest intress koondub sinna, kus nii muutuste sagedus kui ka võla tihedus on suurimad.

## Seos tarkvaraarendusega

Avaliku väärtuse raamistus, mis tõstab tehnilise võla argumendi kaugemale kui „kood on vana“: väljendage pärandsüsteemid inventuurina, kus kaotatud tarnevõimekus on koondunud, ja siduge see selgesõnaliselt [omamise kogukuluga](../omamise-kogukulu-valitsuse-it-s/), sest intress on tegevuskulu, mis kuulub TCO reale, olenemata sellest, kas rahandus on seda kunagi küsinud. Võlaga koormatud süsteemidel on ka ebaproportsionaalselt suur [küberturvalisuse](../avaliku-sektori-küberturvalisuse-väärtus/) risk, sest paikamise sagedus ja võla tihedus on korrelatsioonis — paikamatu pärandsüsteem on tehniline võlg, mille intressi makstakse intsidendiriskis, mitte naelades. Ja iga parandamise ja funktsiooni vaheline kompromiss on ise [viivituse kulu](../viivituse-kulu-avalikes-programmides/) otsus: võla tasumine lükkab edasi järgmise seadusmuudatuse, millel on oma CoD, mida tuleb kaaluda säästetud intressi vastu.

## Lõksud

- **Ainult põhiosa raporteerimine**: suur, hirmutav parandamishinnang ilma intressinumbrita ei õigusta kulutuste kinnitajale midagi.
- **Tööriistade genereeritud võlanumbrite sõnasõnaline võtmine**: SQALE-stiilis skannerid loendavad reeglirikkumisi; nad jätavad kahe silma vahele kalli võla — arhitektuuriotsused ja dokumenteerimata pärand-äriloogika reeglid —, märgistades samal ajal tühiasju.
- **„Ümberkirjutus väldib seda kõike“**: asendusprogrammid peavad läbima sama distsipliini nagu iga teine äriloogika — kontrafaktuaalne kulu, edu tõenäosus ja diskonteerimine —, mitte saama sellest vabastust, nagu näitas 2013. aasta Universal Crediti taaskäivitamine.
- **Nullvõla utopism**: optimaalne võla tase ei ole null; võlg on finantsvõimendus, mis ostis varasema tarne. Elav küsimus on alati intressimäär, mitte see, kas võlg üldse eksisteerib.

## Allikad

- Cunningham W, "The WyCash Portfolio Management System", OOPSLA experience report, 1992.
- CAST, technical debt estimation (Appmarq benchmark). <https://www.castsoftware.com/glossary/technical-debt-estimation>
- National Audit Office, *Digital Transformation in Government* ja aruanded Universal Crediti kohta. <https://www.nao.org.uk/>
