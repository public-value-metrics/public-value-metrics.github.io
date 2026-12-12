# Fortrængning og tilskrivning

Fortrængning opstår, når et programs tilsyneladende gevinst opnås ved at tage aktivitet eller gevinst fra
et andet sted i stedet for at skabe noget nyt – din gevinst er en andens tab. Tilskrivning er det
beslægtede spørgsmål om, hvor meget af et observeret resultat din indsats reelt kan tage æren for, når
andre aktører og faktorer også har bidraget. Begge er standardkorrektioner i britisk offentlig
evalueringsvejledning ved siden af dødvægt og lækage, og begge springes rutinemæssigt over i påstande om
effekt, der ser langt stærkere ud, end de er.

## Hvorfor det er vigtigt

En kommunes tilskudsordning for erhverv, der hjælper 50 butikker med at flytte ind i et
byfornyelsesområde, kan rapportere "50 virksomheder støttet, 200 job skabt" – men hvis virksomhederne
blot er flyttet fra en nabohandelsgade i stedet for at vokse, er jobbene fortrængt, ikke skabt, og
nettoeffekten for hele kommunen (eller regionen) kan være tæt på nul. HM Treasurys Magenta Book og den
mangeårige Additionality Guide behandler fortrængning som et påkrævet fradrag, netop fordi lokale
succeshistorier er almindelige, selv når de ikke giver nogen national eller regional nettogevinst –
værdien er blot flyttet, ofte til ulempe for det område eller de aktører, der mistede den.
Evalueringsvejledningen for strukturfondene (brugt til de tidligere programmer under EU's Regionaludviklingsfond
og deres nationale efterfølgere som UK Shared Prosperity Fund) formaliserer dette på tre geografiske
niveauer: lokal fortrængning (inden for en by), regional fortrængning (inden for en region) og national
fortrængning (i hele Storbritannien), fordi en indsats kan være additionel på ét niveau og ren
fortrængning på et bredere – et beskæftigelsesprogram, der trækker arbejdskraft fra en naboby, er
neutralt nationalt, selv om det ligner en lokal succes.

Tilskrivning er søsterproblemet i levering med mange partnere, som i dag er normen i den sociale sektor
og i offentlige tjenester på tværs af myndigheder. Når tre organisationer i fællesskab leverer en
indsats for at forebygge hjemløshed, kan hver organisations årsberetning hver for sig tage æren for den
samme nedgang i gadehjemløshed – lagt sammen på tværs af rapporterne kan den påståede effekt overstige
den observerede ændring i virkeligheden, nogle gange flere gange. Magenta Books vejledning om
bidragsanalyse findes netop fordi randomiseret tilskrivning til én aktør ofte er umulig i levering på
tværs af myndigheder, og det ærlige svar er ofte "vi bidrog til dette resultat" snarere end "vi
forårsagede dette resultat".

## Matematikken

Fortrængning som en del af standardrækkefølgen for nettoeffekt (se
[additionalitet og dødvægt](../additionalitet-og-dødvægt/) for hele kæden):

```
Additionel nettoeffekt = Bruttoresultat − Dødvægt − Fortrængning − Lækage, × Multiplikator

Fortrængningsandel = gevinst/aktivitet flyttet fra et andet sted
                     / samlet observeret bruttogevinst/-aktivitet
```

Tilskrivning, hvor flere aktører bidrager til ét resultat, udtrykkes typisk som en bidragsandel snarere
end en præcis procentsats, fordi den sjældent kan måles lige så stringent som fortrængning:

```
Tilskrivbar andel ≈ f(styrken af årsagsbidraget, andre aktørers bidrag,
                      eksterne/kontekstuelle faktorer)

Den påståede effekt må aldrig overstige:
  Σ (hver partners tilskrivbare andel) ≤ 100 % af det samlede observerede resultat
```

## Regneeksempel

**Byfornyelsestilskud**: en kommunes tilskudsordning for handelsgader rapporterer 200 nye job i
detailhandlen i det støttede område. Opfølgende undersøgelser viser, at 60 af jobbene kom fra
virksomheder, der flyttede fra en nabohandelsgade uden støtte i samme kommune, og yderligere 30 kom fra
landsdækkende kæder, der åbnede filialer, som ville være åbnet et sted i regionen uanset tilskuddet.

```
Påståede bruttojob = 200
Lokal fortrængning = 60 (flyttet inden for kommunen)
Regional fortrængning = 30 (ville være åbnet i regionen alligevel)

Additionelle nettojob (kommunalt niveau) = 200 − 60 = 140
Additionelle nettojob (regionalt niveau) = 200 − 60 − 30 = 110
```

