# Værdien af AI i den offentlige sektor

Værdien af AI i den offentlige sektor er kravet om, at et AI-system i en offentlig tjeneste skal leve op
til samme krav om valuta for pengene og offentlig værdi som enhver anden udgiftsbeslutning – ikke et
lavere krav, fordi teknologien er ny, og ikke et højere, fordi den er frygtet. Det er det spørgsmål, et
leveranceteam skal kunne besvare før, ikke efter, at en AI-funktion sættes i drift: skaber den mere
værdi, end den koster, når kvalitetssikring, tilsyn og risiko er prissat ærligt?

## Hvorfor det er vigtigt

Det britiske Central Digital and Data Office (CDDO) udgav i 2024 sin Generative AI Framework for
Government, som byggede på en foreløbig vejledning fra juni 2023. Rammen er bygget op om ti principper,
der dækker, hvad generativ AI er, dens etiske konsekvenser, værktøjernes sikkerhed, kontrol med
kvaliteten, styring af hele livscyklussen for generativ AI, identifikation af reelle anvendelser,
samarbejde på tværs af ministerier, åbenhed, kompetencer og governance. Rammens insisteren på
"meningsfuld menneskelig kontrol" og styring af hele livscyklussen skyldes, at business cases for
AI-projekter har en særlig svaghed, som andre it-udgifter ikke har: et pilotprojekts overskriftstal for
produktivitet er let at frembringe og let at overdrive, fordi det måles, før man har medregnet den byrde
af verifikation, rettelser og tilsyn, som værktøjet skaber. Ved siden af rammen kræver Algorithmic
Transparency Recording Standard (ATRS), at offentlige myndigheder offentliggør en standardiseret
registrering – formål, anvendte data, ydeevne, test for retfærdighed, ordninger for menneskeligt tilsyn
– for algoritmiske værktøjer, der har væsentlig indflydelse på afgørelser om enkeltpersoner. Dermed
bliver omkostningen til kvalitetssikring af et AI-system offentligt tilgængelig, ikke et internt skøn,
som et team stille og roligt kan springe over.

## Matematikken

Indførelse af AI vurderes som et tillæg til, ikke en erstatning for, den almindelige vurdering af
[valuta for pengene](../valuta-for-pengene/), hvor de AI-specifikke led gøres eksplicitte i stedet for at
blive foldet ind i ét tal for "produktivitetsgevinst":

```
Nettoværdi af et AI-system =
    produktivitetsgevinst (sparet tid × fuldt belastet lønomkostning)
  − licens-/beregningsomkostning
  − omkostning til menneskelig verifikation og tilsyn (kontrol af AI-output,
    før der handles på det – den falder ikke til nul, heller ikke for modne værktøjer)
  − omkostning til ATRS-dokumentation og løbende overvågning
  − risikojusteret omkostning ved skade fra fejl, bias eller hallucinationer,
    vægtet efter hvem der bærer skaden (fordelingsvægtning)

Et produktivitetstal fra et pilotprojekt, der udelader tilsynsleddet, kan ikke
sammenlignes med en baseline for almindelig drift, som allerede indeholder
tilsvarende menneskelig gennemgang – se AI-produktivitet i den offentlige sektor
for den fulde disciplin for produktivitetsmåling, som dette låner fra.
```

## Regneeksempel

**En kommune bruger et generativt AI-værktøj til at skrive udkast til de første svar på rutinehenvendelser
om ejendomsskat**: 25.000 henvendelser om året, der hidtil er blevet håndteret fuldt ud af
sagsbehandlere med i gennemsnit 14 minutter pr. henvendelse og en fuldt belastet lønomkostning på £34 i
timen.

