# Kontrafaktuaalne analüüs

Kontrafaktuaal on hinnang sellele, mis oleks juhtunud ilma sekkumiseta. Ilma selleta ei saa programmi käivitamise järel täheldatud muutust eristada muutusest, mis oleks toimunud niikuinii — ei kontrafaktuaali, ei tõendit mõjust, ükskõik kui veenvad „enne ja pärast“ numbrid ka ei paistaks. HM Treasury Magenta Book peab usaldusväärse kontrafaktuaali konstrueerimist mõjuhindamise keskseks metodoloogiliseks ülesandeks, mis on olulisem kui ükski teine üksik disainivalik.

## Miks see on oluline

„Kuritegevus langes aasta jooksul pärast programmi käivitamist 15 %“ ei ole tõend, et programm toimis, kui te ei tea, mis oleks kuritegevusega ilma selleta juhtunud. Kuritegevus oleks võinud seosetute majanduslike või demograafiliste suundumuste tõttu langeda niikuinii 20 %, mis tähendab, et programm tegi kontrafaktuaaliga võrreldes asja tegelikult halvemaks, kuigi toornumber paranes. See on avaliku ja sotsiaalsektori mõjuväidete kõige levinum analüütiline viga: enne-pärast-võrdluse pidamine põhjuslikkuse tõendiks. Magenta Book ütleb selgesõnaliselt, et mõjuhindamine on olemas kontrafaktuaalsele küsimusele vastamiseks — „mis vahet see sekkumine tegi?“ — ning et sellele vastamine nõuab maailma, mida ei juhtunud, hindamist, mitte ainult kirjeldamist.

Eri meetodid konstrueerivad kontrafaktuaali eri kindlusega, ja valitsuse hindamisjuhised järjestavad need vastavalt. Randomiseeritud kontrollkatsed (RCT), kus inimesed või piirkonnad määratakse juhuslikult sekkumist saama või mitte, annavad tugevaima kontrafaktuaali, sest randomiseerimine tagab, et sekkumis- ja kontrollrühm erinevad keskmiselt ainult sekkumise saamise poolest. Cabinet Office ja What Works Network on edendanud RCT-sid kogu Ühendkuningriigi avalikus poliitikas alates Behavioural Insights Teami 2012. aasta aruandest „Test, Learn, Adapt“, just seepärast, et nõrgemad disainid on segavate tegurite suhtes haavatavad — täheldatud erinevus võib peegeldada seda, kes otsustas osaleda, mitte programmi mõju. Kui randomiseerimine on ebapraktiline või ebaeetiline (nagu see sageli on seadusjärgse õigusega programmide või kogu elanikkonda puudutavate poliitikamuudatuste puhul), esitab Magenta Book selge hierarhia nõrgematest, kuid siiski kasulikest alternatiividest: sobitatud võrdlusrühmad, erinevuste erinevuse (difference-in-differences) disainid, regressiooni katkemise disain abikõlblikkuse lävede ümber ja viimase abinõuna lihtne enne-pärast-võrdlus — selgelt märgitud kõige nõrgema tõendusvormina, mis kipub segi ajama programmi mõju kõige muu mõjuga, mis samal ajal muutus.

## Arvutus

Kontrafaktuaalne raamistus, mis kehtib kõigi meetodite puhul:

```
Hinnanguline mõju = tulemus(sekkumisega) − tulemus(kontrafaktuaal: ilma sekkumiseta)

MITTE:
Hinnanguline mõju ≠ tulemus(pärast) − tulemus(enne)   [ajab aja ja sekkumise segi]
```

Erinevuste erinevus, üks valitsuse hindamistes levinumaid kvaasieksperimentaalseid disaine, eraldab sekkumise mõju, lahutades võrdlusrühma enda enne-pärast-muutuse:

```
DiD-hinnang = [tulemus(sekkumisrühm, pärast) − tulemus(sekkumisrühm, enne)]
            − [tulemus(võrdlusrühm, pärast) − tulemus(võrdlusrühm, enne)]
```

See eemaldab mõlemale rühmale ühise suundumuse (nt kõiki mõjutava riikliku majandusnihke), jättes alles ainult sekkumisele omistatava erineva muutuse.

## Läbitöötatud näide

**Tööhõiveprogramm, enne-pärast (nõrk disain)**: tööleaitamise skeem teatab, et osalejate tööhõive tõusis aastaga 40 %-lt 55 %-le — naiivne järeldus on „+15 protsendipunkti programmi tõttu“.

**Sama programm, erinevuste erinevus (tugevam disain)**: sarnastest mitteosalejatest samalt kohalikult tööturult koostatud sobitatud võrdlusrühma tööhõive tõusis sama aasta jooksul 38 %-lt 47 %-le (riigis oli käimas majanduse taastumine).

```
Sekkumisrühma muutus:  55 % − 40 % = +15 protsendipunkti
Võrdlusrühma muutus:   47 % − 38 % = +9 protsendipunkti

DiD-hinnang (programmi tegelik mõju) = 15 − 9 = +6 protsendipunkti
```

