# Sotsiaalne kulu-tulu analüüs (SCBA)

Sotsiaalne kulu-tulu analüüs teisendab poliitika või programmi iga kulu ja kasu — nii turu- kui ka mitteturupõhise — ühiseks rahaühikuks, diskonteerib tulevased vood nüüdisväärtusse ja tasaarveldab need, et saada üks number: kas see ettepanek muudab ühiskonna paremaks ja kui palju?

## Miks see on oluline

SCBA on [Green Booki hindamise](../green-booki-hindamine/) majandusliku juhtumi vaikimisi kvantitatiivne meetod: HM Treasury juhised nõuavad, et ettepanekud näitaksid positiivset sotsiaalset nüüdispuhasväärtust (NPSV) kõikjal, kus kasusid saab usaldusväärselt rahaks arvestada, kasutades mitteturuhüvede väärtustamise põhiprintsiibina maksevalmidust (<https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>, Chapter 5). Distsipliin, mida see peale surub, on see, et „sotsiaalne“ kulu-tulu analüüs ei ole sama harjutus kui erasektori investeeringu hindamine: see peab hõlmama kulusid ja kasusid, mis langevad kolmandatele osapooltele, kes ei ole tehingu osapooled (välismõjud), see peab kasutama [sotsiaalset diskontomäära](../sotsiaalne-diskontomäär/), mitte kommertslikku kapitali hinda, ja see peaks rakendama [jaotuslikku kaalumist](../jaotuslik-kaalumine/), kui nael on vaesemale leibkonnale olulisem kui rikkamale.

SCBA laguneb täpselt seal, kus selle kriitikud seda ootavad: hüved, millel puudub turuanaloog — puhas õhk, sotsiaalne sidusus, päästetud elu väärtus —, tuleb rahaks arvestada [väljendatud eelistuse](../väljendatud-eelistuse-hindamine/) või [ilmnenud eelistuse](../ilmnenud-eelistuse-hindamine/) meetoditega või tuleb konstrueerida [varihind](../varihinnastamine/). Kui rahaks arvestamine on vaieldav, mitte lihtsalt keeruline, soovitab Green Book ise langeda tagasi [kulutõhususe analüüsile](../kulutõhususe-analüüs-valitsuses/) või [mitmekriteeriumilisele otsuseanalüüsile](../mitmekriteeriumiline-otsuseanalüüs/), selle asemel et sundida peale numbrit, mida keegi ei usu.

## Arvutus

```
NPSV = Σ [t=0 kuni T] (Kasu_t − Kulu_t) / (1 + r)^t

kus:
  Kasu_t = kõik rahaks arvestatud kasud aastal t, sealhulgas mitteturuhüved,
           mis on väärtustatud väljendatud/ilmnenud eelistuse või varihinna kaudu
  Kulu_t = kõik rahaks arvestatud kulud aastal t, sealhulgas ressursside
           alternatiivkulu (vt ../opportunity-cost-in-public-spending/)
  r      = sotsiaalne diskontomäär (HM Treasury määrab 3,5 %, mis langeb
           pärast 30. aastat madalamatele määradele, Green Booki lisa A järgi)
  T      = hindamisperiood

Kasu-kulu suhe (BCR) = Σ PV(kasud) / Σ PV(kulud)
```

BCR üle 1 (või NPSV üle nulli) näitab sotsiaalset netoväärtust. Green Booki raha eest saadava väärtuse kategooriad (nagu neid kasutatakse transpordi ja taristu hindamisel) märgistavad BCR vahemikud: alla 1,0 on kehv raha eest saadav väärtus, 1,0–1,5 madal, 1,5–2,0 keskmine, 2,0–4,0 kõrge ja üle 4,0 väga kõrge. Tundlikkusanalüüs — NPSV uuesti arvutamine pessimistlike ja optimistlike eeldustega — on kohustuslik, mitte valikuline, sest rahaks arvestatud mitteturukasudel on laiad ebakindlusvahemikud.

## Läbitöötatud näide

**Kohalik omavalitsus**: nõukogu hindab £3 mln investeeringut uude jalgratta- ja jalgteede võrgustikku 20-aastase hindamisperioodi jooksul 3,5 % diskontomääraga.

