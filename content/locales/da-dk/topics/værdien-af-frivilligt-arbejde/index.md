# Værdien af frivilligt arbejde

Værdien af frivilligt arbejde er det skøn i penge, der tildeles ulønnet arbejdskraft, oftest brugt til at
angive en velgørende organisations reelle økonomiske fodaftryk – dens regnskab plus det arbejde, den ikke
behøvede at betale for – eller til at argumentere for, at en given indsats er mere omkostningseffektiv, end
dens kontante budget alene antyder. To nationale metoder dominerer: USA's skøn fra Independent Sector og
Storbritanniens tilgang fra Office for National Statistics / NCVO, og de prissætter den samme arbejdstime
ganske forskelligt.

## Hvorfor det er vigtigt

Hvert år offentliggør Independent Sector i samarbejde med University of Marylands Do Good Institute en
national timeværdi for frivilligt arbejde, bygget på lønstatistik fra Bureau of Labor Statistics – nærmere
bestemt den gennemsnitlige timeløn for produktionsarbejdere og ikke-ledende medarbejdere på private
lønningslister uden for landbruget plus en justering for personalegoder – og opdelt efter amerikansk
delstat. Den seneste udgivelse satte værdien til **$36,14 pr. time for 2025**, en stigning på 3,9 % i forhold
til året før, med værdier på delstatsniveau fra over $50 i Washington, DC til under $20 i Puerto Rico. I
Storbritannien har Office for National Statistics separat skønnet genanskaffelsesomkostningen ved formelt
frivilligt arbejde til **£14,43 pr. time** (skøn fra 2017), og NCVO's UK Civil Society Almanac 2024 bruger
data om deltagelse i frivilligt arbejde – omkring 14,2 millioner mennesker, der arbejdede formelt frivilligt i
2021–22 – til at skønne sektorens samlede bidrag fra frivilligt arbejde til omkring **£18 mia.**, ca. 0,8 % af
Storbritanniens BNP.

Grunden til, at det betyder noget ud over regnskabsmæssig kosmetik: et program, der i høj grad bygger på
frivillig arbejdskraft, kan se dramatisk billigere ud på et rent kontant grundlag for
[omkostning pr. resultat](../omkostning-pr-resultat/) end et, der bygger på lønnet personale, selv hvor den
reelle ressourceomkostning – hvad det ville koste at erstatte arbejdskraften – er den samme eller højere.
Bevillingsgivere og evaluatorer, der ser bort fra værdien af frivilligt arbejde, undervurderer systematisk
den reelle omkostning ved leverancemodeller med mange frivillige, hvilket forvrænger
produktivitetssammenligninger med modeller med lønnet personale, der leverer det samme resultat.

## Matematikken

```
Værdi af frivillig tid = Bidragede frivillige timer × timesats

Valget af sats har betydning og ændrer svaret:
  - Genanskaffelsesmetoden: lønnen for en lønnet medarbejder, der ville udføre den
    samme opgave (fx en genanskaffelsessats for en uddannet ungdomsmedarbejder,
    ikke en generisk gennemsnitsløn) – mest forsvarlig til opgavespecifik værdisætning
  - Alternativomkostningsmetoden: den frivilliges egen tabte løn – mest
    forsvarlig til at værdisætte det, den frivillige opgav
  - Metoden med nationalt gennemsnit: Independent Sectors eller ONS' ene
    blandede sats – mest forsvarlig til overskriftstal og sammenlignelighed på tværs af sektorer
```

De tre metoder kan afvige med en stor faktor for den samme time (en advokat, der arbejder frivilligt som
bestyrelsesmedlem, har en meget anden alternativomkostning end en sats efter nationalt gennemsnit), så ethvert
rapporteret tal skal angive, hvilken metode der frembragte det.

## Regneeksempel