Ausalt omistatav mõju on 6 protsendipunkti, mitte 15 — üle poole näilisest enne-pärast-paranemisest oleks toimunud programmist olenemata, ajendatuna samast majanduse taastumisest, mis tõstis ka võrdlusrühma.

**Regressiooni katkemise disain, abikõlblikkuse lävi**: toetusskeem on saadaval ainult alla 50 töötajaga ettevõtetele. Lävest veidi allpool olevate ettevõtete (45–49 töötajat, abikõlblikud) ja veidi ülalpool olevate ettevõtete (50–54 töötajat, mitteabikõlblikud) tulemuste võrdlemine annab usaldusväärse kontrafaktuaali, sest suvalise haldusliku piiri kummalgi pool olevad ettevõtted on muus osas sarnased — abikõlblikkuse määrab lävi, mitte mõni ettevõtte sisuline omadus. Kahe rühma £2000 suurust keskmist tulemuste erinevust, mida täheldatakse ainult lävel, saab toetusele omistada palju suurema kindlusega kui kõigi abikõlblike ja kõigi mitteabikõlblike ettevõtete lihtsat võrdlust (mis erinevad süstemaatiliselt suuruse poolest).

## Seos tarkvaraarendusega

Kontrafaktuaalne mõtlemine peaks kujundama seda, kuidas valitsuse ja sotsiaalsektori tarkvara mõju jälgimise süsteemid ja hindamistorustikud on üles ehitatud:

- Ehitage võrdlusrühma andmete kogumine süsteemi algusest peale sisse — salvestades, kes olid abikõlblikud, kuid ei liitunud, või sobitatud mitteosalejate rühma —, selle asemel et lisada see tagantjärele, kui programm on juba toimunud ja olemas on ainult enne-pärast-andmed.
- Kui randomiseerimine on teostatav (järkjärguline juurutamine, digiteenus, mis lülitatakse mõnele kasutajale sisse enne teisi), seadistage süsteem säilitama juhuslikku määramist päringuga loetava väljana; järkjärguline juurutamine hävitab oma hindamisväärtuse kogemata, kui määramise järjekorda ei logita.
- See on [mõjuhindamise meetodite](../mõjuhindamise-meetodid/) alusmeetod ja see eristab neid teemast [mõjuhindamine versus protsessihindamine](../mõjuhindamine-versus-protsessihindamine/), mille viimane küsib, kas programm viidi ellu kavandatud viisil, mitte seda, kas see põhjustas mõju.
- [Täiendavus ja surnud kaal](../täiendavus-ja-surnud-kaal/) ning [väljatõrjumine ja omistamine](../väljatõrjumine-ja-omistamine/) on mõlemad oma olemuselt kontrafaktuaalsed küsimused — surnud kaal on „milline oleks see konkreetne tulemus olnud ilma sekkumiseta“, rakendatuna korrektsiooni, mitte täieliku hindamisdisaini tasandil.

## Lõksud

- **Enne-pärast-võrdluse käsitlemine põhjuslikkuse tõendina.** See on avaliku ja sotsiaalsektori mõjuaruandluse kõige levinum ja kõige suuremate tagajärgedega viga; enne-pärast-muutus ajab programmi mõju segi kõige muuga, mis samal perioodil muutus.
- **Võrdlusrühma kasutamine, mis erineb sekkumisrühmast süstemaatiliselt.** Sobitatud võrdlusrühm peab olema asjakohaste tunnuste poolest tõeliselt sarnane (vt [kontrafaktuaalse analüüsi](../kontrafaktuaalne-analüüs/) meetodite hierarhiat Magenta Bookis); programmis osalejate (kes liitusid ise ja on sageli motiveeritumad) võrdlemine mitteosalejatega (kes ei liitunud) riskib sellega, et valikukallutatus maskeerub programmi mõjuks.
- **Randomiseerimisvõimaluste hävitamine halva tarnedisainiga.** Järkjärguline või randomiseeritud juurutamine säilitab oma hindamisväärtuse ainult siis, kui määramine on tõeliselt juhuslik ja salvestatud — kui lasta kohalikel juhtidel valida, kes läheb esimesena, kaob mõte.
- **Nõrgast disainist liigse täpsuse väitmine.** Enne-pärast-hinnangut tuleks esitada suunavana, mitte mõõdetud mõju suurusena; Magenta Booki tõendite hierarhia on olemas selleks, et väite tugevus vastaks selle esile toonud disaini tugevusele.

## Allikad

- HM Treasury, "The Magenta Book: Central Government Guidance on Evaluation" (2020), ja selle kvaasieksperimentaalsete meetodite täiendav juhend.
  <https://www.gov.uk/government/publications/the-magenta-book>
- Cabinet Office / Behavioural Insights Team, "Test, Learn, Adapt: Developing Public Policy with Randomized Controlled Trials" (2012).
- What Works Network, standards of evidence guidance. <https://www.gov.uk/guidance/what-works-network>
- Angrist JD, Pischke J-S. *Mostly Harmless Econometrics: An Empiricist's Companion*. Princeton University Press, 2009 (standardviide erinevuste erinevuse ja regressiooni katkemise meetodite kohta).
