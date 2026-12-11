# Kanalivahetuse säästud

Kanalivahetuse säästud on prognoositud kulude vähenemine, kui tehingute maht viiakse kallitest kanalitest — telefon, teeninduslett, paberpost — odavasse digitaalsesse iseteenindusse. See on „vaikimisi digitaalse“ põhimõtte finantsmootor ja ühtlasi äriloogika rida, mis on kõige tõenäolisemalt vale, sest selle aluseks olev eeldus — et digitaalse kasutuse kasvades vähenevad füüsilised kanalid — peab paika ainult mõnikord.

## Miks see on oluline

Aritmeetika paistab vaieldamatu, kui kasutada Digital Efficiency Reporti [kulu tehingu kohta](../kulu-tehingu-kohta/) arve: viige miljon tehingut £8,62 maksvast teeninduskülastusest £0,15 maksvasse digitaalsesse tehingusse ja sääst on üle £8 miljoni. Sääst muutub aga ümberpaigutamiseks vabanevaks rahaks ainult siis, kui kahaneva kanali *püsivõimekus* päriselt lõpetatakse — kõnekeskuse töökohad, teenindusleti töötajad, telefonilepingu minutid —, ja kohalike omavalitsuste digiprogrammid on korduvalt leidnud, et kontaktide koguhulk ei vähene digitaalse kasutuse kasvuga samas tempos. Kohalike omavalitsuste digipöörde programmide ning selliste organisatsioonide nagu Socitm ja Local Government Association uuringud on dokumenteerinud korduvat mustrit: digikanalid toovad tõeliselt uusi kontakte (kodanikud, kes poleks helistanud ega kohale tulnud, teevad seda nüüd, sest see on lihtsam), ja märkimisväärne osa „digitaalsetest“ tehingutest katkeb poolel teel ning toob niikuinii kaasa telefonikõne. Nii väheneb telefonimaht palju vähem, kui digitaalse kasutuse protsent viitaks, ja mõnikord ei vähene see absoluutarvudes üldse, isegi kui selle *osakaal* kõigist kontaktidest langeb.

## Arvutus

```
Kanalivahetuse brutosääst = ümber viidud maht × (vana_kanali_kulu − digitaalne_kulu)

Neto (realiseeritud) sääst = brutosääst
                       − lihtsama kanali tekitatud uus/varinõudlus
                       − ebaõnnestumisnõudluse kulu (digitaalsed nurjumised,
                         mis toovad ikkagi kaasa telefonikõne või letikülastuse)
                       − lõpetamata püsivõimekuse kulu (kõnekeskus
                         saab töötajaid vähendada ainult diskreetsete
                         sammudena; 15 % mahu langus lubab harva
                         vähendada 15 % töötajaid)

Realiseerimislävi: sääste saab arvele võtta alles siis, kui maht langeb
alla taseme, mida vana kanal suudab teenindada oma järgmise väiksema
diskreetse võimekusastmega (nt ühe täisvahetuse, ühe täisleti,
ühe lepingulise töötajate astme vähenemine)
```

## Läbitöötatud näide

**Krahvkonna nõukogu puudega inimese parkimiskaardi (blue badge) pikendamise teenus**: 60 000 pikendust aastas, varem 100 % telefoni või paberi teel hinnaga £6,40 tehingu kohta. Käivitatakse uus digiteenus, mille digitaalne kasutus jõuab aastaga 65 %-ni, hinnaga £0,30 digitaalse tehingu kohta.

```
Naiivne (bruto) säästuarvutus:
  39 000 ümber viidud × (£6,40 − £0,30) = £237 900 aastas

Mis tegelikult juhtus nõukogu kõnekeskuse andmete järgi:
  Telefonimaht langes 60 000-lt aastas 46 000-le aastas (−23 %, mitte −65 %)
  sest: 9000 digitaalset teekonda nurjus ja tõi kaasa järelkõne
        (ebaõnnestumisnõudluse leke), ja 4000 inimest, kes varem
        üldse ei pikendanud, teevad seda nüüd, sest leidsid, et
        veebis on see lihtne (varinõudlus — tõeline ligipääsu
        paranemine, kuid mitte sääst)

  Kõnekeskus on komplekteeritud 8000 kõne kaupa täistööajaga töötaja kohta;
  14 000 kõne langus (60 000 → 46 000) vabastab 1,75 täistööajaga
  töötajat, praktikas allapoole ümardatuna 1 tegelikult ümber
  paigutatud töötaja = £34 000 aastas

Realiseeritud sääst = £34 000 aastas pluss 39 000 tehingu pealt välditud
  digikanali ehitus- ja käituskulu ≈ £34 000 + (39 000 × £0,30
  juba arvestatud digitaalset kulu) — murdosa £237 900 pealkirjanumbrist,
  ehkki teenus on kasutajatele endiselt üheselt parem.
```

## Seos tarkvaraarendusega

Inseneride õppetund on see, et kanalivahetuse säästud realiseeruvad *operatiivsete* otsustega (töögraafikud, lõpetamine, lepingute ümberläbirääkimine), mitte tarkvara tarnimisega. Meeskond võib täita iga [digitaalse teenusestandardi](../digitaalne-teenusestandard/) punkti ja ikkagi anda null netosäästu, kui keegi ei lõpeta vana kanali püsivõimekust. Ebaõnnestumisnõudluse mõõtmine (kus digitaalsel teekonnal kasutajad loobuvad ja mida nad seejärel teevad) on lahendatav lehtri analüüsi probleem ja kõige suurema mõjuga asi, mida inseneride meeskond saab säästuargumendi kaitseks teha. See on ka otsene seos teemaga [kulu tehingu kohta](../kulu-tehingu-kohta/), mida ebaõnnestumisnõudlus vaikselt paisutab. Vt [kasu realiseerimine](../kasu-realiseerimine/) laiema distsipliini kohta, mis kontrollib, kas äriloogika säästud päriselt saabuvad, ja [digitaalne kaasatus](../digitaalne-kaasatus/) selle kohta, miks füüsilist kanalit tavaliselt ei saa ega tohigi täielikult lõpetada.

## Lõksud

- **Kanalite 1 : 1 asendatavuse eeldamine**: digitaalse kasutuse modelleerimine otse telefoni- või letimahust lahutatavana, eirates kohalike omavalitsuste kanalivahetuse uuringutes dokumenteeritud varinõudlust ja ebaõnnestumisnõudluse leket.
- **Brutosäästude arvele võtmine enne lõpetamist**: säästu arvestamine äriloogikas sel aastal, mil kasutus kasvab, mitte sel aastal (kui üldse), mil vana kanali võimekust päriselt vähendatakse.
- **Personalikulude astmelisuse eiramine**: 20 % mahu langus tähendab harva 20 % kulude langust, sest kõnekeskused ja teenindusletid on komplekteeritud diskreetsete astmetena, mitte pidevalt.
- **Varinõudluse käsitlemine raiskamisena**: uued kontaktid varem välja jäetud või eemale peletatud kasutajatelt on tõeline [avaliku väärtuse](../avalik-väärtus/) kasv, mitte modelleerimisviga — see tuleks raporteerida ligipääsu tulemusena, mitte müra pähe maha arvata.

## Allikad

- Cabinet Office, Digital Efficiency Report (2012). <https://www.gov.uk/government/publications/digital-efficiency-report/digital-efficiency-report>
- Local Government Association, digital transformation and channel shift resources. <https://www.local.gov.uk/our-support/efficiency-and-income-generation/digital-transformation>
- Socitm, local public services digital insight research. <https://www.socitm.net/>