**Britisk velgørende organisation, metoden med nationalt gennemsnit**: 5.000 frivillige timer på et år,
værdisat til £14,43/time (ONS' skøn over genanskaffelsesomkostningen):

```
Værdi = 5.000 × £14,43 = £72.150
```

Hvis organisationens kontante udgifter det år var £300.000, er dens reelle ressourceomkostning – kontanter
plus frivillig arbejdskraft – £372.150, omkring 24 % højere end det kontante tal alene antyder. En beregning
af omkostning pr. resultat, der kun bruger det kontante tal på £300.000, undervurderer den reelle omkostning
med samme margin.

**Amerikansk velgørende organisation, metoden med nationalt gennemsnit**: 2.000 frivillige timer værdisat
til $36,14/time (Independent Sector, udgivelsen for 2025):

```
Værdi = 2.000 × $36,14 = $72.280
```

**Samme amerikanske organisation, alternativomkostningsmetoden**: hvis de frivillige uforholdsmæssigt ofte
er pensionerede fagfolk, hvis tidligere indtjening i gennemsnit var $60/time, ville værdisætningen efter
alternativomkostning være $120.000 – to tredjedele højere end tallet efter nationalt gennemsnit, hvilket
illustrerer, hvorfor metoden skal angives.

## Sammenhængen med softwareudvikling

Systemer, der logger frivillige timer (værktøjer til vagtplanlægning, platforme til styring af frivillige),
bør registrere timerne på opgave- eller rolleniveau, ikke kun som en sum, så der kan anvendes en
genanskaffelsessats pr. rolle i stedet for én samlet sats efter nationalt gennemsnit på tværs af en blandet
frivillig arbejdsstyrke (en time som bestyrelsesmedlem og en time som vagt er ikke økonomisk ækvivalente). At
gemme den anvendte sats og metode sammen med den beregnede værdi – ikke kun det endelige beløb – lader
rapporteringen længere nede i kæden (årsregnskaber, beregninger af
[socialt afkast af investeringer](../socialt-afkast-af-investeringer/), rapporter til bevillingsgivere)
reproducere eller udfordre tallet senere i stedet for at behandle det som en uigennemsigtig konstant. Se
[omkostning pr. resultat](../omkostning-pr-resultat/) for, hvorfor det at udelade værdien af frivilligt arbejde
systematisk undervurderer den reelle leveranceomkostning.

## Faldgruber

- **At bruge én samlet sats for strukturelt forskellige roller.** En sats efter national gennemsnitsløn
  anvendt på en professionel pro bono-time (juridisk, økonomisk, klinisk) undervurderer den drastisk; match
  satsen med den erstattede rolle, hvor opgaven kræver faglighed.
- **Dobbelttælling mod omkostningen til lønnet personale.** Hvis frivillige erstatter arbejde, der ellers
  ville være lønnet, så sørg for, at værdisætningen lægges oven i de kontante udgifter og ikke oven på et
  allerede oppustet skøn over personalet.
- **At citere en forældet sats uden dato.** Independent Sectors og ONS' satser ændrer sig årligt (eller
  skønnes kun med mellemrum igen, som hos ONS); et udateret tal for frivillig tid i en rapport er næsten
  meningsløst til sammenligning.
- **At behandle værdien af frivilligt arbejde som et aktiv til fundraising.** Det er en
  omkostningsregnskabsmæssig justering til at forstå den reelle ressourceomkostning, ikke nye penge, en
  velgørende organisation kan bruge; at blande de to sammen vildleder en bestyrelse, der læser regnskabet.

## Kilder

- Independent Sector and the Do Good Institute (University of Maryland), "Value of Volunteer Time." <https://www.independentsector.org/value-of-volunteer-time/>
- Independent Sector, Value of Volunteer Time methodology. <https://independentsector.org/research/value-of-volunteer-time-methodology/>
- NCVO, UK Civil Society Almanac 2024. <https://www.ncvo.org.uk/news-and-insights/news-index/uk-civil-society-almanac-2024/>
- Office for National Statistics, volunteering valuation estimate, as cited in NCVO analysis. <https://www.ncvo.org.uk/>
