# Donorers afkast af investeringen

En donors afkast af investeringen er det, som netop denne donors pund faktisk køber i resultater – ikke
den velgørende organisations driftsnøgletal og ikke organisationens eget afkast af hele sit budget. Det
flytter afkastbegrebet fra organisationens perspektiv (hvor effektivt driver vi os selv) til donorens
perspektiv (hvad ændrer mit marginale bidrag), og de to tal behandles rutinemæssigt, og forkert, som det
samme.

## Hvorfor det er vigtigt

En velgørende organisations eget "afkast", i det omfang udtrykket overhovedet bruges, beskriver som regel
noget i retning af [omkostning pr. modtager](../omkostning-pr-modtager/) eller
[administrationsandel](../velgørende-organisationers-administrationsandel/) – mål for organisatorisk effektivitet. En donors afkast
er et helt andet spørgsmål: når organisationen allerede har andre indtægter, hvad tilføjer *denne* donors
penge så på marginalen? Hvis organisationen ville levere det samme program med eller uden en bestemt gave
på £10.000 – fordi den har rigelige reserver, eller fordi en anden bevillingsgiver ville have dækket hullet
– er donorens afkast af den gave tæt på nul, uanset hvor god organisationens samlede administrationsandel
eller omkostning pr. resultat ser ud.

Det er det samme spørgsmål om additionalitet, der ligger til grund for vurderingen af
[valuta for pengene](../valuta-for-pengene/) i britiske offentlige udgifter og for
[additionalitet og dødvægt](../additionalitet-og-dødvægt/) i programevaluering: skabt værdi kan kun
krediteres en bevillingsgiver, i det omfang den ikke ville være opstået alligevel. Store
donorrådgivningsplatforme og organisationer for effektiv velgørenhed (Giving What We Can, GiveWell)
bygger udtrykkeligt deres anbefalinger op omkring denne skelnen og spørger ikke "er det en god
organisation", men "har organisationen udækket plads til mere finansiering, så min gave er additionel".

## Matematikken

```
Donorens afkast ≠ Organisationens driftseffektivitet

Donorens afkast ≈  (Resultat opnået med gaven) − (Resultat, der ville være
                    opstået uden den, dvs. det kontrafaktiske scenarie)
                  ─────────────────────────────────────────────────
                                  Gavens størrelse

Vigtige input:
  - Plads til mere finansiering (er organisationen begrænset af finansiering på marginalen?)
  - Fungibilitet (ville en anden donor have dækket hullet?)
  - Marginal omkostningseffektivitet ved det konkrete finansieringsniveau (omkostningerne
    stiger ofte, når en indsats skaleres ud over den gruppe, der er lettest at nå)
```

Se [omkostningseffektivitet i effektiv altruisme](../omkostningseffektivitet-i-effektiv-altruisme/) for,
hvordan GiveWell operationaliserer spørgsmålet om "plads til mere finansiering", og
[kontrafaktisk analyse](../kontrafaktisk-analyse/) for den generelle metode.

## Regneeksempel

En donor skal vælge mellem to gaver på £5.000:

- **Organisation C**: har et fuldt finansieret kerneprogram med £2 mio. i reserver og en venteliste af
  bevillingsgivere; de marginale £5.000 lægges sandsynligvis til reserverne eller går til en aktivitet
  med lavere prioritet. Anslået additionelt resultat for donoren: minimalt – pengene ændrer ikke
  åbenlyst, hvad der sker.
- **Organisation D**: et lille, evidensbaseret program, der offentligt har oplyst, at det må afvise 200
  personer i næste kvartal uden yderligere £50.000, og som har rejst £42.000 af dem. De marginale £5.000
  vil meget sandsynligt finansiere reel ekstra levering – fx 20 ekstra betjente personer til
  organisationens egen oplyste omkostning pr. modtager på £250.

Samme gavestørrelse, samme donor, radikalt forskelligt afkast for donoren – ikke fordi organisation C
er en dårligere organisation (den kan samlet set have et bedre tal for omkostning pr. resultat), men
fordi dens marginale finansieringshul allerede er lukket.

## Sammenhængen med softwareudvikling

Donorplatforme og værktøjer til anbefaling af donationer viser alt for ofte kun mål for
organisationernes effektivitet (administrationsandel, omkostning pr. modtager), fordi det er dem, de
velgørende organisationer offentliggør i årsberetninger, og dem, der er lettest at trække ind i en
sammenligningstabel. At repræsentere donorens afkast ordentligt kræver et andet datapunkt, der er
sværere at skaffe: organisationens oplyste aktuelle finansieringshul eller "plads til mere finansiering",
som ændrer sig i løbet af året og sjældent er strukturerede data. Platforme, der vil understøtte reel
tænkning om donorens afkast, har brug for enten et direkte feed fra oplysninger om finansieringshuller
(som GiveWell vedligeholder manuelt for sine anbefalede organisationer) eller en udtrykkelig
ansvarsfraskrivelse om, at en sammenligningstabel viser organisatorisk effektivitet, ikke donorens
additionalitet. Se [administrationsandel](../velgørende-organisationers-administrationsandel/) for det mål, donorens afkast
oftest, og forkert, blandes sammen med.

## Faldgruber

- **At blande organisationens effektivitet sammen med donorens additionalitet.** En veldrevet
  organisation med lav administrationsandel kan stadig have et marginalt donorafkast tæt på nul, hvis
  den ikke er begrænset af finansiering.
- **At overse fungibilitet.** Hvis en stor institutionel bevillingsgiver ville have dækket hullet under
  alle omstændigheder, fortrænger en enkelt donors gave den bevillingsgivers penge i stedet for at
  tilføje ny levering.
- **At antage lineær omkostningseffektivitet ved skalering.** De modtagere, der er billigst at nå,
  betjenes ofte først; den marginale omkostning pr. resultat stiger ofte, når et program udvides, så
  afkastet af det næste pund er ikke det samme som afkastet af det gennemsnitlige pund, der allerede er
  brugt.
- **Intet oplyst finansieringshul.** En organisation eller platform, der ikke kan sige, hvad de næste £X
  ville finansiere, kan ikke understøtte en reel påstand om donorens afkast, kun en om
  gennemsnitsomkostningen.

## Kilder

- Giving What We Can, on funding gaps and cost-effectiveness in donation decisions. <https://www.givingwhatwecan.org/>
- GiveWell, "Our criteria" (plads til mere finansiering som et udtrykkeligt kriterium). <https://www.givewell.org/how-we-work/our-criteria>
- HM Treasury, the Green Book: appraisal and evaluation in central government. <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-governent>
