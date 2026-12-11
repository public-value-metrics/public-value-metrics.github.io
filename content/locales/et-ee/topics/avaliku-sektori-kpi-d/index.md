# Avaliku sektori KPI-d

Peamine tulemusnäitaja (key performance indicator, KPI) on valitud ja jälgitav mõõdik, mis näitab asendajana, kas avalik teenus teeb oma tööd hästi. Valitsuses ei ole KPI valik kunagi neutraalne: kuna KPI-d on seotud eelarvete, edetabelite ja karjääridega, kujundab nende valimine kõigi allavoolu olijate käitumist, sageli rohkem kui poliitika, mis teenuse lõi.

## Miks see on oluline

Charles Goodharti 1975. aasta tähelepanek rahapoliitika kohta — mille populariseeris hiljem Marilyn Strathern sõnastuses „kui mõõdikust saab eesmärk, lakkab see olemast hea mõõdik“ — on avaliku sektori tulemusjuhtimise kõige olulisem hoiatussilt. Süsteemi *kirjeldamiseks* valitud KPI hakkab seda süsteemi *moonutama* hetkel, mil ressursid, palk või poliitiline ellujäämine selle külge seotakse. Kanooniline näide on NHS-i kiirabi reageerimisajad: kui kaheksaminutiline A-kategooria reageerimiseesmärk muutus siduvaks, näidati, et mõned trustid „parkisid“ kiirabiautosid veidi väljaspool reageerimisaja kella või klassifitseerisid kõnesid ümber, et numbrit saavutada ilma patsientide tulemusi muutmata. Ühendkuningriigi National Audit Office'i juhised tulemusnäitajate valimise ja kasutamise kohta — mis on esitatud tema raha eest saadava väärtuse aruannetes ning raamistikes „Performance Measurement by Regulators“ ja „Choosing the Right FABRIC“ (Fit for purpose, Appropriate, Balanced, Robust, Integrated, Cost-effective) — on olemas just seepärast, et ministeeriumid valisid pidevalt näitajaid, mida oli lihtne raporteerida, mitte näitajaid, millega oli raske manipuleerida. Tarkvarainsener, kes tarnib töölaua, mille järgi ministrit või direktorit hinnatakse, kujundab — tahtes või tahtmata — avaliku institutsiooni stiimulistruktuuri.

## Arvutus

KPI disain on raamistikukujuline teema, kuid kandidaat-KPI *hindamine* on korratav kontrollnimekiri, mitte valem:

```
Hinnake iga kandidaat-KPI-d järgmiste kriteeriumide alusel:
  Eesmärgipärane     — kas see mõõdab tulemust või mitme sammu kaugust asendajat?
  Asjakohane         — kas see kuulub inimestele, kes saavad seda tegelikult mõjutada?
  Tasakaalustatud    — kas sellega on paaris vastumõõdik, mis manipuleerimise tabab?
  Töökindel          — kas see peab auditile vastu või on see enda raporteeritud ja kontrollimatu?
  Integreeritud      — kas see sobib laiema kogumiga või töötab mõne teise KPI vastu?
  Kulutõhus          — kas selle kogumine maksab rohkem kui otsus, mida see toetab?

Juhtivate ja järelnäitajate jaotus:
  Juhtiv näitaja  → ennustab tulevast tulemust, kuid on sageli manipuleeritav (nt kõned vastatud <60 s)
  Järelnäitaja    → kinnitab, et tulemus saabus, kuid jõuab juhtimiseks liiga hilja (nt iga-aastane
                    rahuloluküsitlus)
  Kaitstav KPI-kogum paneb iga eesmärgi kohta paari vähemalt ühe kummastki.
```

## Läbitöötatud näide

**Kiirabitrust**: trust raporteerib A-kategooria (eluohtlik) reageerimisaja KPI-d „75 % kõnedest vastatud 8 minuti jooksul“. Ühes kvartalis tuleb 6000 A-kategooria kõnet; 4500-le reageeritakse 8 minuti jooksul, mis annab 75,0 % — näiliselt eesmärgil.

