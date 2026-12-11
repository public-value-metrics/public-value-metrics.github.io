# Toetuste tulemuste aruandlus (IRIS+)

Toetuste tulemuste aruandlus on tava, mille kohaselt toetuse saajad raporteerivad rahastajatele standardiseeritud, võrreldavaid tulemusmõõdikuid — vastupidiselt sellele, et iga rahastaja leiutab oma eritellimusel aruandlusvormi. IRIS+, mida haldab Global Impact Investing Network (GIIN), on enim kasutusele võetud selline standard: eelnevalt määratletud sotsiaalsete, keskkonnaalaste ja finantsiliste tulemuslikkuse mõõdikute kataloog, mille kasutamist mõjuinvestorid ja üha sagedamini ka toetusi andvad sihtasutused toetuse saajatelt nõuavad või soovitavad.

## Miks see on oluline

Enne standardiseeritud aruandlust küsis iga sihtasutus toetuse saajatelt erinevat näitajate kogumit erinevas vormingus, ja kümne rahastajaga keskmise suurusega heategevusorganisatsioon võis kattuva töö kohta pidada kümmet paralleelset aruandlusprotsessi — hästi dokumenteeritud aruandluskoormuse põhjus, mille vähendamiseks toetuste tulemuste standardiseerimine olemas ongi. IRIS+ lahendab selle, andes rahastajatele ja toetuse saajatele ühise sõnavara: teemade kaupa rühmitatud põhimõõdikute kogumid (Core Metrics Sets) (nt taskukohane eluase, puhta energia kättesaadavus, finantskaasatus), kus iga mõõdik on määratletud piisavalt täpselt, et „loodud töökohad“ või „teenindatud leibkonnad“ tähendaks sama, ükskõik kes seda raporteerib, ja mis on seotud ÜRO säästva arengu eesmärkidega, nii et rahastaja saab toetuse saajate tasandi andmed koondada portfelli tasandi SDG-narratiiviks. GIIN teatab, et IRIS-e mõõdikuid kasutab ligikaudu pool mõjuinvestoritest ning valdav enamik valdkonnas tegutsevatest fondijuhtidest, pankadest ja arengu finantseerimise asutustest.

Standardiseerimine on kõige olulisem seal, kus see puutub kokku teemaga [tulemused versus väljundid](../tulemused-versus-väljundid/): IRIS+ suunab aruandlust määratletud tulemus- ja mõjumõõdikute poole, mitte selle poole, mida toetuse saaja olemasolev juhtumihaldussüsteem juhtumisi logib, ja see on täpselt see lõhe, mida kirjeldab [kulu tulemuse kohta](../kulu-tulemuse-kohta/) versus [kulu abisaaja kohta](../kulu-abisaaja-kohta/).

## Arvutus

Toetuste tulemuste aruandlus on raamistik ja protsess, mitte valem:

```
1. Rahastaja valib toetuse teemaga seotud põhimõõdikute kogumi
   (nt IRIS+ „Financial Inclusion“ või „Sustainable Agriculture“)
2. Igal mõõdikul on GIIN-i avaldatud fikseeritud määratlus, ühik ja
   arvutusmeetod — mitte iga rahastaja jaoks eraldi leiutatud
3. Toetuse saaja raporteerib samade mõõdikumääratluste järgi kõigile
   sama standardit kasutavatele rahastajatele, vähendades topeltaruandlust
4. Rahastaja koondab toetuse saajate tasandi mõõdikud portfelli tasandi
   aruandluseks, mis on võrreldav aastast aastasse ja sama mõõdikut
   kasutavate toetuse saajate vahel
```

Tõhususe kasv on kombinatoorne: N rahastaja × M toetuse saaja viimine ühisele sõnavarale muudab N × M eritellimusel aruandlussuhet ligikaudu N + M vastavuseks ühe standardiga.

## Läbitöötatud näide

