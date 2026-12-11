# Avalike teenuste tootlikkus

Avalike teenuste tootlikkus mõõdab, kui tõhusalt muudavad avalikud kulutused sisendid (töötajad, kapital, kaubad ja teenused) kvaliteediga korrigeeritud väljunditeks teenuste puhul — tervishoid, haridus, politsei, sotsiaalhoolekanne —, millel puudub turuhind ja seega tulunumber, millega kulusid jagada. Ühendkuningriigi Office for National Statistics on seda aegrida avaldanud alates 2000. aastate keskpaigast ja see on endiselt metoodiliselt kõige arenenum riiklik katse vastata küsimusele „kas valitsus muutub raha avalikeks teenusteks muutmisel paremaks või halvemaks?“

## Miks see on oluline

Turul on tootlikkus (väljundi väärtus) / (sisendi kulu), ja väljundi väärtus on jälgitav, sest keegi maksab selle eest. Puusaliigese endoproteesil, koolikohal ja politseipatrullil müügihinda ei ole, nii et naiivselt saab mõõta ainult *sisendeid* (mis kulutati) — mis ahvatleb kommentaatoreid pidama kasvavaid avalikke kulutusi automaatselt halvaks, sest rohkem sisendit stabiilse pealkirjategevuse juures paistab kahaneva tootlikkusena. ONS-i metoodika, mis on esitatud tema avalike teenuste tootlikkuse „Sources and Methods“ väljaannetes, lahendab selle, koostades *väljundi* indeksi tegevuste mahtudest (tehtud operatsioonid, õpetatud õpilased, uuritud kuriteod) ja seejärel *korrigeerides kvaliteedi järgi* seda väljundiindeksit — tervishoius ellujäämismäärade ja ooteaegade kaasamisega, hariduses õpitulemuste kaasamisega, politseitöös selliste tulemuste kaasamisega nagu juhtumite lahendamine —, nii et teenus, mis teeb sama arvu operatsioone, kuid saavutab parema ellujäämismäära, registreeritakse tootlikumana, mitte lihtsalt kallimana. ONS-i väljaannetes korduv peamine järeldus on sektorile kainestav: Ühendkuningriigi avalike teenuste tootlikkus langes COVID-19 pandeemia ajal järsult ja ONS-i enda 2020. aastate keskpaiga väljaannete järgi ei olnud see mitmes alamsektoris, sealhulgas tervishoius, ikka veel taastunud 2019. aasta tasemele, isegi kui kulutused kasvasid — lõhe, mis raamistab „rohkem rahastust“ ja „rohkem tootlikkust“ kaheks täiesti eraldi küsimuseks.

## Arvutus

```
Väljundiindeks (maht)   = Σ (tegevus_i × suhtelise ühikukulu kaal_i), baasaasta kaaludega
                          kõigi teenustegevuste lõikes (nt puusaoperatsioonid,
                          kaeoperatsioonid, perearsti vastuvõtud), analoogselt
                          Laspeyresi/Paasche mahuindeksiga

Kvaliteedi korrigeerimine = väljundiindeks × kvaliteedi korrigeerimistegur
                          (nt ellujäämismäärade, ooteaegade, õpitulemuste või
                          korduvkuritegevuse muutuse kaasamine toormahu kordajana)

Sisendiindeks           = Σ (töötunnid × tööjõukulu kaal) + (kaupade/teenuste kulu,
                          deflateeritud) + (kapitali kulum)

Kogutegurite tootlikkuse kasv = kvaliteediga korrigeeritud väljundiindeksi % muutus
                                − sisendiindeksi % muutus
```

## Läbitöötatud näide

**Illustratiivne NHS-i akuutravisektori tootlikkuse arvutus** (struktuur järgib ONS-i metoodikat):

```
1. aasta: väljundi mahuindeks = 100,0 (baasaasta), sisendiindeks = 100,0
          → tootlikkusindeks = 100,0

2. aasta: tegevuste maht kasvab 3,0 % (rohkem operatsioone, rohkem vastuvõtte)
          kuid keskmine ooteaeg halveneb, mis toob kaasa kvaliteedi
          korrigeerimise allahindluse −1,0 %
          Kvaliteediga korrigeeritud väljundiindeks = 100 × 1,030 × 0,990 = 101,97

          Sisendid kasvavad: töötajate arv +4,0 %, muud kulud (deflateeritud) +1,5 %,
          kaalutud sisendiindeks = 100 × 1,032 = 103,2

Tootlikkuse kasv = (101,97 / 100 − 1) − (103,2 / 100 − 1)
                 = 1,97 % − 3,2 % = −1,23 protsendipunkti

Tõlgendus: tegevus kasvas, kuid sisendid kasvasid kiiremini ja kvaliteet
langes veidi, nii et tootlikkus — väljund sisendiühiku kohta — langes,
kuigi „osutati rohkem ravi“.
```

