# Varihinnastamine

Varihind on hinnanguline väärtus, mis omistatakse hüvele, ressursile või välismõjule, millel puudub jälgitav turuhind või mille turuhind on moonutatud ega peegelda selle tegelikku sotsiaalset väärtust. Valitsuse hindamine tugineb väikesele ametlike varihindade kogumile — süsinik, mittetöine aeg, töötu tööjõud —, mis avaldatakse keskselt, et iga ministeerium kasutaks sama numbrit.

## Miks see on oluline

Varihinnad on olemas, sest [sotsiaalne kulu-tulu analüüs](../sotsiaalne-kulu-tulu-analüüs/) ei saa toimida ilma iga kulu ja kasu rahalise väärtuseta, ja mitmel kõige tagajärjekamal neist — emiteeritud süsiniku tonn, pendeldaja aja tund, muidu töötu tööjõu tund — puudub turuhind üldse või on turuhind, mis esitab nende tegelikku sotsiaalset kulu valesti. HM Treasury ja Department for Energy Security and Net Zero avaldavad ühiselt süsiniku varihinna, mida kasutatakse kogu Ühendkuningriigi valitsuse hindamises (<https://www.gov.uk/government/publications/valuing-greenhouse-gas-emissions-in-policy-appraisal>), ja see ei ole tuletatud ühestki süsinikuturu hinnast, vaid eesmärgiga kooskõlas olevast lähenemisest: süsiniku väärtus määratakse piirvähendamiskulu tasemel, mis on vajalik Ühendkuningriigi seadusega kehtestatud süsinikueelarvete saavutamiseks, ja see on põhimõtteliselt erinev loogika kui jälgimine, millise hinnaga süsinikuga ELi või Ühendkuningriigi heitkogustega kauplemise süsteemis tegelikult kaubeldakse.

Variplaga määr järgib tööjõu poolel sarnast loogikat. Kellegi palkamine, kes oleks muidu olnud töötu, ei maksa ühiskonnale tema täit palka — osa sellest palgast on ülekanne loobutud toetusmaksetest ja kaotatud vaba-/otsinguajast, mitte uus netokulu ühiskonna ressurssidele —, nii et Green Booki juhised määravad töötusest tulnud tööjõu varihinna alla turupalga, peegeldades selle tööjõu tegelikku alternatiivkulu (vt [alternatiivkulu avalikes kulutustes](../alternatiivkulu-avalikes-kulutustes/)), mitte selle turuhinda.

## Arvutus

```
Süsiniku varihind (illustratiivne struktuur, kehtivad väärtused
ametlikust BEIS/DESNZ süsinikuväärtuste tööriistast — ärge kasutage
aegunud arve):
  Kaubeldava sektori väärtus: lähtub ETS-i lubatud heitkoguse ühikute
    hinnatrajektooridest
  Mittekaubeldava sektori (eesmärgiga kooskõlas) väärtus: määratakse
    seadusega kehtestatud süsinikueelarvete täitmiseks vajaliku
    piirvähendamiskulu tasemel, kasvades aja jooksul, kui lihtsamad
    vähendamisvõimalused ammenduvad
  Rakendatakse kui: £/tonn CO2e × variandi emiteeritud või vähendatud
    tonnid, tulevaste aastate puhul diskonteeritud sotsiaalse
    diskontomääraga

Variplaga määr (SWR):
  SWR = turupalk − (säästetud loobutud vaba-/otsinguaja väärtus
                    + enam mitte makstavate sotsiaaltoetuste väärtus)
  Tavaliselt väljendatud turupalga murdosana (nt SWR = 0,6
    × turupalk kõrge töötusega piirkonnas, Green Booki lisa A
    juhiste järgi vaba võimsusega tööturgude kohta)
```

Mõlemad arvud on keskselt määratud poliitilised kokkulepped, mitte empiirilised turuvaatlused — varihinna kogu mõte on asendada puuduvat või moonutatud turgu, nii et seda kasutav hindamine peab viitama kehtivale ametlikule allikale, mitte tuletama oma arvu, just selleks, et iga ministeeriumi hindamine oleks võrreldav.

## Läbitöötatud näide

**Riigivalitsus**: üleujutuskaitse projekti hindamine hindab, et see väldib 30-aastase hindamisperioodi jooksul 400 tonni CO2e heidet aastas (avariiseadmete väiksema kasutuse ja välditud ülesehitamise väiksema kehastunud süsiniku kaudu), võrreldes „minimaalse tegevuse“ lähtealusega.

```
Illustratiivne süsiniku varihind: £280 tonni CO2e kohta (1. aasta, kasvab
  hindamisperioodi jooksul ametliku mittekaubeldava süsiniku väärtuste
  ajakava järgi)
1. aasta süsinikukasu = 400 × £280 = £112 000
```

Kuna ametlikus ajakavas süsiniku väärtus hindamisperioodi jooksul *kasvab* (peegeldades karmistuvaid süsinikueelarveid), peab analüütik rakendama 30-aastase voo iga aasta jaoks õiget aastapõhist väärtust, mitte ühtlast määra — 1. aasta väärtuse kasutamine kogu perioodi vältel alahindaks hilisemate aastate kasu ja moonutaks järjestust võrreldes alternatiivsete, erineva süsinikuprofiiliga üleujutuskaitse lahendustega.

**Kohalik omavalitsus**: nõukogu pikaajaliste töötute elanike tööhõive toetusprogramm paigutab 150 inimest töökohtadele palgaga £11 tunnis. Selle väärtustamine täie turupalga alusel arvestaks programmile sotsiaalse kasuna £11 × töötatud tunnid, kuid variplaga määra lähenemine tunnistab, et need ei olnud töötajad, kes tulid teistelt töökohtadelt — nende tööjõu tegelik alternatiivkulu enne programmi oli madal.

```
Turupalk: £11,00 tunnis
Variplaga määr (illustratiivne, kõrge kohalik töötus): 0,6 × turupalk = £6,60 tunnis
Töötatud tunni kohta omistatav sotsiaalne netokasu ≈ £11,00 − £6,60 = £4,40 tunnis
  („lisaväärtus“, mis tekib tõeliselt jõude oleva tööjõu tootmisse viimisest,
   eristatuna palgast endast, mis on suures osas ülekanne)
```

Seepärast võivad kõrge töötusega piirkondade tööhõiveprogrammide hindamised näidata positiivset sotsiaalset netoväärtust isegi siis, kui sama programm täishõivega piirkonnas, kus väljatõrjutud tööjõud tuleks lihtsalt teistelt töökohtadelt, seda ei näitaks.

## Seos tarkvaraarendusega

Varihinnastamine puudutab tarkvara tarnimist otse harva, kuid see on oluline alati, kui äriloogika väidab IT-muudatusest süsiniku- või sotsiaalset kasu — andmekeskuste konsolideerimine, mis väidab süsinikusäästu, või paberivaba teenus, mis väidab välditud printimise ja postituse süsinikku, peab kasutama kehtivat ametlikku süsiniku varihinda, mitte väljamõeldud arvu, ja rakendama õiget aasta-aastalt ajakava, mitte ühtlast määra, täpselt nagu iga teise Green Booki hindamise sisendi puhul. Vt [omamise kogukulu valitsuse IT-s](../omamise-kogukulu-valitsuse-it-s/) ja [avaliku sektori küberturvalisuse väärtus](../avaliku-sektori-küberturvalisuse-väärtus/), mis mõlemad vajavad sageli raskesti rahaks arvestatava sisendi (lekkerisk, seisakuaeg) jaoks varihinda otse hinnastatud kirjete kõrval.

## Lõksud

- **Aegunud süsiniku- või palganumbri kasutamine.** Mõlemat väärtust vaadatakse keskjuhistega perioodiliselt üle; asendatud arvule ehitatud hindamine ei pea Treasury kontrollile vastu.
- **Ühtlase süsiniku varihinna rakendamine mitme aastakümne hindamisele.** Ametlik ajakava kasvab aja jooksul; 1. aasta väärtuse kasutamine kogu perioodi vältel esitab kasude või kulude profiili valesti.
- **Variplaga segiajamine töötaja tegeliku palga allahindlusega.** Variplaga määr korrigeerib *hindamise* tööjõusisendi väärtustamist, mitte palka, mida töötajale tegelikult makstakse — nende kahe segiajamine kutsub (ekslikult) õigustama turutasemest madalamat palka.
- **Oma varihinna tuletamine ametliku asemel.** Varihinnad on poliitilised kokkulepped just selleks, et hindamised oleksid ministeeriumide vahel võrreldavad; kohapeal väljamõeldud arv, olgu see kui tahes hästi põhjendatud, lõhub selle võrreldavuse.

## Allikad

- HM Treasury / Department for Energy Security and Net Zero. "Valuing greenhouse gas emissions in policy appraisal." <https://www.gov.uk/government/publications/valuing-greenhouse-gas-emissions-in-policy-appraisal>
- HM Treasury. "The Green Book: appraisal and evaluation in central government," Annex A (shadow price of labour, non-work time values).
  <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- Little IMD, Mirrlees JA. "Project Appraisal and Planning for Developing Countries." Heinemann, 1974 (varihinnastamise alusmetoodika).