```
Pealkirja-KPI = 4500 / 6000 × 100 = 75,0 %  (täidab 75 % lävendi)
```

Kuid Goodharti audit lisab vastumõõdiku: aeglaseima 10 % kõnede keskmine reageerimisaeg.

```
Aeglaseima detsiili keskmine reageerimisaeg = 34 minutit (kaks aastat varem 19 minutit)
```

Trust saavutab eesmärgi, samal ajal kui saba — kõned, mis on ebatäiusliku triaaži korral kõige tõenäolisemalt tõeliselt eluohtlikud — on muutunud palju halvemaks, sest meeskonnad suunatakse 8 minuti järsaku lähedal olevatele kõnedele, mitte kliinilise kiireloomulisuse järgi. Üksik KPI rääkis vale lugu; paaris KPI rääkis tõese.

## Seos tarkvaraarendusega

Valitsusele tulemustöölaudu ehitavad insenerid kujundavad funktsionaalselt organisatsiooni stiimulite API-t. Praktilised järeldused: instrumenteerige *nimetajat* sama rangelt kui lugejat (palja protsendina raporteeritud KPI kutsub esile nimetajaga manipuleerimise — vt [kulu tehingu kohta](../kulu-tehingu-kohta/) sama lõksu kohta digiteenustes); ehitage vastumõõdikud samasse töölauda, mitte eraldi aruandesse, mida keegi ei loe, et manipuleerimine oleks otsuse hetkel nähtav; ja versioonige KPI definitsiooni, sest vaikne ümberdefineerimine (selle muutmine, mis loeb „kõneks“, „juhtumiks“ või „lõpetamiseks“) on funktsionaalselt samaväärne eesmärgi muutmisega seda välja kuulutamata. [Avaliku väärtuse tulemuskaart](../avaliku-väärtuse-tulemuskaart/) on üks struktureeritud viis takistada üksiku KPI eraldi lugemist, ja [tulemuspõhine vastutus](../tulemuspõhine-vastutus/) on distsipliin valida elanikkonna tasandi KPI-sid, mida üks meeskond ei saa ühepoolselt moonutada.

## Lõksud

- **Kergesti kogutava mõõdiku valimine tähendusliku asemel**: kõnele vastamise aega on lihtne logida; seda, kas kõne lahendas kodaniku probleemi, mitte — kuid ainult teine on tulemus. Seiske vastu kiusatusele võtta vaikimisi see, mida süsteem juba väljastab.
- **Vastumõõdiku puudumine**: iga raha või mainega seotud KPI-ga manipuleeritakse äärealadel; tarnige see enne avaldamist koos paarismõõdikuga, mis tabab tõenäolise manipuleerimisviisi.
- **Mõõdiku ümberdefineerimine ilma muudatuslogita**: „vastuvõetud kõnede“ vahetamine „vastatud kõnede“ vastu, et trendi meelitada, hävitab aegrea usaldusväärsuse hetkel, mil see avastatakse — avaldage numbrite kõrval alati definitsioonide muudatuslogi.
- **Tegevuse ja tulemuse segiajamine**: läbiviidud inspektsioonide loendamine on väljund; nõuetega vastavusse viidud ettevõtete loendamine on tulemusele lähemal (vt [tulemused versus väljundid](../tulemused-versus-väljundid/)).

## Allikad

- National Audit Office, "Choosing the Right FABRIC: A Framework for Performance Information."
  <https://www.nao.org.uk/>
- Marilyn Strathern, "'Improving Ratings': Audit in the British University System," *Social Anthropology*, 1997 (Goodharti seaduse levinult tsiteeritud sõnastus).
- National Audit Office, uurimised NHS-i kiirabiteenuse tulemuste aruandluse kohta.
  <https://www.nao.org.uk/>