Den ærlige overskrift afhænger af, hvilket geografisk niveau bevillingsgiveren interesserer sig for – en
business case til finansministeriet, der vurderes på nationalt eller regionalt niveau, bør bruge 110,
ikke det kommunale tal 140 og slet ikke det rå tal 200.

**Indsats mod hjemløshed på tværs af myndigheder**: tre partnere (en kommune, en
boligorganisation og en sundhedsenhed) leverer i fællesskab en indsats for at mindske
gadehjemløshed. Gadehjemløsheden i området faldt med 30 personer i løbet af året. Hver organisations
egen årsberetning påstår "vi mindskede gadehjemløsheden med 30" – lagt sammen påstår de tre rapporter,
at 90 personer har fået hjælp, tre gange den faktiske nedgang. En bidragsanalyse, der tildeler hver
partner en andel (fx 40 % til kommunen, 35 % til boligorganisationen og 25 % til sundhedsenheden ud fra
dokumenteret rolle og uafhængig vurdering), ville rapportere henholdsvis 12, 10,5 og 7,5, hvilket korrekt
summerer til de observerede 30.

## Sammenhængen med softwareudvikling

Fortrængning og tilskrivning former, hvordan systemer til effektopfølgning og resultatrapportering bør
designes til levering på flere steder eller med flere partnere:

- Geografisk og organisatorisk afgrænsning bør være eksplicitte førsteklasses felter i ethvert
  effektdashboard – et tal rapporteret "for kommunen" og det samme tal rapporteret "for regionen" er
  forskellige tal, og et system, der blander dem sammen, vil give tal, der ikke kan afstemmes på
  porteføljeniveau.
- Hvor flere partnere leverer i fællesskab, bør et resultatsystem registrere bidragsandele (eller som
  minimum markere fælles tilskrivning) i stedet for at lade hver partners rapporteringsmodul
  uafhængigt gøre krav på 100 % af et fælles resultat – ellers vil sammentællinger på porteføljeniveau
  overdrive den samlede effekt, nogle gange voldsomt.
- Det hænger sammen med [socialt afkast af investeringer](../socialt-afkast-af-investeringer/) og
  [resultatrapportering for tilskud](../resultatrapportering-for-tilskud/): en SROI- eller IRIS+-beregning, der
  ignorerer fortrængning eller tilskriver fælles resultater for meget, giver et oppustet forholdstal,
  der ikke holder ved revision eller gentagelse.

## Faldgruber

- **At rapportere lokal succes uden at tjekke bredere fortrængning.** Et program kan se meget
  succesfuldt ud på det mindste rapporteringsniveau og samtidig være neutralt eller endda negativt på et
  bredere; angiv altid, hvilket geografisk niveau nettotallet gælder for.
- **At lade alle partnere i en fælles indsats tage hele æren.** Medmindre bidragsandelene er aftalt og
  dokumenteret, vil samlet rapportering på tværs af partnere overdrive den samlede effekt – tjek, at
  partnernes påstande tilsammen ikke overstiger det observerede samlede tal.
- **At behandle tilskrivning som en præcis procentsats, når den i virkeligheden er en vurdering.**
  Bidragsanalyse giver, i modsætning til et randomiseret kontrafaktisk scenarie, et forsvarligt skøn,
  ikke en målt kendsgerning; præsentér det med passende usikkerhed i stedet for falsk præcision.
- **At overse fortrængning i markedsrettede indsatser.** Erhvervsstøtte, beskæftigelsesordninger og
  stedbaseret byfornyelse er de klassiske kategorier med stor fortrængning; behandl tjek for
  fortrængning som obligatoriske for dem, ikke valgfrie.

## Kilder

- HM Treasury, "The Magenta Book: Central Government Guidance on Evaluation" (2020), including
  guidance on contribution analysis. <https://www.gov.uk/government/publications/the-magenta-book>
- HM Treasury / Department for Business, Innovation and Skills, "Additionality Guide: A Standard
  Approach to Assessing the Additional Impact of Interventions" (3. udgave).
- Europa-Kommissionen, "Evalsed: The Resource for the Evaluation of Socio-Economic Development" –
  vejledning om fortrængning på lokalt, regionalt og nationalt niveau.
- Mayne J. "Contribution Analysis: An Approach to Exploring Cause and Effect." ILAC Brief No. 16,
  2008.