```
Kulud: £3 mln kapitali aastal 0, £50 000 aastas hooldust (aastad 1–20)
PV(hooldus) ≈ £50 000 × 14,2 (20 aasta annuiteetkordaja 3,5 % juures) ≈ £710 000
PV(kulud) kokku ≈ £3,71 mln

Kasud (kõik rahaks arvestatud avaldatud DfT/WHO väärtustamistööriistadega):
  Suurenenud kehalise aktiivsuse tervisekasu: £180 000 aastas
  Töölt puudumise vähenemine: £40 000 aastas
  Ummikute vähenemine (vähem autosõite): £60 000 aastas
  Kasuvoog kokku: £280 000 aastas
PV(kasud) ≈ £280 000 × 14,2 ≈ £3,98 mln

NPSV = £3,98 mln − £3,71 mln = +£0,27 mln
BCR = 3,98 / 3,71 = 1,07 → „madal“ raha eest saadav väärtus
```

Projekt ületab lati, kuid napilt; tundlikkusarvutus 20 % madalama tervisekasu hinnanguga (mis peegeldab kehalise aktiivsuse väärtustamise tõelist ebakindlust) viib BCR alla 1,0, ja just seepärast nõuab Green Book, et tundlikkustabel avaldataks pealkirjanumbri kõrval, mitte ainult kesksete hinnangute.

**Heategevusorganisatsioon**: imikusuremuse ennetamise programmi, mis maksab £500 000 aastas, hinnatakse statistilise elu väärtuse (VSL) abil — see on varihind, mitte jälgitud turuhind — ligikaudu £2,1 mln (HM Treasury 2023. aastal uuendatud arv, mis on ise tuletatud väljendatud eelistuse uuringutest). Ühe imiku surma ärahoidmine aastas £500 000 kulu juures annab BCR-iks 4,2, kindlalt „väga kõrge“ raha eest saadav väärtus — kuid kogu tulemus põhineb VSL-i arvul, mistõttu iga VSL-i kasutav SCBA peab avalikustama selle eeldusena, mitte faktina.

## Seos tarkvaraarendusega

SCBA on loomulik raamistik valitsuse tarkvara platvormi- ja taristuinvesteeringute otsustele — näiteks jagatud isikutuvastusplatvormi võrdlemine ministeeriumide punktlahendustega nõuab rahaks arvestamist selliste kasude puhul nagu dubleeritud liitumiskulude vähenemine, pettuste vähenemine ja kiirem teenuseni jõudmise aeg, millel endal turuhinda pole. Aluseks olevat teenust ehitavad insenerid peaksid ootama, et programmijuhid küsivad selle analüüsi jaoks sisendeid: tehingute ühikukulud (vt [kulu tehingu kohta](../kulu-tehingu-kohta/)), oodatavad mahud ning halvenemise/seisakuaja kulud. Kõige olulisem üle võetav distsipliin: diskonteerige tulevased kasud, nimetage kontrafaktuaalne lähtealus selgesõnaliselt (vt [kontrafaktuaalne analüüs](../kontrafaktuaalne-analüüs/)) ja ärge kunagi esitage üht punkthinnangut ilma selle tundlikkusvahemikuta.

## Lõksud

- **Kasude topeltarvestus.** Nii „säästetud aja“ kui ka „sellest ajast saadud tootlikkuse“ arvestamine eraldi kasuridadena paisutab argumenti; säästetud aeg on kasu, selle hilisem kasutus ei ole lisakasu, kui seda pole sõltumatult tõendatud.
- **Väljatõrjutud kulude väljajätmine.** Projekt, mis viib ummikud ühelt teelt teisele või pettused ühest kanalist teise, ei ole loonud netokasu, millele selle pealkirja-NPSV vihjab — vt [väljatõrjumine ja omistamine](../väljatõrjumine-ja-omistamine/).
- **Erasektori diskontomäära kasutamine.** Kommertsliku kapitali hinna (näiteks 8–10 %) rakendamine sotsiaalse diskontomäära asemel alahindab süstemaatiliselt pika horisondiga avalikke kasusid, nagu tervise- ja keskkonnakasud — vt [sotsiaalne diskontomäär](../sotsiaalne-diskontomäär/).
- **Vaieldamatu rahaks arvestamine ja vaieldava käeviipega mööda minemine.** Kui kaks kolmandikku ettepaneku kasust on kindlalt rahaks arvestatud tõhususe sääst ja üks kolmandik kõikuvalt rahaks arvestatud heaolukasu, segab pealkirja-NPSV vaikselt kõva numbri pehmega; raporteerige need eraldi.

## Allikad

- HM Treasury. "The Green Book: appraisal and evaluation in central government." 2022, Chapter 5.
  <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government>
- HM Treasury. "Green Book supplementary guidance: value of a statistical life." 2023.
  <https://www.gov.uk/government/publications/green-book-supplementary-guidance-value-of-a-statistical-life>
- Department for Transport. "TAG unit A1.1: cost-benefit analysis." Transport Analysis Guidance.
  <https://www.gov.uk/guidance/transport-analysis-guidance-tag>
