# Udvikle eller købe i den offentlige sektor

Udvikle eller købe er en struktureret, risikojusteret sammenligning af egenudvikling med indkøb af
kommercielle eller standardiserede løsninger, sammenlignet på tilbagediskonterede
[samlede ejeromkostninger](../samlede-ejeromkostninger-for-offentlig-it/), tid til værdi og risiko. Den
offentlige sektor er strukturelt en købende sektor – Technology Code of Practice opstiller en
formodning til fordel for standard- og cloudløsninger – og alligevel vælger udviklingsteams i
ministerierne stadig at bygge selv, af de samme grunde som udviklere alle andre steder.

## Hvorfor det er vigtigt

Government Digital Service's Technology Code of Practice (<https://www.gov.uk/guidance/the-technology-code-of-practice>) og den tilhørende vejledning i Service Manual om at vælge mellem at udvikle og købe presser ministerierne til at begrunde skræddersyet udvikling op imod en formodning om, at standardfunktionalitet skal købes, ikke bygges, og at kun reelt ny funktionalitet, der adskiller kerneopgaven, berettiger egen kode. HM Treasurys supplerende vejledning om optimismebias til Green Book, baseret på Mott MacDonalds gennemgang fra 2002 af store offentlige indkøb, giver it-projekter det bredeste tillægsinterval af alle de vurderede kategorier: anlægsoverslag anbefales forhøjet med 10 % i den lave ende og med op til 200 % i den høje ende, før de bruges i vurderingen. Det afspejler, hvor groft softwareudvikling historisk er blevet undervurderet i offentlige indkøb. Analysen af udvikle eller købe findes netop for at tvinge den risikojustering frem før godkendelsen i stedet for at lade den dukke op som en anmodning om ekstra midler midt i året.

## Matematikken

```
Sammenlign over samme horisont på 3–5 år, tilbagediskonteret med Green Books
samfundsmæssige diskonteringsrate (se samfundsmæssig diskonteringsrate):

NNV_mulighed = NV(gevinster, forskudt med tid til værdi) − NV(samlede ejeromkostninger)

Risikojusteringer (Green Books mønster for optimismebias):
  udviklingsomkostning × 1,1–3,0  (tillægsinterval for it-projekter, Mott MacDonald)
  udviklingens tid til værdi + 40–60 % (erfaringsbaseret forsinkelse ved idriftsættelse)
  køb: læg i stedet et realistisk integrationstillæg og omkostninger ved kontraktophør til

Beslutningsfaktorer, i den rækkefølge de normalt afgør sagen:
  1. differentiering – er denne funktionalitet selve kerneopgaven eller infrastruktur?
  2. tid til værdi × omkostning ved forsinkelse (se omkostningen ved forsinkelse i offentlige programmer)
  3. risikojusterede samlede ejeromkostninger
```

## Regneeksempel

En kommune har brug for et sagsbehandlingssystem til voksenområdet på det sociale område. Køb: SaaS til £180.000/år, i drift efter 4 måneder. Udvikling: anslået £900.000 plus £150.000/år i vedligeholdelse, i drift efter 14 måneder.

```
Risikojusteret udviklingsomkostning = 900.000 × 1,4 = £1.260.000
Samlede ejeromkostninger over 5 år:
  køb       = 180.000 × 5 = £900.000
  udvikling = 1.260.000 + 150.000 × 5 = £2.010.000

Forsinkelsesleddet: systemet undgår £40.000/måned i dobbelte vurderinger;
udviklingen bliver klar 10 måneder senere end købet.
Omkostning ved forsinkelse = 10 × 40.000 = £400.000

Reel sammenligning: £900.000 (køb) mod £2.010.000 + £400.000 = £2.410.000 (udvikling)
```

Køb vinder med omkring £1,5 mio. over fem år, og den største enkeltpost efter selve udviklingsoverslaget er omkostningen ved forsinkelse, som en ren sammenligning af anlægsudgifter aldrig ville have bragt frem.

## Sammenhængen med softwareudvikling

De discipliner, der kan overføres direkte fra denne analyse til leverancepraksis: **risikojustering ud fra erfaringstal** – Mott MacDonalds tillæg er softwareverdenens udgave af Green Books optimismebias anvendt mekanisk, så teams bør argumentere for undtagelser fra det i stedet for at antage, at netop deres overslag er undtagelsen; **ærlige sammenligningsgrundlag** – alternativet til at udvikle er den bedste tilgængelige købsløsning, ikke "ingenting", hvilket hænger direkte sammen med [alternativomkostninger ved offentlige udgifter](../alternativomkostninger-ved-offentlige-udgifter/); og **ærlig sammenligning af ejeromkostninger** – ethvert udviklingsforslag bør sammenlignes med en købsløsnings fulde [samlede ejeromkostninger](../samlede-ejeromkostninger-for-offentlig-it/), ikke dens listepris. Hvor udvikling reelt vinder, bør [omkostningen ved forsinkelse](../omkostningen-ved-forsinkelse-i-offentlige-programmer/) i den ekstra udviklingstid prissættes eksplicit i business casen og ikke efterlades som en uudtalt antagelse om, at tid ikke betyder noget.

## Faldgruber

- **At sammenligne leverandørens listepris med et udviklingsoverslag uden risikojustering**: det smigrer udvikling dobbelt, én gang på omkostning og én gang på tidsplan.
- **Interne arbejdstimer prissat til nul**: offentligt ansatte udvikleres tid behandles som "gratis", fordi den allerede ligger i ministeriets lønbudget, hvilket skjuler dens reelle alternativomkostning i forhold til andet arbejde, teamet kunne lave.
- **Uprissat fastlåsning i begge retninger**: omkostninger ved at forlade en leverandør og flytte data er reelle, men det er en skræddersyet løsnings sårbarhed over for nøglepersoner også, og dens afhængighed af at fastholde et lille internt team, der er svært at erstatte, i hele levetiden.
- **Differentiering påstået for infrastruktur**: "det her er kernen for os" sagt om integrationsmiddleware eller et dokumentlager – test det ved at spørge, om en borger eller sagsbehandler nogensinde ville opdage, hvilken løsning der kører nedenunder.

## Kilder

- Central Digital and Data Office, Technology Code of Practice. <https://www.gov.uk/guidance/the-technology-code-of-practice>
- GOV.UK Service Manual, deciding whether to build or buy technology. <https://www.gov.uk/service-manual>
- HM Treasury, Green Book supplementary guidance on optimism bias. <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government/the-green-book-2020>
