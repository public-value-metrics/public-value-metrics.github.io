# Velgørende organisationers administrationsandel

Administrationsandelen (overhead ratio) for en velgørende organisation er udgifterne til administration og
indsamling udtrykt som en procentdel af de samlede udgifter. Det er det tal, der oftest efterspørges i
forbindelse med donationer – brugt af donorer, vagthunde og endda nogle bevillingsgivere som en
indikator for effektivitet – og det er samtidig et af de mest grundigt miskrediterede effektivitetsmål i
sektoren. De organisationer, der gjorde det populært, tog offentligt afstand fra det i 2013.

## Hvorfor det er vigtigt

Den 17. juni 2013 offentliggjorde GuideStar, BBB Wise Giving Alliance og Charity Navigator – de tre
største amerikanske organisationer for vurdering af og information om nonprofitorganisationer, hvis egne
vurderinger gennem årene havde været med til at gøre administrationsandelen til et kort udtryk for
kvalitet – et fælles åbent brev til amerikanske donorer, "The Overhead Myth". Brevet slog udtrykkeligt
fast, at administrationsandelen er et dårligt mål for en velgørende organisations præstation, og
opfordrede donorerne til i stedet at se på åbenhed, ledelse og resultater. Det var en direkte
kovending fra netop de institutioner, der i et årti havde bygget donorkulturen op omkring tallet.

Det underliggende problem er strukturelt, ikke kun et spørgsmål om udseende: en lav administrationsandel
kan opnås ved at underinvestere i præcis de ting, der gør en velgørende organisation effektiv – et
ordentligt sagsbehandlingssystem, uddannet personale, monitorering og evaluering – fordi de ofte
bogføres som "administration" frem for "program". En organisation, der udsulter sin back office for at
kunne rapportere 5 % administration, kan være mindre i stand til at skabe resultater end en, der bruger
20 % på en ordentligt bemandet drift. I England og Wales styrer Charity Commissions vejledning til
bestyrelser uden om en enkelt administrationsprocent som effektivitetstest og beder i stedet
bestyrelserne rapportere om, hvad organisationen har opnået i forhold til sine formål – se kravene til
rapportering efter SORP, som er omtalt under [omkostning pr. modtager](../omkostning-pr-modtager/).

## Matematikken

```
Administrationsandel = (Administrationsomkostninger + Indsamlingsomkostninger) / Samlede udgifter

Almindelige varianter:
  Programandel          = Udgifter til programmer (direkte velgørende formål) / Samlede udgifter
                        = 1 − administrationsandel
  Indsamlingseffektivitet = Indsamlingsomkostninger / Indsamlede midler
```

Ingen af disse formler indeholder nogen oplysning om opnåede resultater. En velgørende organisation kan
minimere dem alle og stadig svigte hver eneste modtager; se [omkostning pr. resultat](../omkostning-pr-resultat/)
for det mål, der faktisk forholder sig til, om pengene virkede.

## Regneeksempel

To velgørende organisationer med samme samlede udgifter:

- **Organisation A**: £1.000.000 i samlede udgifter, £80.000 til administration og indsamling →
  administrationsandel 8 %. Den har ingen funktion for monitorering og evaluering, én overbebyrdet
  økonomimedarbejder og intet sagsbehandlingssystem; personaleomsætningen er høj, og der indsamles
  ingen resultatdata.
- **Organisation B**: £1.000.000 i samlede udgifter, £220.000 til administration og indsamling →
  administrationsandel 22 %. Den finansierer et lille evalueringsteam, et sagsbehandlingssystem, der
  registrerer opfølgning på resultater, og ordentlig uddannelse i beskyttelse af sårbare personer.

En donor, der alene sorterer efter administrationsandel, vælger A og fravælger B – det modsatte af, hvad
evidens om [omkostning pr. resultat](../omkostning-pr-resultat/) sandsynligvis ville vise, fordi B er den
eneste af de to, der er i stand til at dokumentere, eller forbedre, sine faktiske resultater.

## Sammenhængen med softwareudvikling

Software til økonomi og tilskudsrapportering i sektoren koder ofte fordelingen mellem administration og
program fast som et kategorifelt på hver omkostningslinje, fordi det er det, tilsynsmyndigheder og nogle
bevillingsgivere stadig kræver i lovpligtige indberetninger. Udviklere, der bygger disse systemer, bør
behandle kravet som en compliance-forpligtelse, ikke som et designsignal om, at administrationsandelen er
det mål, der skal fremhæves på et dashboard. Overalt, hvor den vises, bør den parres med et
resultatbaseret mål, så ingen kan læse administrationsandelen isoleret. Se
[donorers afkast af investeringen](../donorers-afkast-af-investeringen/) for det mål, der bør stå ved siden af
den, og [valuta for pengene](../valuta-for-pengene/) for det tilsvarende argument i den offentlige sektor
imod effektivitetsindikatorer baseret på et enkelt forholdstal.

## Faldgruber

- **At bruge administrationsandelen som frasorteringsgrænse.** At afvise enhver organisation over en
  vilkårlig grænse (fx "højst 15 % administration") straffer systematisk ordentligt bemandede,
  velevaluerede organisationer og belønner underinvestering.
- **At klassificere omkostninger til direkte levering som administration**, eller omvendt –
  regnskabspraksis for, hvad der tæller som "program" og hvad der tæller som "administration", varierer
  så meget mellem organisationer, at tallene ofte ikke engang er sammenlignelige på overfladen.
- **At antage, at lav administration betyder stor effekt.** De to er i bedste fald ukorrelerede; se
  kernepåstanden i brevet om Overhead Myth fra 2013.
- **At overse, at nogle legitime strategier kræver højere administration på kort sigt.** En fase med
  kapacitetsopbygning eller organisationsudvikling hæver bevidst administrationsudgifterne for at
  forbedre leverancen senere.

## Kilder

- GuideStar, BBB Wise Giving Alliance, and Charity Navigator, "The Overhead Myth" open letter, 17 June 2013. <https://learn.guidestar.org/news/news-releases/2013/2013-06-17-overhead-myth>
- Charity Navigator, "Overhead Myth" campaign resources. <https://www.charitynavigator.org/>
- Charity Commission for England and Wales, guidance on charity reporting (SORP). <https://www.gov.uk/government/organizations/charity-commission>