**Kolme rahastajaga toetuse saaja enne standardiseerimist**: raporteerib rahastajale 1 „teenindatud inimesed“ peaarvu määratluse järgi, rahastajale 2 „jõutud abisaajad“ leibkonna määratluse järgi ja rahastajale 3 „mõjutatud isikud“ teenusepisoodi määratluse järgi (nii et kaks korda külastanud inimene loetakse kaks korda). Kolm aruannet, kolm numbrit, mitte ükski võrreldav ja mitte ükski võrreldav teise toetuse saaja numbritega isegi sama rahastaja portfelli sees.

**Sama toetuse saaja IRIS+ alusel**: raporteerib määratletud IRIS+ jõutud isikute mõõdiku järgi koos asjakohase põhimõõdikute kogumi määratletud tulemusmõõdikuga, kasutades mõlema puhul GIIN-i avaldatud arvutusmetoodikat. Kõik kolm rahastajat saavad nüüd sama numbri, mis on arvutatud samal viisil, ja saavad võrrelda selle toetuse saaja kulu IRIS+ määratletud ühiku kohta teiste oma portfelli toetuse saajatega identse mõõdiku abil — aruandlustaristu mastaabis samaväärne ühise [ühikukulude andmebaasi](../ühikukulude-andmebaasid/) olemasoluga.

## Seos tarkvaraarendusega

Toetuste haldamise platvormid peaksid käsitlema IRIS+ mõõdikute identifikaatoreid võõrvõtmena, mitte vabatekstina: avaldatud mõõdikukoodi salvestamine toetuse saaja raporteeritud väärtuse kõrvale (mitte kohalikult leiutatud väli nimega „abisaajad“) teeb rahastajate- ja portfellideülese koondamise hiljem võimalikuks ilma andmepuhastusprojektita. Kui platvorm peab toetama rahastajaid, kes pole IRIS+-i kasutusele võtnud, on pragmaatiline lahendus lasta kohalikul mõõdikul vastendada lähima IRIS+ määratlusega, selle asemel et sundida kõiki rahastajaid kohe standardile — võrreldavus paraneb järk-järgult, kui üha suurem osa graafist vastendub jagatud identifikaatoritega. Vt sõsarteemat [kulu tulemuse kohta](../kulu-tulemuse-kohta/) selle kohta, mida raporteeritud numbritega pärast kogumist arvutada tuleks.

## Lõksud

- **IRIS+ kasutuselevõtu käsitlemine automaatse võrreldavusena.** Kaks toetuse saajat võivad mõlemad raporteerida sama IRIS+ mõõdiku järgi ja ikkagi mitte olla võrreldavad, kui nende aluseks olevate andmete kvaliteet või kontrafaktuaalsed eeldused erinevad; standard fikseerib määratlused, mitte mõõtmise ranguse.
- **Rahastaja leiutatud „IRIS-iga joondatud“ mõõdikud.** Mõõdik, mis on vaid inspireeritud IRIS+ sõnastusest, kuid ei ole tegelik avaldatud määratlus, toob tagasi killustatuse, mille lahendamiseks standard olemas on.
- **Ülevalikust tingitud aruandlusväsimus.** Kui toetuse saajalt nõutakse raporteerimist kogu põhimõõdikute kogumi järgi, kuigi otsuste jaoks on olulised vaid kaks või kolm mõõdikut, taastatakse koormuse probleem standardiseeritud ümbrises.
- **Tulemusmõõdiku täielik puudumine.** IRIS+ sisaldab palju puhtaid väljundmõõdikuid (nt teenindatud inimeste arv); ainult nende valimine ilma ühegi tulemustaseme mõõdikuta annab tulemusaruandluse sildi all [kulu abisaaja kohta](../kulu-abisaaja-kohta/) kujuga aruandluse.

## Allikad

- GIIN, IRIS+ system. <https://iris.thegiin.org/>
- GIIN, IRIS+ Catalog of Metrics. <https://iris.thegiin.org/metrics/>
- GIIN, About IRIS+. <https://iris.thegiin.org/about/>