See on täpselt muster, mida ONS-i väljaanded on pärast pandeemiat korduvalt raporteerinud NHS-i osade kohta: kasvavad kulutused ja kasvav toortegevus koos langeva mõõdetud tootlikkusega, kui arvesse on võetud nii kvaliteedi korrigeerimine kui ka sisendite kasv.

## Seos tarkvaraarendusega

Avalike teenuste tootlikkus on elanikkonna tasandi vaste inseneride tootlikkuse vaidlustele (tarnitud loopunktid versus [DORA mõõdikud](../dora-mõõdikud-avaliku-väärtuse-jaoks/) versus [voomõõdikud](../voomõõdikud-valitsuse-tarnes/)): toorläbilaskevõime ilma kvaliteedi korrigeerimiseta on haiglas täpselt sama eksitav kui „tarnitud koodiread“ tarkvarameeskonnas. Ministeeriumidele tulemusandmete torusid ehitavad meeskonnad peaksid käsitlema kvaliteedi korrigeerimist esmaklassilise, versioonitud teisendusetapina, mitte joonealuse märkusena — sest ONS-i enda usaldusväärsus põhineb sellel, et see korrigeerimine on läbipaistev, reprodutseeritav ja parema kvaliteediga andmete saabumisel ümber vaadatav (ONS vaatab varasemate aastate tootlikkuse hinnanguid üle, kui aluseks olevad kvaliteediandmed — nt ellujäämismäärad — lõplikuks saavad, nii et iga neid statistikaid tarbiv allavoolu süsteem peab käsitlema tagasiulatuvaid revisjone, mitte ainult uusi perioode lisama). See ristub ka otse teemadega [omamise kogukulu](../omamise-kogukulu-valitsuse-it-s/) ja [tehisintellekti tootlikkus avalikus sektoris](../ai-tootlikkus-avalikus-sektoris/): süsteem, mis suurendab toortegevuse mahtu kvaliteeti parandamata või säilitamata, ei ole ONS-i enda definitsiooni järgi tootlikkuse paranemine.

## Lõksud

- **Sisendite kasvu käsitlemine tootlikkuse kasvuna**: rohkem kulutusi, mis rahastavad rohkem töötajaid, toodab rohkem *tegevust*, mitte rohkem *tootlikkust*, kui väljund sisendiühiku kohta samuti ei kasva — need kaks aetakse poliitilistes kommentaarides rutiinselt segi.
- **Kvaliteedi korrigeerimise täielik eiramine**: ainult toortegevuste loenditest ehitatud väljundiindeks näitab „tootlikkuse kasvu“ millegi madalama väärtuse või kvaliteediga rohkem tegemisest; ONS-i kvaliteedi korrigeerimine on olemas just selle tabamiseks.
- **Alamsektorite tootlikkusindeksite võrdlemine ilma metoodika versiooni sobitamata**: tervishoiu, hariduse ja politseitöö tootlikkus on igaüks ehitatud erinevatest tegevus- ja kvaliteediandmete allikatest erinevate revisioonitsüklitega — naiivne sektoritevaheline võrdlus võrdleb ühildumatuid instrumente.
- **Ühe aasta tootlikkuse languse lugemine püsiva suundumusena**: pandeemia- ja pandeemiajärgse ajastu tootlikkusnäitajad on näidanud märkimisväärset aastast aastasse kõikumist, kuna kvaliteediandmed ise (nt ootejärjekorrad, plaanilise ravi taastumine) nihkusid; ONS hoiatab järjekindlalt üheaastaste muutuste ületõlgendamise eest.

## Allikad

- Office for National Statistics, "Public Service Productivity" series.
  <https://www.ons.gov.uk/economy/economicoutputandproductivity/publicservicesproductivity>
- Office for National Statistics, "Public Service Productivity: Total, UK — Sources and Methods."
  <https://www.ons.gov.uk/economy/economicoutputandproductivity/publicservicesproductivity>