```
Baseline (uden AI):
  25.000 × (14/60) × £34 = £198.333/år

Pilotprojektets overskrift: AI skriver et udkast på 90 sekunder,
sagsbehandleren "læser bare igennem og sender" – påstået ny tid er 3 minutter
  25.000 × (3/60) × £34 = £42.500/år
  → påstået besparelse £155.833/år (ser banebrydende ud)

Fuldt belastet tal, målt efter 3 måneder i drift i stedet for på
pilotprojektets håndplukkede testsager:
  Faktisk tid til gennemsyn og rettelse pr. svar: 6 minutter (udkastene
  kræver reel redigering ved komplekse eller følelsesmæssigt følsomme henvendelser)
  25.000 × (6/60) × £34 = £85.000/år
  Licens-/beregningsomkostning: £38.000/år
  ATRS-dokumentation og kvartalsvis overvågning af bias/kvalitet: £14.000/år
  Samlet omkostning = 85.000 + 38.000 + 14.000 = £137.000/år

Reel besparelse = 198.333 − 137.000 = £61.333/år – ægte og værd at
beholde, men et godt stykke under halvdelen af pilotprojektets overskrift,
og det krævede en ærlig måling af tilsynstiden, ikke pilotprojektets
bedste tilfælde, at finde den.
```

## Sammenhængen med softwareudvikling

Her mødes [AI-produktivitet i den offentlige sektor](../ai-produktivitet-i-den-offentlige-sektor/) og dette
emne: udviklingsteams, der bygger AI-funktioner ind i offentlige tjenester, ejer den instrumentering, der
gør det "reelle" tal i regneeksemplet muligt. De logger den faktiske tid til gennemsyn, redigeringsafstanden
mellem udkast og afsendt svar og andelen af sager, der eskaleres, i stedet for at stole på pilotprojektets
demobetingelser. AI-funktioner bør vurderes efter punkt 9 i [standarden for digitale tjenester](../standarden-for-digitale-tjenester/)
(sikker tjeneste, brugernes privatliv) og krydstjekkes med
[værdien af cybersikkerhed i den offentlige sektor](../værdien-af-cybersikkerhed-i-den-offentlige-sektor/), hvor værktøjet
berører borgernes data. Ethvert AI-system med væsentlig indflydelse på afgørelser om enkeltpersoner skal
have en ATRS-registrering, før det kan anses for klar til vurdering, på samme måde som en tjeneste skal
have bestået en vurdering efter [standarden for digitale tjenester](../standarden-for-digitale-tjenester/), før den
går i drift.

## Faldgruber

- **AI-washing**: at omdøbe eksisterende regelbaseret automatisering til "AI" for at få adgang til
  midler eller opmærksomhed, der er øremærket til AI, uden de risici for nøjagtighed og bias, som
  faktisk begrunder rammens ekstra kontrol.
- **At måle produktiviteten i pilotprojektet, ikke i drift**: pilotprojekter kører på udvalgte testsager
  med engagerede, opmærksomme gennemlæsere; driften kører på hele den rodede blanding af sager med
  gennemlæsere, der med tiden udvikler automatiseringsbias og kontrollerer for lidt. Begge dele
  forvrænger det ærlige tal for tilsynsomkostningen.
- **At springe ATRS-registreringen over, fordi værktøjet "egentlig ikke træffer automatiske afgørelser"**:
  standardens tærskel er væsentlig indflydelse på en afgørelse om en enkeltperson, og den opfylder de
  fleste borgerrettede AI-værktøjer til udkast eller visitering, selv når et menneske formelt skriver
  under.
- **At overse, hvordan fejl fordeler sig**: et AI-systems fejlrate i gennemsnit over alle brugere kan
  skjule en langt højere fejl- eller biasrate for bestemte grupper. [Fordelingsvægtning](../fordelingsvægtning/)
  bør anvendes på det risikojusterede skadesled, ikke kun på det samlede tal for nøjagtighed.

## Kilder

- Central Digital and Data Office, Generative AI Framework for Government (2024). <https://www.gov.uk/government/publications/generative-ai-framework-for-hmg>
- Algorithmic Transparency Recording Standard. <https://www.gov.uk/government/collections/algorithmic-transparency-recording-standard-hub>
- HM Treasury, Green Book: central government guidance on appraisal and evaluation. <https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-governent>
