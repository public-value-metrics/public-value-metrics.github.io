# Resultater versus output

Et output er det direkte, tællelige produkt af en aktivitet – det findes, i det øjeblik leveringen sker,
uanset hvilken virkning det har. Et resultat er den forandring, der følger for de mennesker, det sted
eller det system, det drejer sig om. "500 personer deltog i en workshop om jobsøgning" er et output: det
er sandt, selv om ingen af dem finder arbejde. "500 personers beskæftigelsesmuligheder blev bedre" er en
påstand om et resultat, og den kræver evidens for forandring, ikke blot for fremmøde – den sammenblanding,
der giver flere vildledende tilskudsrapporter end næsten nogen anden målefejl i sektoren.

## Hvorfor det er vigtigt

HM Treasurys Magenta Book og bevillingsgivere som National Lottery Community Fund kræver begge
resultatrapportering, netop fordi output er det, programmer rapporterer som standard: de er billige at
tælle, altid tilgængelige og ser altid positive ud. Et optalt output kan bogstaveligt talt aldrig falde,
fordi programmet fejler – flere leverede sessioner er altid "mere", mens et resultat kan afsløre, at et
program ikke virker. National Audit Office har gentagne gange kritiseret offentlige programmer for at
rapportere aktivitetsniveauer, som om de var evidens for succes; et softwaresystem, der kun gør det let at
rapportere output, forstærker det som standard, fordi output ikke kræver opfølgende dataindsamling, mens
resultater gør.

## Matematikken

Der findes ingen formel, men der findes en pålidelig test til at klassificere et mål:

```
Outputtest:   kan det tælles ved leveringen og er sandt, selv om modtageren ikke påvirkes?
Resultattest: kræver det en sammenligning før/efter eller med/uden for at give mening?

Hvis et tal kan være sandt, uden at nogen har haft gavn af noget, er det et output.
```

Det indgår i den bredere kæde i [logikmodellen](../logikmodel/) og afhænger af de resultatforbindelser,
der er defineret i en [forandringsteori](../forandringsteori/); at omsætte et resultat til penge sker med
metoderne i [socialt afkast af investeringer](../socialt-afkast-af-investeringer/).

## Regneeksempel

**Kommune (beskæftigelsesstøtte)**: output – 500 personer deltog i workshops om jobsøgning. Resultat – ved
opfølgningen efter 12 måneder er 140 af de 500 (28 %) i varig beskæftigelse (6+ måneder). En
sammenligningsgruppe med lignende egenskaber, men uden adgang til programmet, har en baseline for
beskæftigelse på 15 % i samme periode. Nettoløft i resultatet: 28 % − 15 % = 13 procentpoint, så anslået
500 × 0,13 = 65 flere personer er i arbejde, som ellers ikke ville have været det – det resultat, der kan
tilskrives programmet, og som adskiller sig fra både fremmødetallet på 500 og det rå antal på 140 i
beskæftigelse.

**Velgørende organisation (læsefærdigheder)**: output – 1.200 læsesessioner leveret til 300 børn.
Resultat – den gennemsnitlige læsealder steg med 8 måneder over en periode på 6 måneder mod en forventet
naturlig fremgang på 6 måneder. Nettogevinst i resultat: 8 − 6 = 2 måneders ekstra forbedring i
læsealder pr. barn, der kan tilskrives programmet, ikke hele tallet på 8 måneder.

## Sammenhængen med softwareudvikling

Hændelseslogs og transaktionssystemer instrumenterer output næsten automatisk – sidevisninger,
sessioner, lukkede sager, bookede aftaler – fordi de genereres af, at systemet gør sit arbejde. Resultater
kræver en datamodel, der registrerer den samme person på et senere tidspunkt op mod en baseline eller
sammenligning, og den skal designes bevidst ind: opfølgende spørgeskemaer, sammenkædede administrative
registre eller en sammenligningsgruppe. Et rapporteringsværktøj, der kun understøtter det første, vil i
stilhed styre en organisation hen mod rapportering af kun output, uanset hvad bevillingsgiveren bad om.
Se [logikmodel](../logikmodel/) for, hvor resultaterne står i ansvarskæden,
[omkostning pr. resultat](../omkostning-pr-resultat/) for at omsætte denne skelnen til et mål for
enhedsomkostning og [nøgletal i den offentlige sektor](../nøgletal-i-den-offentlige-sektor/) for det bredere mønster i
valget af mål.

## Faldgruber

- **At rapportere output, som om de var resultater.** "500 personer deltog" antyder gavn uden at påvise
  den; mærk udtrykkeligt fremmøde som et output.
- **Ingen baseline eller sammenligningsgruppe.** Et resultattal uden kontrafaktisk scenarie – se
  [kontrafaktisk analyse](../kontrafaktisk-analyse/) – kan ikke adskille programmets effekt fra det, der
  ville være sket alligevel.
- **At optimere efter det finansierede mål.** Når finansieringen er knyttet til mængden af output,
  maksimerer leveranceteams rationelt fremmødet frem for varig forandring – en fejl efter Goodharts lov.
- **Resultatvask.** At omdøbe et outputmål med resultatklingende sprog ("engagementsresultater: 500
  deltagere") uden nogen opfølgende måling bag.

## Kilder

- HM Treasury, Magenta Book (2020). <https://www.gov.uk/government/publications/the-magenta-book>
- National Lottery Community Fund, outcomes reporting guidance. <https://www.tnlcommunityfund.org.uk/>
- National Audit Office, value-for-money report methodology. <https://www.nao.org.uk/>
